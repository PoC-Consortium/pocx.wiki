# PoCX Plotter User Guide

**Version**: 1.2.0
**Last Updated**: 2026-05-16

**Wiki Navigation**: **Plotter Guide** *(you are here)* | [[Miner Guide]] | [[Aggregator Guide]] | [[Plot Format]] | [[Technical Details]]

---

## Table of Contents

- [Introduction](#introduction)
- [Choosing a Plotter (v1 vs v2)](#choosing-a-plotter-v1-vs-v2)
- [PoCX Plotter v2 (Recommended)](#pocx-plotter-v2-recommended)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Command Line Reference](#command-line-reference)
- [Address Format](#address-format)
- [GPU Plotting (OpenCL)](#gpu-plotting-opencl)
- [Understanding Output](#understanding-output)
- [Performance Optimization](#performance-optimization)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## Introduction

### What is Plotting?

Plotting is the one-time process of pre-computing cryptographic data and storing it on hard drives for use in Proof-of-Capacity (PoC) mining. Unlike Proof-of-Work mining that requires continuous computation, PoC mining reads pre-computed values from disk — making it energy-efficient after the initial plot generation.

### PoCX Plotter Features

- **High-performance CPU plotting** with automatic SIMD optimization (SSE2/AVX/AVX2/AVX512/NEON)
- **GPU acceleration** via OpenCL (Intel/AMD/NVIDIA GPUs)
- **Multi-GPU support** for parallel plotting
- **Direct I/O** for optimal disk performance
- **Resume capability** for interrupted plots
- **Compression levels** with scalable Proof-of-Work
- **Benchmark mode** for performance testing

---

## Choosing a Plotter (v1 vs v2)

PoCX ships **two plotter binaries**. Pick the one that matches your hardware:

| Plotter | Binary | Recommended for | GPU memory required |
|---------|--------|------------------|---------------------|
| **v2** *(recommended default)* | `pocx_plotter_v2` | Most users. GPU-fused pipeline runs scatter / shuffle / helix compression on the GPU; host needs only ~1 GiB per write buffer. Also has the best CPU fallback. | **3 GiB minimum** (2 GiB ring buffer + 1 GiB compressed buffer) |
| **v1** *(legacy / low-VRAM fallback)* | `pocx_plotter` | Low-end / older GPUs with **less than 3 GiB** VRAM, or systems where v2 cannot allocate. Compression is performed on the host with looser GPU memory requirements. | Significantly lower than v2 |

**Quick rule:** use `pocx_plotter_v2`. Only fall back to `pocx_plotter` (v1) when your GPU has less than 3 GiB of memory, or when v2 errors with "Not enough GPU-memory" and you cannot reduce compute units further.

Both plotters produce **identical, on-disk-compatible** `.pocx` files — you can mix plots created by v1 and v2 freely.

The rest of this guide documents `pocx_plotter` (v1) in depth. v2 has the same flag philosophy with a small set of differences described in the next section.

---

## PoCX Plotter v2 (Recommended)

`pocx_plotter_v2` is the GPU-fused successor to `pocx_plotter`. It performs scatter, shuffle, and helix compression directly on the GPU using a ring-buffer pipeline, which dramatically reduces host memory pressure (~1 GiB per write buffer instead of 2 GiB × 2^compression on the host).

### Installation

Same Rust toolchain as v1 (stable 1.75.0 or later). Build with:

```bash
# With OpenCL support (default)
cargo build --release -p pocx_plotter_v2

# CPU-only build
cargo build --release -p pocx_plotter_v2 --no-default-features

# Binary location
./target/release/pocx_plotter_v2
```

### Quick Start

```bash
# CPU plotting (10 warps = ~10 GiB) — default when neither -c nor -g is given
pocx_plotter_v2 -i <address> -p /path/to/plots -w 10

# GPU plotting (first GPU, auto-detect all compute units)
pocx_plotter_v2 -i <address> -p /path/to/plots -w 10 -g 0:0

# Compression level 4 (2^4 = 16× POC2 difficulty)
pocx_plotter_v2 -i <address> -p /path/to/plots -w 10 -x 4

# Resume a single interrupted plot
pocx_plotter_v2 -i <address> -p /path/to/plots -w 10 -s <64-char-hex-seed>

# Multi-path resume (one seed per -p path, requires -n 1)
pocx_plotter_v2 -i <address> -p /disk1 -p /disk2 -w 10 -s <seed1> -s <seed2>

# GPU with async write (extra buffer to overlap GPU computation with disk I/O)
pocx_plotter_v2 -i <address> -p /plots -w 1000 -g 0:0 -a
```

### Command-Line Options

| Flag | Long Form | Type | Default | Description |
|------|-----------|------|---------|-------------|
| `-i` | `--id <address>` | String | — | PoC mining address (**required**) |
| `-w` | `--warps <warps>` | u64 | — | Warps to plot per file (1 warp = 1 GiB, **required**, max 1,000,000) |
| `-p` | `--path <path>` | String (repeatable) | cwd | Target disk path; repeat for multi-path plotting |
| `-n` | `--num <number>` | u64 | 1 | Number of plot files per path |
| `-x` | `--compression <level>` | u8 | 1 | Compression level 1–6 (2^level scaling) |
| `-s` | `--seed <hex>` | String (repeatable) | random | 64-hex-char resume seed, one per `-p` path; requires `-n 1` |
| `-g` | `--gpu <plat:dev[:cores]>` | String | — | GPU configuration; conflicts with `-c`. When `-g` is used without `:cores`, all compute units are used |
| `-c` | `--cpu <threads>` | usize | auto | CPU-only mode with N threads (0 = auto-detect); conflicts with `-g` |
| `-e` | `--escalate <multiplier>` | u64 | 1 | Write buffer size multiplier (1 GiB × multiplier per buffer) |
| `-a` | `--async-write` | flag | off | Allocate an extra write buffer to overlap GPU and disk I/O |
| `-d` | `--ddio` | flag | off | Disable direct I/O |
| `-b` | `--bench` | flag | off | Benchmark mode (no file writes) |
| `-o` | `--opencl` | flag | off | List OpenCL platforms and devices, then exit |
| `-q` | `--quiet` | flag | off | Suppress verbose output |
| `-l` | `--lowprio` | flag | off | Run with low process priority |
| `-k` | `--kws-override <size>` | usize | 0 | Override GPU kernel workgroup size (advanced) |

**Compute defaults**: if neither `-c` nor `-g` is given, v2 defaults to **CPU auto-detect** (all logical cores). Pass `-g 0:0` for GPU mode.

### GPU Memory Requirements

GPU plotting in v2 requires a minimum of **3 GiB GPU memory**:
- 2 GiB on-GPU ring buffer
- 1 GiB compressed buffer

The plotter auto-adjusts kernel workgroup sizes when `CL_DEVICE_MAX_MEM_ALLOC_SIZE` is small (common on iGPUs), but it cannot work below the 3 GiB floor.

**If your GPU has less than 3 GiB**:
1. Use CPU mode: `pocx_plotter_v2 -c 0` (auto-detect threads), or
2. Use the v1 plotter (`pocx_plotter`), which has significantly lower GPU memory requirements.

### Differences from v1

- **GPU pipeline**: v2 fuses scatter / shuffle / helix on the GPU. Host memory usage stays roughly constant (~1 GiB per write buffer × escalate), independent of compression level. v1's host cache grows as `2^compression × 1 GiB`.
- **Seeds**: v2 accepts **one seed per `-p` path** (multi-path resume). v1 supports a single global seed only.
- **Compression range**: both support `-x 1` through `-x 6`.
- **Removed flags**: v2 has no `-z` / `--zcb` (zero-copy buffers) — the ring-buffer design covers that use case implicitly. There is also no `-m` / memory limit flag — host memory is bounded by design.
- **Added flag**: v2 adds `-a` / `--async-write` to allocate an extra write buffer for GPU/disk overlap.
- **Default compute**: both v1 and v2 default to CPU auto-detect when neither `-c` nor `-g` is given; passing `-g plat:dev` without `-c` switches to GPU-only.

### When to Stick with v1

Use `pocx_plotter` (v1) instead if:
- Your GPU has less than 3 GiB of memory.
- You see "Not enough GPU-memory" from v2 and reducing compute units (`-g plat:dev:N`) does not help.
- You are intentionally plotting at very high compression (e.g. `-x 6`) and have abundant host RAM but limited VRAM.

---

## Requirements

### Operating Systems

- **Linux**: Fully supported (kernel 2.6+, glibc 2.17+)
- **Windows**: Fully supported (Windows 10 1809+ or Windows 11)
- **macOS**: Fully supported (macOS 10.15 Catalina or later)

### Hardware Requirements

#### Minimum
- **CPU**: x86_64 or aarch64 processor
- **RAM**: 4 GB (plotter cache alone requires ~2 GiB at X1 + 1 GiB per write buffer)
- **Storage**: 10 GB for testing (1-10 TB typical for production)

#### Recommended
- **CPU**: Multi-core x86_64 processor with AVX2 or AVX512 support
- **RAM**: 8-16 GB for optimal performance
- **Storage**: High-capacity HDDs or SSDs with good sequential write speeds

#### GPU Plotting (Optional)
- **GPU**: OpenCL-compatible GPU (Intel/AMD/NVIDIA)
- **VRAM**: Varies by configuration (typically 2-8 GB)
- **OpenCL**: Version 1.2 or later

### Software Requirements

- **Rust**: 1.75.0 stable or later (for building from source)
- **OpenCL**: GPU drivers with OpenCL support (OpenCL is loaded dynamically at runtime — no SDK or development headers are needed to build or run)

---

## Installation

### Option 1: Building from Source

#### Step 1: Install Rust Toolchain

If you don't have Rust installed, visit [rustup.rs](https://rustup.rs) and follow the installation instructions.

```bash
# Install stable toolchain
rustup toolchain install stable --component rustfmt clippy

# Navigate to PoCX directory
cd /path/to/pocx
```

#### Step 2: Build PoCX Plotter

**Standard build** (includes OpenCL support by default):
```bash
cargo build --release -p pocx_plotter
```

**CPU-only build** (no OpenCL):
```bash
cargo build --release -p pocx_plotter --no-default-features
```

#### Step 3: Locate Binary

After successful build, the plotter binary will be at:
```
./target/release/pocx_plotter
```

Optional: Copy to system PATH:
```bash
sudo cp ./target/release/pocx_plotter /usr/local/bin/
```

### Option 2: Pre-built Binaries

Pre-built binaries may be available from [GitHub Releases](https://github.com/PoC-Consortium/pocx/releases) (check for availability).

### OpenCL Installation (For GPU Support)

OpenCL is loaded dynamically at runtime — no development headers or SDK needed to build. Only the GPU driver's OpenCL ICD (Installable Client Driver) is required.

#### Linux

**Intel GPUs**:
```bash
sudo apt install intel-opencl-icd
```

**AMD GPUs**:
```bash
sudo apt install mesa-opencl-icd
```

**NVIDIA GPUs**:
```bash
sudo apt install nvidia-opencl-icd
```

#### Windows

- **Intel**: Install Intel Graphics Driver
- **AMD**: Install AMD Radeon Software
- **NVIDIA**: Install NVIDIA GPU Driver (includes OpenCL)

#### macOS

OpenCL is included with macOS (deprecated in 10.14+ but still functional).

#### Verify OpenCL Installation

```bash
# List available OpenCL platforms and devices
./target/release/pocx_plotter -o
```

---

## Quick Start

> The sections from here through "FAQ" document **`pocx_plotter` (v1)**. For `pocx_plotter_v2` (recommended for most users), see [PoCX Plotter v2 (Recommended)](#pocx-plotter-v2-recommended) above.

### Basic CPU Plotting

Create a 10 GiB plot using default settings:

```bash
pocx_plotter -i pocx1qyqszqgpqyqszqgpqyqszqgpqyqszqgpqc5hpgp -p /path/to/plots -w 10
```

**Parameters**:
- `-i`: Your PoC mining address
- `-p`: Directory where plot files will be saved
- `-w`: Number of warps (1 warp = 1 GiB = 1,073,741,824 bytes)

### Multi-threaded CPU Plotting

Use specific number of CPU threads:

```bash
pocx_plotter -i <address> -p /path/to/plots -w 100 -c 16
```

**Note**: If not specified, plotter uses all available CPU cores.

### GPU-Accelerated Plotting

First, discover available GPUs:

```bash
pocx_plotter -o
```

Example output:
```
PoCX Plotter 1.0.0
written by Proof of Capacity Consortium in Rust

*OpenCL Information*

platform 0, Intel(R) OpenCL HD Graphics - OpenCL 2.0
- device 0, Intel(R) Corporation - Intel(R) UHD Graphics 630, cores=24, kernel_workgroupsize=256

platform 1, NVIDIA CUDA - OpenCL 3.0
- device 0, NVIDIA Corporation - NVIDIA GeForce RTX 3080, cores=68, kernel_workgroupsize=1024
```

Plot using GPU (auto-detect all compute units):

```bash
pocx_plotter -i <address> -p /path/to/plots -w 500 -g 1:0:0
```

**GPU parameter format**: `platform:device:compute_units`
- **platform**: OpenCL platform index (from `-o` output)
- **device**: Device index within that platform
- **compute_units**: Number of OpenCL compute units to use, or **0 for auto-detect** (recommended)

In the example above: Platform 1, Device 0, auto-detect compute units.

> **What are compute units?** Each GPU has a fixed number of OpenCL compute units (CUs). Run `pocx_plotter -o` to see how many your GPU has. Typical values: NVIDIA GPUs have 16–82 CUs, AMD GPUs have 32–80 CUs, Intel integrated GPUs have 16–32 CUs. These are **not** shader cores — a single CU contains many shader cores internally.

### GPU Plotting

When you specify `-g`, CPU hashing is automatically disabled (GPU-only mode):

```bash
pocx_plotter -i <address> -p /path/to/plots -w 500 -g 0:0:0
```

> **Note**: Do not combine `-c` (CPU) and `-g` (GPU) flags. Mixed CPU+GPU mode causes scheduling contention and results in worse performance than GPU-only. Use either CPU or GPU, not both.

### Multiple GPU Plotting

Plot with multiple GPUs simultaneously. For best results, use GPUs of the same model to avoid scheduling imbalance:

```bash
pocx_plotter -i <address> -p /path/to/plots -w 2000 -g 0:0:0 -g 0:1:0
```

### High Compression Plotting

Use compression level to satisfy the Proof-of-Work storage requirement of the chain:

```bash
pocx_plotter -i <address> -p /path/to/plots -w 500 -x 2
```

**Compression levels**:
- `-x 1`: X1 = 2^1 = 2x scaling (default)
- `-x 2`: X2 = 2^2 = 4x scaling
- `-x 3`: X3 = 2^3 = 8x scaling
- `-x 4`: X4 = 2^4 = 16x scaling
- `-x 5`: X5 = 2^5 = 32x scaling
- `-x 6`: X6 = 2^6 = 64x scaling

> **Important**: The supported compression level is **chain specific**. Consult the documentation of the chain you are plotting for to find the allowed levels — plotting at an unsupported level (e.g. `-x 4` on a chain that only supports up to `-x 2`) will not work for that chain.

> **Note on capacity**: A higher compression level only satisfies the PoW storage requirement set by the chain — it does **not** give you any leverage on your capacity. 1 TiB is 1 TiB regardless of the compression level used when plotting.

Higher compression requires exponentially more memory and computation time.

### Fill Disk Automatically

Let plotter calculate optimal warp count:

```bash
pocx_plotter -i <address> -p /mnt/disk1 -w 0 -n 5
```

This creates 5 plot files, automatically sizing each to fill available disk space.

### Multiple Output Directories

Plot to multiple disks in parallel:

```bash
pocx_plotter -i <address> -p /mnt/disk1 -p /mnt/disk2 -p /mnt/disk3 -w 1000
```

Creates one 1 TiB plot file on each disk simultaneously.

### Resume Interrupted Plot

If plotting is interrupted, you can resume using the seed:

```bash
# Original plot command
pocx_plotter -i <address> -p /plots -w 1000 -n 1

# After interruption, check the .tmp file for the seed (in the filename)
# Format: ADDRESS_SEED_WARPS_X1.tmp
# Example: 1234567890ABCDEF..._5656565656565656565656565656565656565656565656565656565656565656_1000_X1.tmp

# Resume with seed (case-insensitive)
pocx_plotter -i <address> -p /plots -w 1000 -n 1 -s 5656565656565656565656565656565656565656565656565656565656565656
```

**Requirements for resume**:
- Must specify `-n 1` (single plot file)
- Must use a single output path (only one `-p`)
- Must use same address, path, warps, and compression
- Seed must be exactly 64 hexadecimal characters

### Benchmark Mode

Test plotting performance without writing files:

```bash
pocx_plotter -i <address> -b -w 100
```

Useful for:
- Testing hardware capabilities
- Comparing CPU vs GPU performance
- Verifying SIMD optimization detection

---

## Command Line Reference

### Required Arguments

| Flag | Long Form | Type | Description |
|------|-----------|------|-------------|
| `-i` | `--id <address>` | String | PoC mining address (Base58 or Bech32 format) |

### Core Plotting Options

| Flag | Long Form | Type | Default | Description |
|------|-----------|------|---------|-------------|
| `-w` | `--warps <warps>` | u64 | 0 (fill disk) | Number of warps to plot (1 warp = 1 GiB, max: 1,000,000) |
| `-n` | `--num <number>` | usize | 1 | Number of plot files to generate (0 = fill disk) |
| `-p` | `--path <path>` | String | `.` | Target disk path(s), can be specified multiple times |
| `-x` | `--compression <level>` | u8 | 1 | POW scaling factor 1–6 (2^level) |

**Warp calculation**:
- If `-w 0` and `-n` > 0: Auto-calculate warps to fill disk
- If `-w` > 0: Use specified warp count per file
- 1 warp = 1 GiB = 1,073,741,824 bytes exactly

### CPU Configuration

| Flag | Long Form | Type | Default | Description |
|------|-----------|------|---------|-------------|
| `-c` | `--cpu <threads>` | u8 | All cores | Number of CPU threads to use (max: 128) |

**Behavior**:
- Default: Uses all available logical cores (from `num_cpus`)
- Max: Capped at min(user value, 2× logical cores)
- If GPU specified without `-c`: CPU threads = 0 (GPU-only mode)

### OpenCL GPU Options

| Flag | Long Form | Type | Description |
|------|-----------|------|-------------|
| `-g` | `--gpu <config>` | String | GPU configuration: `platform:device:compute_units` |
| `-o` | `--opencl` | Flag | List OpenCL platforms/devices and exit |
| `-z` | `--zcb` | Flag | Enable zero-copy buffers (integrated GPUs) |
| `-k` | `--kws-override <size>` | usize | Override kernel workgroup size |

**GPU configuration format**:
```
-g platform_id:device_id:compute_units
```

- **platform_id**: OpenCL platform index (from `-o` output)
- **device_id**: Device index within platform
- **compute_units**: Number of OpenCL compute units to use (0 = auto-detect all available, recommended)

**Zero-copy buffers** (`-z`):
- Recommended for integrated GPUs (Intel HD Graphics, AMD APUs)
- Reduces memory usage by half
- Not beneficial for discrete GPUs with dedicated VRAM

### Advanced Options

| Flag | Long Form | Type | Default | Description |
|------|-----------|------|---------|-------------|
| `-s` | `--seed <seed>` | String | Random | 64-character hex seed for resuming plots |
| `-m` | `--mem <memory>` | String | `"0B"` | Memory limit (e.g., `8GiB`, `512MiB`) |
| `-e` | `--escalate <mult>` | u64 | 1 | Buffer multiplier (increases memory usage) |

**Seed format**:
- Exactly 64 hexadecimal characters (0-9, a-f, A-F)
- Example: `1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef`
- Used for resume only (requires `-n 1`)

**Memory limit format**:
- Units: B, KiB, MiB, GiB, TiB, PiB, EiB (binary)
- Units: KB, MB, GB, TB, PB, EB (decimal)
- Examples: `--mem 10GiB`, `--mem 512MiB`
- Validation: Cannot exceed 2× available system memory

**Escalate multiplier**:
- Multiplies both plotter cache and write buffer sizes
- Write buffer = `1 GiB × escalate` (per buffer); with `-e 2` each buffer is 2 GiB
- Plotter cache = `2^compression × 1 GiB × escalate` (e.g., X1 default = 2 GiB)
- Minimum value: 1 (enforced, cannot be 0)

### Global Flags

| Flag | Long Form | Description |
|------|-----------|-------------|
| `-d` | `--ddio` | Disable direct I/O (enabled by default) |
| `-l` | `--prio` | Run plotter with low priority |
| `-q` | `--quiet` | Run in non-verbose mode (suppresses progress) |
| `-b` | `--bench` | Benchmark mode (no file writes) |

**Direct I/O**:
- Enabled by default for maximum performance
- Bypasses OS page cache
- Automatically disabled if sector size not power of 2 or > 256 KiB
- Use `-d` to disable manually

---

## Address Format

### Supported Formats

PoCX plotter currently implements two address formats, both using 20-byte account IDs:

#### Base58 Format

Example: `b1A2B3C4D5E6F7G8H9JKLMNPQRSTUVWXYZabcdefgh`

- Network-specific version byte
- 4-byte checksum for validation
- Used by Burst, BHD, and other POC1/POC2 chains

#### Bech32 Format

Example: `burst1...` or `pocx1...`

- Human-readable prefix (HRP)
- Error detection via checksum
- More robust against typos

### Address Requirements

- **Length**: 1-90 characters
- **Validation**: Must decode to valid 20-byte payload
- **Network independence**: Plot files store only the payload, making them usable across different networks

### How to Get Your Address

Obtain a mining address from wallet software for the PoC blockchain you're mining.

### Network Independence

PoCX plot files store only the 20-byte address payload (network-independent format). The plotter extracts this payload and uses it in the plot filename:

```
Format: <ADDRESS_HEX>_<SEED>_<WARPS>_X<COMPRESSION>.pocx
Example: 1212121212121212121212121212121212121212_5656...5656_1024_X1.pocx
```

**Cross-chain compatibility**: Plot files work across blockchains only if they derive the same 20-byte payload from your address. Different address derivation schemes require separate plot files.

### Hex Payload Format

You can also specify the address as a 40-character hex string (20 bytes):

```bash
pocx_plotter -i 1212121212121212121212121212121212121212 -p /plots -w 100
```

---

## GPU Plotting (OpenCL)

### Overview

GPU plotting can significantly accelerate plot generation, especially for high-compression plots. PoCX supports OpenCL 1.2+ compatible GPUs from Intel, AMD, and NVIDIA.

### Setup

#### Step 1: Install OpenCL Runtime

See [Installation - OpenCL](#opencl-installation-for-gpu-support) section above.

#### Step 2: Build (OpenCL included by default)

```bash
cargo build --release -p pocx_plotter
```

#### Step 3: List Available Devices

```bash
pocx_plotter -o
```

Example output:
```
PoCX Plotter 1.0.0
written by Proof of Capacity Consortium in Rust

*OpenCL Information*

platform 0, Intel(R) OpenCL HD Graphics - OpenCL 2.0
- device 0, Intel(R) Corporation - Intel(R) UHD Graphics 630, cores=24, kernel_workgroupsize=256

platform 1, NVIDIA CUDA - OpenCL 3.0
- device 0, NVIDIA Corporation - NVIDIA GeForce RTX 3080, cores=68, kernel_workgroupsize=1024
```

### Configuration

#### Basic GPU Plotting

Use `0` for compute units to auto-detect (recommended):

```bash
pocx_plotter -i <address> -p /plots -w 500 -g 0:0:0
```

**Parameter breakdown**:
- `-g 0:0:0`
  - Platform: 0 (first OpenCL platform)
  - Device: 0 (first GPU on that platform)
  - Compute units: 0 (auto-detect — use all available CUs)

#### Manual Compute Unit Count

You can specify a specific number of compute units instead of auto-detect. Use `pocx_plotter -o` to see how many CUs your GPU has, then specify that number or lower:

```bash
# RTX 3080 has 68 CUs — use all of them
pocx_plotter -i <address> -p /plots -w 500 -g 1:0:68

# Use fewer CUs to reduce VRAM usage or leave headroom
pocx_plotter -i <address> -p /plots -w 500 -g 1:0:34
```

The value is capped at the device's maximum compute units. In most cases, **auto-detect (`0`) is the best choice**.

#### Multi-GPU Setup

Plot with multiple GPUs for maximum throughput:

```bash
pocx_plotter -i <address> -p /plots -w 2000 -g 0:0:0 -g 1:0:0
```

This uses:
- Platform 0, Device 0 with auto-detected CUs
- Platform 1, Device 0 with auto-detected CUs

### Integrated vs Discrete GPUs

#### Integrated GPUs (Intel HD, AMD APUs)

Use zero-copy buffers to reduce memory usage:

```bash
pocx_plotter -i <address> -p /plots -w 500 -g 0:0:0 -z
```

The `-z` flag enables zero-copy buffers, reducing GPU memory usage by 50%.

#### Discrete GPUs (NVIDIA, AMD)

Do not use zero-copy buffers for discrete GPUs with dedicated VRAM:

```bash
pocx_plotter -i <address> -p /plots -w 500 -g 0:0:0
```

### Performance Tips

1. **Use auto-detect** for compute units (recommended):
   ```bash
   pocx_plotter -i <address> -p /plots -w 100 -g 0:0:0
   ```

2. **Don't mix CPU and GPU** — use one or the other for best throughput

3. **Use matching GPU models** when plotting with multiple GPUs to avoid scheduling imbalance

4. **Benchmark** to compare configurations:
   ```bash
   pocx_plotter -i <address> -b -w 100 -g 0:0:0
   ```

### Memory Requirements

GPU plotting requires VRAM based on configuration:

**Formula**:
```
VRAM = 2 × compute_units × workgroup_size × 256 KiB
```

**Example** (RTX 3080: 68 CUs, workgroup size 1024):
```
VRAM = 2 × 68 × 1024 × 256 KiB = 34 GiB
```

Since this exceeds the RTX 3080's 10 GiB VRAM, the plotter will error at startup. In this case, manually specify fewer CUs to fit within VRAM (e.g., `-g 1:0:20`).

When using auto-detect (`0`), the CU count equals the device's maximum. If that exceeds VRAM, reduce the CU count manually until it fits.

### Troubleshooting GPU Issues

See [Troubleshooting - OpenCL Issues](#opencl-issues) section below.

---

## Understanding Output

### Startup Information

```
PoCX Plotter 1.0.0
written by Proof of Capacity Consortium in Rust

CPU: AMD Ryzen 9 5950X 16-Core Processor [using 32 of 32 cores + Avx2]
RAM: Total=64.00 GiB, Available=48.20 GiB, Usage=5.00 GiB
     Cache(Plotter)=2.00 GiB x1 (escalation), Cache(HDD)=1.00 GiB x1 (escalation) x3 (disks), Cache(GPU)=0.00 GiB,

Address       : pocx1qyqszqgpqyqszqgpqyqszqgpqyqszqgpqc5hpgp
Address Hex   : 1212121212121212121212121212121212121212 (network-independent payload)
Compression    : 2(X1)
Output path(s) : ["/mnt/disk1", "/mnt/disk2", "/mnt/disk3"]
Files to plot  : [1, 1, 1]
Warps per file : [1024, 1024, 1024]
Total warps    : 3072

Starting plotting...
```

**Key information**:
- **CPU**: Processor name, threads used, SIMD extension detected
- **RAM**: Total, available, and plotter memory usage
- **Cache**: Plotter cache, HDD cache per disk, GPU cache (if applicable)
- **Address**: Input address and hex payload
- **Compression**: PoW scaling factor
- **Output paths**: Disk paths and warps per file
- **Total warps**: Sum of all warps across all files

### Progress Bars

Two concurrent progress bars display during plotting:

```
Hashing: [████████████████████░░░░░░░░░░░░] 1638.4 GiB/3072.0 GiB (450.2 MiB/s, ETA 53m 28s) msg
Writing: [███████████████░░░░░░░░░░░░░░░░░] 1228.8 GiB/3072.0 GiB (382.1 MiB/s, ETA 65m 12s) msg
```

**Progress bar components**:
- **Bar**: Visual representation (40 characters wide)
- **Progress**: Bytes completed / total bytes
- **Speed**: Current throughput (MiB/s or GiB/s)
- **ETA**: Estimated time remaining
- **Message**: Current operation status

### Completion Message

```
Generated 12582912 nonces in 3h24m18s, 425.30 MiB/s, 15.20 warps/h.
```

**Statistics**:
- **Nonces**: Total nonces hashed (`2^compression × warps × 4096`)
- **Time**: Total plotting duration
- **Speed**: Average throughput in MiB/s
- **Rate**: Average warps per hour

### Plot File Naming

**During plotting** (temporary):
```
1212121212121212121212121212121212121212_5656565656565656565656565656565656565656565656565656565656565656_1024_X1.tmp
```

**After completion** (final):
```
1212121212121212121212121212121212121212_5656565656565656565656565656565656565656565656565656565656565656_1024_X1.pocx
```

**Filename format**:
```
<ADDRESS_HEX>_<SEED_HEX>_<WARPS>_X<COMPRESSION>.<extension>
```

- **ADDRESS_HEX**: 40 uppercase hex chars (20 bytes) - network-independent
- **SEED_HEX**: 64 uppercase hex chars (32 bytes) - random or specified
- **WARPS**: Number of warps (1 warp = 1 GiB)
- **COMPRESSION**: X1, X2, X3, X4, X5, or X6
- **Extension**: `.tmp` during plotting, `.pocx` when complete

### Verification

After plotting completes, you can verify the plot file:

```bash
pocx_verifier check -f plot_file.pocx -m partial
```

This performs a quick sanity check by verifying one nonce in each scoop. For full verification (much slower), use `-m complete`.

---

## Performance Optimization

### CPU Optimization

#### SIMD Extensions

The plotter automatically detects and uses the best available SIMD instruction set:

**x86/x86_64:**
- **AVX-512F**: 64 bytes/instruction (fastest)
- **AVX2**: 32 bytes/instruction
- **AVX**: 32 bytes/instruction
- **SSE2**: 16 bytes/instruction (baseline)

**ARM:**
- **NEON**: Enabled automatically on aarch64

**Fallback**: Scalar operations (slowest, used when no SIMD detected)

**Check detection** in startup output:
```
CPU: ... [using X of Y cores + AVX2]
```

Ensure your system supports AVX2 or better for optimal performance.

#### Thread Count

**Default behavior**: Uses all available logical cores.

**Manual tuning**:
```bash
pocx_plotter -i <address> -p /plots -w 500 -c 16
```

**Recommendations**:
- Start with all cores (default)
- If system becomes unresponsive, reduce to 75-90% of cores or use `-l` for low priority

#### Thread Pinning

The plotter automatically sets thread affinity (Linux/macOS: hard-pinned via `core_affinity`, Windows: ideal processor hint). Threads are distributed across available logical cores in round-robin order. No configuration needed.

### Memory Optimization

#### Buffer Multiplier (Escalate)

Increase buffer sizes for longer sequential writes:

```bash
pocx_plotter -i <address> -p /plots -w 500 -e 2
```

**Effect**:
- Doubles all buffer sizes
- Requires 2× more RAM
- Enables longer sequential writes, improving performance on spinning hard drives

**When to use**:
- Spinning hard drives (HDDs)
- Systems with abundant RAM
- Multiple HDDs in parallel

**When to avoid**:
- Limited RAM
- Many concurrent plots
- NVMe/SSDs (already fast, no benefit)

#### Memory Limit

Limit total memory usage when plotting multiple disks:

```bash
pocx_plotter -i <address> -p /disk1 -p /disk2 -p /disk3 -w 1000 -m 16GiB
```

Useful for:
- Shared systems
- Preventing OOM (Out of Memory) errors
- Controlling resource usage

### Storage I/O Optimization

#### Direct I/O (Default: Enabled)

Direct I/O bypasses OS page cache for predictable performance:

```bash
pocx_plotter -i <address> -p /plots -w 500
```

Direct I/O is **enabled by default** unless:
- Sector size is not a power of 2
- Sector size > 256 KiB
- Manually disabled with `-d` flag

**Disable Direct I/O**:
```bash
pocx_plotter -i <address> -p /plots -w 500 -d
```

**When to disable**:
- Plotting to network shares (NFS, SMB)
- Compatibility issues with filesystem
- Testing/debugging

#### Filesystem Recommendations

**Best**:
- **ext4** (Linux): Excellent for large files, well-tested
- **XFS** (Linux): Good for large files and parallel I/O
- **NTFS** (Windows): Standard Windows filesystem

**Acceptable**:
- **Btrfs** (Linux): Works but may have overhead
- **exFAT** (Cross-platform): Portable but less performant

**Avoid**:
- **FAT32**: 4 GiB file size limit (plot files are much larger)

### GPU Optimization

See [GPU Plotting - Performance Tips](#performance-tips) section above.

### Benchmark Mode

Test different configurations without writing files:

```bash
# CPU only
pocx_plotter -i <address> -b -w 100

# GPU only
pocx_plotter -i <address> -b -w 100 -g 0:0:0
```

Compare output speeds to determine whether CPU or GPU is faster for your hardware.

### Low Priority Mode

Run plotter with reduced priority to avoid impacting other system tasks:

```bash
pocx_plotter -i <address> -p /plots -w 1000 -l
```

**Effect**:
- Reduces CPU scheduler priority
- Allows other applications to take precedence
- Plotting will take longer but won't slow down your system

---

## Troubleshooting

### Common Errors

#### Invalid Address

**Error**:
```
Invalid address: <error details>
```

**Causes**:
- Malformed Base58/Bech32 address
- Invalid checksum
- Unsupported format

**Solution**:
- Verify address is correct
- Check for typos
- Ensure address is from a PoC-compatible blockchain
- Try hex payload format (40 hex characters)

#### Insufficient Memory

**Error**:
```
Insufficient host memory for plotting!

RAM: Total=16.0 GiB, Available=8.2 GiB
Plotter requirement: 4.0 GiB x1 (escalation)
Writer requirement: 3.0 GiB x1 (escalation)
GPU requirement: 2.0 GiB
TOTAL requirement: 9.0 GiB
```

**Solutions**:
1. **Close other applications** to free RAM
2. **Reduce compression level**: `-x 1` instead of `-x 4`
3. **Set memory limit**: `-m 8GiB`
4. **Reduce escalate**: Use default (1) instead of higher values
5. **Disable GPU**: Plot CPU-only to free VRAM
6. **Plot fewer disks** simultaneously

#### Insufficient Disk Space

**Error**:
```
Insufficient disk space, MiB_required=1048576, MiB_available=524288, path=/mnt/disk1
```

**Solutions**:
- Free up disk space
- Reduce warp count: `-w 500` instead of `-w 1024`
- Plot to different disk: `-p /mnt/disk2`

#### Invalid Seed Format

**Error**:
```
Invalid seed length: expected 64 hex characters, got 32
```

**Solution**:
- Ensure seed is exactly 64 hexadecimal characters (0-9, a-f, A-F)
- Check for spaces or special characters
- Extract seed from plot filename (64-character section)

#### Permission Errors

**Error**:
```
Permission denied: /path/to/plots
```

**Solutions**:
- Ensure write permissions: `chmod 755 /path/to/plots`
- Check directory exists: `mkdir -p /path/to/plots`
- Run with appropriate user permissions (avoid root if possible)

### OpenCL Issues

#### No Platforms Found

**Error**:
```
No OpenCL platforms found.
OpenCL runtime is not installed or no compatible GPU detected.
```

**Solutions**:
1. **Install OpenCL runtime** for your GPU vendor
2. **Check GPU is detected**: `lspci | grep -i vga` (Linux)
3. **Update GPU drivers**
4. **Verify with clinfo**: `clinfo` (if installed)

#### Platform/Device Not Found

**Error**:
```
Error: Selected OpenCL platform doesn't exist.
```

**Solutions**:
- Run `pocx_plotter -o` to list available platforms/devices
- Use correct platform:device indices from the output
- Platform/device numbering starts at 0

#### Insufficient GPU Memory

**Error**:
```
Error: Not enough GPU-memory. Please reduce number of cores.
```

**Solutions**:
1. **Reduce compute unit count**: `-g 0:0:16` instead of `-g 0:0:0`
2. **Enable zero-copy** (integrated GPUs only): `-z`
3. **Use CPU plotting** instead

#### Kernel Compilation Failed

**Error**:
```
Failed to build OpenCL kernel: ...
```

**Solutions**:
- Update GPU drivers to latest version
- Check OpenCL version compatibility (need 1.2+)
- Try different GPU if available
- Fall back to CPU plotting

### Performance Issues

#### Slow Plotting Speed

**Symptoms**:
- Much slower than expected
- Progress stalls frequently

**Diagnostics**:
1. **Check CPU usage**: Should be near 100% per thread
2. **Check disk I/O**: `iostat -x 5` (Linux) or Task Manager (Windows)
3. **Check SIMD detection**: Look for AVX2/AVX in startup output

**Solutions**:
1. **Verify SIMD enabled**: Should see AVX2 or better
2. **Close background applications**
3. **Check disk health**: Failing HDDs slow down dramatically
4. **Try Direct I/O**: Remove `-d` flag if you disabled it
5. **Increase buffer multiplier**: `-e 2`
6. **Use faster storage**: SSD instead of HDD

#### System Unresponsive

**Symptoms**:
- Mouse/keyboard lag
- Other applications slow

**Solutions**:
1. **Reduce CPU threads**: `-c 12` (instead of all 16 cores)
2. **Enable low priority**: `-l`
3. **Limit memory**: `-m 8GiB`

#### GPU Not Utilized

**Symptoms**:
- GPU usage at 0% (check with `nvidia-smi` or similar)
- Plotting speed same as CPU-only

**Solutions**:
1. **Verify OpenCL build**: Ensure built with default features (not `--no-default-features`)
2. **Check GPU parameter**: Ensure `-g` flag is correct
3. **Use auto-detect**: Try `-g 0:0:0` to use all available CUs
4. **Check GPU power management**: Disable power saving

### File Corruption

#### Plot File Verification Fails

**Symptom**:
```
Verification failed: Hash mismatch at nonce 12345
```

**Solutions**:
1. **Check disk health**: Run `smartctl -a /dev/sdX` (Linux) or CrystalDiskInfo (Windows)
2. **Re-plot the file**: Delete and recreate
3. **Try different disk**: Hardware may be failing
4. **Disable overclocking**: If CPU/RAM is overclocked

### Resume Issues

#### Cannot Resume Plot

**Error**:
```
Resume seed does not match plot file
```

**Solutions**:
- Ensure you're using the exact seed from the filename (64 hex characters)
- Verify address, warps, and compression match original
- Must use `-n 1` (single plot file)

---

## FAQ

### General Questions

#### Can I plot to network drives?

**Yes**, but with caveats:
- Disable Direct I/O: `-d`
- Performance will be limited by network speed
- NFS/SMB may have compatibility issues
- Wired connections strongly recommended

#### What compression level should I use?

**Recommendation**: Use **X1** (default) unless:
- Network requires higher compression
- You have abundant RAM and CPU resources
- You want to participate in higher-difficulty mining

Higher compression (X2–X6) requires exponentially more:
- Computation time
- Memory usage
- Power consumption

#### Can I stop and resume plotting?

**Yes**, if planned in advance:
1. Note the seed from the filename during plotting
2. If interrupted, use the same seed with `-s` flag
3. Must use identical parameters (address, warps, compression)
4. Only works with single file (`-n 1`) and single path (one `-p`)

**No automatic resume**: You must manually provide the seed.

#### Can I plot multiple files simultaneously?

**Yes**, in two ways:

1. **Multiple directories** (parallel):
   ```bash
   pocx_plotter -i <addr> -p /disk1 -p /disk2 -p /disk3 -w 1000
   ```

2. **Multiple processes** (manual):
   ```bash
   pocx_plotter -i <addr> -p /disk1 -w 1000 &
   pocx_plotter -i <addr> -p /disk2 -w 1000 &
   ```

Watch total memory usage to avoid OOM.

#### Do I need to re-plot for different blockchains?

**It depends** on whether the blockchains use the same address payload:

- **Same payload → No replotting needed**: If networks derive the same 20-byte payload from your address, the same plot files work
- **Different payload → Replotting required**: If networks construct addresses differently, plots are not compatible

PoCX plot files store only the 20-byte address payload (network-independent format), but compatibility between chains depends on address derivation schemes.

### Technical Questions

#### Why is my GPU slower than expected?

**Common causes**:
1. **Thermal throttling**: GPU overheating, clean dust/improve cooling
2. **Power limit**: GPU not receiving enough power
3. **Wrong configuration**: Try auto-detect (`-g platform:device:0`)
4. **Mixed CPU+GPU mode**: Don't combine `-c` and `-g` — use GPU-only
5. **Driver issues**: Update to latest GPU drivers

#### What's the difference between warps and nonces?

- **1 Nonce** = 4,096 scoops = 262,144 bytes = 256 KiB
- **1 Warp** = 4,096 nonces = 1,073,741,824 bytes = 1 GiB exactly

**Conversion**: 1 warp = 4,096 nonces

#### Can I verify my plots?

**Yes**, use `pocx_verifier`:

```bash
# Full verification
pocx_verifier check -f plot.pocx -m complete

# Quick check (sample 100 random nonces)
pocx_verifier check -f plot.pocx -m random
```

#### How much power does plotting consume?

**CPU plotting**:
- Modern desktop: 100-200W
- High-end workstation: 200-400W

**GPU plotting**:
- Add GPU TDP (e.g., RTX 3080 = +320W)
- Total: 400-700W for high-end systems

**Cost**: Electricity costs vary by location. Calculate:
```
kWh = (Watts × Hours) / 1000
Cost = kWh × Rate_per_kWh
```

Example: 300W for 100 hours at $0.12/kWh:
```
kWh = (300 × 100) / 1000 = 30 kWh
Cost = 30 × $0.12 = $3.60
```

#### Can I overclock for faster plotting?

**Yes**, but with caution:
- **CPU overclock**: Can improve performance 5-15%
- **GPU overclock**: Can improve GPU plotting 10-20%
- **RAM overclock**: Minimal benefit (< 5%)

**Risks**:
- System instability
- Data corruption (validate plots after)
- Increased power consumption
- Reduced hardware lifespan

**Recommendation**: Only overclock if experienced. Plot verification is essential.

---

## Additional Resources

- **[[Plot Format|Plot Format Specification]]** - Technical details on PoCX format
- **[[Miner Guide]]** - How to use plots for mining
- **[GitHub Repository](https://github.com/PoC-Consortium/pocx)** - Source code and issues
- **[Proof of Capacity Consortium](https://poc-consortium.org)** - Organization homepage

---

**Document Version**: 1.2.0
**Last Updated**: 2026-05-16
**Maintained by**: Proof of Capacity Consortium
