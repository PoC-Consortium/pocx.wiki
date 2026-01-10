# PoCX Miner User Guide

**Version**: 1.1.0
**Last Updated**: 2026-01-10

**Wiki Navigation**: [[Plotter Guide]] | **Miner Guide** *(you are here)* | [[Aggregator Guide]] | [[Plot Format]] | [[Technical Details]]

---

## Table of Contents

- [Introduction](#introduction)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Mining](#mining)
- [Advanced Configuration](#advanced-configuration)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## Introduction

### What is PoC Mining?

Proof-of-Capacity (PoC) mining is an energy-efficient consensus algorithm where miners use pre-computed plot files stored on hard drives to participate in blockchain validation. Instead of continuous computation like Proof-of-Work, PoC mining reads stored data from disk, consuming minimal electricity and hardware resources.

### How PoCX Miner Works

The PoCX miner:
1. **Connects** to mining pools or solo nodes via JSON-RPC 2.0
2. **Receives** new block information (generation signature, base target, height)
3. **Scans** plot files to find the best quality (deadline) for the block
4. **Submits** best available nonces to the network

### Key Features

- **Multi-chain mining**: Mine multiple PoC blockchains simultaneously with priority-based scheduling
- **On-the-fly compression**: Mine with lower-compression plots on higher-compression networks
- **SIMD optimizations**: Hardware-accelerated quality calculations (SSE2/AVX/AVX2/AVX512)
- **Direct I/O support**: Bypass OS cache for predictable disk performance
- **CPU thread pinning**: Optimize NUMA systems for better cache locality
- **Flexible logging**: Console and file logging with rotation
- **Quality filtering**: Submit only the best qualities at account/chain/pool levels
- **Benchmarking modes**: Test I/O and CPU performance independently
- **HDD power management**: Keep drives awake during mining

---

## Requirements

### Operating Systems

- **Linux**: Fully supported (kernel 2.6+, glibc 2.17+)
- **Windows**: Fully supported (Windows 10 1809+ or Windows 11)
- **macOS**: Fully supported (macOS 10.15 Catalina or later)

### Hardware Requirements

#### Minimum
- **CPU**: x86_64 processor with SSE2 support
- **RAM**: 1 GB
- **Storage**: Existing plot files (see [[Plotter Guide]])

#### Recommended
- **CPU**: Multi-core processor with AVX2 support
- **RAM**: 2-4 GB for multi-chain mining
- **Storage**: High-capacity HDDs or SSDs with plot files

### Software Requirements

- **Rust**: 1.91.0-nightly or later (for building from source)
- **Network**: Internet connection to mining pool or solo node
- **Plot Files**: Pre-generated PoCX format plots (create with [[Plotter Guide|pocx_plotter]])

### Mining Setup

**Pool Mining**:
- Pool URL and API endpoint
- Optional: Authentication token

**Solo Mining**:
- Local node running with JSON-RPC endpoint
- Node must be synchronized

---

## Installation

### Option 1: Building from Source

#### Step 1: Install Rust Nightly Toolchain

If you don't have Rust installed, visit [rustup.rs](https://rustup.rs) and follow the installation instructions.

```bash
# Install nightly toolchain
rustup toolchain install nightly --component rustfmt clippy

# Navigate to PoCX directory
cd /path/to/pocx

# Set nightly as default for this project
rustup override set nightly
```

#### Step 2: Build PoCX Miner

```bash
cargo build --release -p pocx_miner
```

#### Step 3: Locate Binary

After successful build, the miner binary will be at:
```
./target/release/pocx_miner
```

Optional: Copy to system PATH:
```bash
sudo cp ./target/release/pocx_miner /usr/local/bin/
```

### Option 2: Pre-built Binaries

Pre-built binaries may be available from [GitHub Releases](https://github.com/PoC-Consortium/pocx/releases) (check for availability).

---

## Configuration

The miner uses a YAML configuration file to define mining behavior. By default, it looks for `miner_config.yaml` in the current directory.

### Basic Configuration File

Create `miner_config.yaml`:

```yaml
# Network Configuration
chains:
  - name: 'PoCX Pool'
    rpc_transport: http
    rpc_host: 'pool.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    block_time_seconds: 120
    submission_mode: pool

# Polling Settings
get_mining_info_interval: 1000
timeout: 5000

# Plot Directories
plot_dirs:
  - '/path/to/plots'

# HDD Settings
hdd_use_direct_io: true
hdd_wakeup_after: 30
hdd_read_cache_in_warps: 16

# Mining Settings
enable_on_the_fly_compression: true

# CPU Settings
cpu_threads: 0
cpu_thread_pinning: true

# Logging
show_progress: true
console_log_level: 'info'
logfile_log_level: 'warn'
logfile_max_count: 10
logfile_max_size: 20
```

### Configuration File Structure

#### Chain Configuration

Each chain represents a mining target (pool, solo node, or aggregator).

**Transport Types**:
- `http`: HTTP transport (default)
- `https`: HTTPS transport (for remote pools)
- `ipc`: IPC transport (Unix socket / Windows named pipe)

**Authentication Types**:
- `none`: No authentication (for open pools or testing)
- `user_pass`: Username/password (Basic auth)
- `cookie`: Bitcoin Core cookie file (requires cookie_path)

**Submission Modes**:
- `wallet`: Solo mining - submits best deadline globally (for local node)
- `pool`: Pool mining - submits per-account (for mining pools)

```yaml
chains:
  - name: 'Chain Name'
    rpc_transport: http
    rpc_host: 'pool.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    block_time_seconds: 120
    submission_mode: pool
    target_quality: 1000000

    # Optional: Per-account overrides
    accounts:
      - account: 'hex-payload'
        target_quality: 500000
```

**Field Details**:

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | String | Yes | - | Human-readable identifier for logs |
| `rpc_transport` | String | No | http | Transport type (http, https, ipc) |
| `rpc_host` | String | Yes* | - | Hostname or IP (for http/https) |
| `rpc_port` | u16 | Yes* | - | Port number (for http/https) |
| `ipc_path` | String | Yes* | - | Socket path (for ipc transport) |
| `rpc_auth` | Object | Yes | - | Authentication configuration |
| `block_time_seconds` | u64 | No | 120 | Expected block time for capacity calculation |
| `submission_mode` | String | No | pool | Submission mode (pool or wallet) |
| `target_quality` | u64 | No | None | Only submit if quality < this value |
| `accounts` | Array | No | [] | Per-account configuration overrides |

*Required fields depend on transport: `rpc_host`/`rpc_port` for http/https, `ipc_path` for ipc.

**Cookie Paths** (for `type: cookie`):
```
Windows: C:\Users\<user>\AppData\Local\Bitcoin-PoCX\testnet\.cookie
Linux:   ~/.bitcoin-pocx/testnet/.cookie
macOS:   ~/Library/Application Support/Bitcoin-PoCX/testnet/.cookie
```

**IPC Paths** (for `rpc_transport: ipc`):
```
Unix:    /home/user/.bitcoin-pocx/testnet/bitcoind.sock
Windows: \\.\pipe\bitcoin-pocx-testnet
```

#### Polling Settings

```yaml
get_mining_info_interval: 1000  # Milliseconds between getMiningInfo calls
timeout: 5000                   # HTTP request timeout in milliseconds
```

**Recommendations**:
- **Pool mining**: 1000-3000ms interval
- **Solo mining**: 1000-5000ms interval (longer OK if low block frequency)
- **Timeout**: 5000-10000ms (allow time for slow networks)

#### Plot Directories

```yaml
plot_dirs:
  - '/path/to/plots1'
  - '/path/to/plots2'
  - '/mnt/external/plots'
```

**Notes**:
- Supports multiple directories
- Can be on different filesystems/disks
- Reads all `.pocx` files in specified directories
- Subdirectories are not scanned recursively

#### HDD Configuration

```yaml
hdd_use_direct_io: true         # Use O_DIRECT flag
hdd_wakeup_after: 30            # HDD wakeup interval in seconds
hdd_read_cache_in_warps: 16     # Buffer size in warps
```

**Field Details**:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `hdd_use_direct_io` | bool | true | Bypass OS page cache with O_DIRECT |
| `hdd_wakeup_after` | i64 | 30 | Seconds between HDD wakeup reads (0=disabled) |
| `hdd_read_cache_in_warps` | u64 | 16 | Buffer size in warps (must be power of 2) |

**Buffer Size Calculation**:
```
Buffer = warps × 4096 nonces × 64 bytes/scoop
16 warps = 16 × 4096 × 64 = 4,194,304 bytes = 4 MiB
```

**Direct I/O**:
- **Enabled**: Predictable performance, doesn't pollute page cache
- **Disabled**: May be required for network shares (NFS/SMB)

**HDD Wakeup**:
- Prevents drives from spinning down during idle periods
- Performs small read on each disk when queue is empty
- Set to `0` to disable if not needed

**Cache Size**:
- Larger = more memory, potentially better I/O efficiency
- Smaller = less memory, better for systems with many disks
- **Must be power of 2** if compression is enabled (2, 4, 8, 16, 32, 64, ...)

#### Mining Configuration

```yaml
enable_on_the_fly_compression: true
```

Enables on-the-fly compression to mine lower-compression plots on higher-compression networks.

**Example**: Mine POCX1 plots on a POCX4 network by compressing in memory.

See [On-The-Fly Compression](#on-the-fly-compression) for details.

#### CPU Configuration

```yaml
cpu_threads: 0                  # 0 = auto-detect (all cores)
cpu_thread_pinning: true        # Pin threads to CPU cores
```

**Field Details**:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `cpu_threads` | usize | 0 | Number of threads (0 = auto) |
| `cpu_thread_pinning` | bool | true | Enable CPU affinity |

**Thread Count**:
- `0`: Auto-detect and use all logical cores (recommended)
- `> 0`: Specify exact thread count

**Thread Pinning**:
- Pins threads to specific CPU cores for better cache locality
- Improves performance on NUMA systems
- Minimal overhead, recommended to keep enabled

#### Logging Configuration

```yaml
show_progress: true
benchmark: 'disabled'

console_log_level: 'info'
logfile_log_level: 'warn'
logfile_max_count: 10
logfile_max_size: 20

console_log_pattern: "{({d(%H:%M:%S)} [{l}]):16.16} {m}{n}"
logfile_log_pattern: "{({d(%Y-%m-%d %H:%M:%S)} [{l}]):26.26} {m}{n}"
```

**Field Details**:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `show_progress` | bool | true | Show progress bar during scanning |
| `benchmark` | String | 'disabled' | Benchmark mode: disabled, I/O, CPU |
| `console_log_level` | String | 'info' | Console log level |
| `logfile_log_level` | String | 'warn' | File log level |
| `logfile_max_count` | u32 | 10 | Maximum number of log files |
| `logfile_max_size` | u64 | 20 | Max file size in MiB before rotation |
| `console_log_pattern` | String | (see above) | Console log format (log4rs syntax) |
| `logfile_log_pattern` | String | (see above) | File log format (log4rs syntax) |

**Log Levels** (most to least verbose):
- `trace`: Very detailed debug information
- `debug`: Debug information
- `info`: General informational messages
- `warn`: Warnings and issues
- `error`: Error conditions
- `off`: Disable logging

**Log Files**:
- Written to `log/miner.1.log`, `log/miner.2.log`, etc.
- Rotates when size exceeds `logfile_max_size`
- Keeps last `logfile_max_count` files

---

## Mining

### Starting the Miner

#### Default Configuration

```bash
pocx_miner
```

Looks for `miner_config.yaml` in the current directory.

#### Custom Configuration File

```bash
pocx_miner -c /path/to/my_miner_config.yaml
```

Or:

```bash
pocx_miner --config /path/to/my_miner_config.yaml
```

### Understanding Console Output

#### Startup Messages

```
PoCX Miner 1.0.0
High-performance PoCX cryptocurrency miner with SIMD optimizations
CPU: AMD Ryzen 9 5950X 16-Core Processor [using 32 of 32 cores + AVX2]
On-the-fly compression enabled. Buffer size: 16 warps, max compression steps: 4
Chain Configuration:
Priority 1 : (PoCX Pool) http://pool.example.com:8080/pocx
Priority 2 : (Secondary Chain) http://secondary.example.com:8080/pocx
Loading plots...
path=/path/to/plots, files=15, size=25.5000 TiB
..done. total drives=1, total capacity=25.5000 TiB
Starting mining...
```

**Key Information**:
- **CPU**: Processor name, thread count, SIMD extension detected
- **Compression**: On-the-fly compression status and buffer size
- **Chains**: Priority-ordered list of mining targets
- **Plots**: Total plot capacity per directory

#### New Block Message

```
new block  : [PoCX Pool:12345], gensig=...a1b2c3d4, base_target=180000, network_capacity=2.3 TiB, POCX4
```

**Fields**:
- **Chain name**: [PoCX Pool]
- **Height**: 12345
- **gensig**: Generation signature (abbreviated)
- **base_target**: Current difficulty
- **network_capacity**: Estimated network capacity
- **Compression**: Required compression level (POCX1-POCX16)

#### Scanning Messages

```
queue      : [Chain1:12345]:0.00%>
scanning   : [Chain1:12345], gensig=abcd...ef01, base_target=180000, scoop=1234
[Progress bar: 40%]
```

**queue**: Shows active scanning queue with chain, height, and progress
**scanning**: Current scan details
**Progress bar**: Visual representation of scan completion

#### Finished Scanning

```
finished   : [PoCX Pool:12345]: done after 8.45s.
```

Shows scan completion time.

#### Paused Scanning (Multi-Chain)

```
pausing    : [Secondary Chain]
paused     : [Secondary Chain:12344] after 3.2s at 42.50%.
```

Lower-priority chains are paused when higher-priority chains get new blocks.

#### Interrupted Scanning (Same Chain)

```
interrupt  : [PoCX Pool]: new block waiting...
unfinished : [PoCX Pool:12344:75.00%], gensig=...a1b2c3d4, base_target=180000
```

New block on same chain interrupts current scan.

#### Nonce Submission

```
accepted: height=12345, gensig=...a1b2c3d4, account=...12345678, seed=...abcdef12, nonce=987654, X=4, quality=123456, time=45
```

**Fields**:
- **height**: Block height
- **gensig**: Generation signature
- **account**: Account hex payload (last 8 chars shown)
- **seed**: Plot seed (last 8 chars shown)
- **nonce**: Nonce number
- **X**: Compression level (X1, X4, etc.)
- **quality**: Quality value (deadline in seconds)
- **time**: POC time (mining time in seconds)

### Monitoring

#### Quality Metrics

**Quality** (deadline) represents how many seconds after the last block your nonce is valid:

- **Lower is better**: 50,000 quality is better than 500,000
- **Target quality**: Only submit if below threshold
- **Effective plot size**: Quality reflects plot size relative to network capacity

#### Submission Confirmations

**Successful submission**:
```
accepted: height=12345, ..., quality=123456, time=45
```

**Server quality mismatch** (server calculated different quality):
```
[Error] quality mismatch: height=12345, ..., quality_server=123500
```

Minor differences are acceptable due to rounding. Large differences indicate potential issues.

**Submission rejected**:
```
[Error] submission not accepted: height=12345, ...
    code: 400
    message: Stale nonce
```

Common rejection reasons:
- Block already found
- Nonce too old
- Quality too high
- Invalid nonce

#### Network Capacity

Displayed on each new block:
```
network_capacity=2.3 TiB
```

**Calculation**:
```
genesis_base_target = 2^42 / block_time_seconds
capacity_ratio = genesis_base_target / current_base_target
network_capacity = capacity_ratio × 2^40 bytes
```

**Interpretation**:
- Higher base_target = lower difficulty = more miners/capacity
- Lower base_target = higher difficulty = fewer miners/capacity

#### Error Messages

**Connection errors**:
```
[PoCX Pool], error getting mining info => connection outage...
```

Miner will retry automatically. Once resolved:
```
[PoCX Pool]: outage resolved.
```

**Plot read errors**:
```
[Error] reader: error reading chunk from plot_file.pocx: I/O error -> skip rest of plot
```

Indicates disk issues. Check disk health and plot file integrity.

---

## Advanced Configuration

### Pool Mining Setup

**Pool with Basic auth** (most common):
```yaml
chains:
  - name: 'My Pool'
    rpc_transport: https
    rpc_host: 'pool.pocx.io'
    rpc_port: 443
    rpc_auth:
      type: user_pass
      username: 'miner'
      password: 'your-password-here'
    block_time_seconds: 120
    submission_mode: pool
    target_quality: 1000000
```

**Open pool** (no authentication):
```yaml
chains:
  - name: 'Community Pool'
    rpc_transport: http
    rpc_host: 'pool.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    block_time_seconds: 120
    submission_mode: pool
```

**Pool-specific considerations**:
- **rpc_auth**: Obtain credentials from pool registration
- **target_quality**: Pool may enforce minimum; set yours higher to reduce submissions
- **submission_mode**: Use `pool` for pool mining (per-account submission)

### Solo Mining Setup

**Via HTTP with cookie auth** (recommended):
```yaml
chains:
  - name: 'Bitcoin-PoCX Testnet'
    rpc_transport: http
    rpc_host: '127.0.0.1'
    rpc_port: 18332
    rpc_auth:
      type: cookie
      cookie_path: '/home/yourname/.bitcoin-pocx/testnet/.cookie'
    block_time_seconds: 120
    submission_mode: wallet
```

**Via IPC socket** (faster for local node):
```yaml
chains:
  - name: 'Bitcoin-PoCX IPC'
    rpc_transport: ipc
    ipc_path: '/home/yourname/.bitcoin-pocx/testnet/bitcoind.sock'
    rpc_auth:
      type: cookie
      cookie_path: '/home/yourname/.bitcoin-pocx/testnet/.cookie'
    block_time_seconds: 120
    submission_mode: wallet
```

**Via IPC on Windows**:
```yaml
chains:
  - name: 'Bitcoin-PoCX IPC (Windows)'
    rpc_transport: ipc
    ipc_path: '\\.\pipe\bitcoin-pocx-testnet'
    rpc_auth:
      type: cookie
      cookie_path: 'C:\Users\YourName\AppData\Local\Bitcoin-PoCX\testnet\.cookie'
    block_time_seconds: 120
    submission_mode: wallet
```

**Requirements**:
- Local node must be running and synchronized
- Node must expose JSON-RPC endpoint or IPC socket
- Use `submission_mode: wallet` for solo mining

**Performance tip**: Use IPC transport for lowest latency with local nodes.

### Multi-Chain Mining

Mine multiple blockchains simultaneously with priority-based scheduling:

```yaml
chains:
  - name: 'Primary Chain'
    rpc_transport: http
    rpc_host: 'primary.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    block_time_seconds: 240
    submission_mode: pool
    target_quality: 500000

  - name: 'Secondary Chain'
    rpc_transport: http
    rpc_host: 'secondary.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    block_time_seconds: 120
    submission_mode: pool
    target_quality: 1000000

  - name: 'Tertiary Chain'
    rpc_transport: http
    rpc_host: 'tertiary.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    block_time_seconds: 300
    submission_mode: pool
```

**Priority System**:
1. **Order matters**: First chain = highest priority
2. **Pausing**: Lower-priority scans pause when higher-priority chains get new blocks
3. **Resume**: Paused scans resume from where they left off
4. **No cancellation**: Scans are paused, not canceled

**Strategy**:
- Put most profitable chain first
- Put fastest block time chains at higher priority
- Balance between expected reward and probability

### Per-Account Configuration

Override chain settings for specific accounts:

```yaml
chains:
  - name: 'Multi-Account Pool'
    rpc_transport: http
    rpc_host: 'pool.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    submission_mode: pool
    target_quality: 1000000

    accounts:
      - account: '1212121212121212121212121212121212121212'
        target_quality: 500000

      - account: 'abcdabcdabcdabcdabcdabcdabcdabcdabcdabcd'
        target_quality: 2000000
```

**Account field**: 40-character hex payload from plot filename (not full address)

**Use cases**:
- Different quality targets per account
- Pool account segregation

### Quality Filtering Hierarchy

Quality filters are applied in order (most restrictive wins):

1. **Account-specific** `target_quality` (from `accounts` section)
2. **Chain-level** `target_quality`
3. **Pool-provided** `target_quality` (from `getMiningInfo` response)

**Example**:
- Account quality: 500,000
- Chain quality: 1,000,000
- Pool quality: 2,000,000
- **Effective limit**: 500,000 (most restrictive)

### Authentication Options

#### No Authentication

For open pools or testing:

```yaml
chains:
  - name: 'Open Pool'
    rpc_transport: http
    rpc_host: 'pool.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    submission_mode: pool
```

#### Basic Authentication (Username/Password)

For pools requiring login credentials:

```yaml
chains:
  - name: 'Authenticated Pool'
    rpc_transport: https
    rpc_host: 'pool.pocx.io'
    rpc_port: 443
    rpc_auth:
      type: user_pass
      username: 'your-username'
      password: 'your-password'
    submission_mode: pool
```

#### Cookie File Authentication

For Bitcoin Core-style nodes that use cookie authentication:

```yaml
chains:
  - name: 'Local Node'
    rpc_transport: http
    rpc_host: '127.0.0.1'
    rpc_port: 18332
    rpc_auth:
      type: cookie
      cookie_path: '/home/yourname/.bitcoin-pocx/testnet/.cookie'
    submission_mode: wallet
```

Cookie file is automatically read and credentials are extracted.

### On-The-Fly Compression

Mine lower-compression plots on higher-compression networks by compressing in memory.

```yaml
enable_on_the_fly_compression: true
hdd_read_cache_in_warps: 16  # Must be power of 2
```

#### How It Works

**Example**: POCX1 plot on POCX4 network
1. Read POCX1 data from disk
2. Apply XOR-based compression in memory (3 steps: X1 → X2 → X3 → X4)
3. Mine the POCX4 data

**Formula**: Compression steps = log2(target / source)
- POCX1 → POCX2: 1 step (divide by 2)
- POCX1 → POCX4: 2 steps (divide by 4)
- POCX1 → POCX8: 3 steps (divide by 8)

#### Maximum Compression Steps

Determined by buffer size:
```
max_steps = log2(hdd_read_cache_in_warps)
```

**Examples**:
- 16 warps → 4 steps (POCX1 can compress to POCX16)
- 32 warps → 5 steps (POCX1 can compress to POCX32)
- 64 warps → 6 steps (POCX1 can compress to POCX64)

#### SIMD Acceleration

Compression uses SIMD instructions for performance:
- **AVX-512F**: 64 bytes/instruction (fastest)
- **AVX2**: 32 bytes/instruction
- **AVX**: 32 bytes/instruction
- **SSE2**: 16 bytes/instruction
- **Fallback**: Scalar byte-by-byte

Automatically detected and used at runtime.

#### Configuration Requirements

- `enable_on_the_fly_compression` must be `true`
- `hdd_read_cache_in_warps` must be **power of 2** (2, 4, 8, 16, 32, ...)

#### Performance Impact

**Benefits**:
- Mine any network with lower-compression plots
- No need to re-plot for different networks

**Costs**:
- Increased CPU usage (XOR operations)
- Slightly slower scanning (5-15% overhead)

Generally worth the tradeoff for multi-chain mining.

### Performance Tuning

#### Thread Count Optimization

**Auto-detection** (recommended):
```yaml
cpu_threads: 0
```

**Manual tuning**:
```yaml
cpu_threads: 16  # Use 16 threads instead of all available
```

**When to reduce threads**:
- System becomes unresponsive
- Mining alongside other applications
- Thermal throttling on hot systems

**When to use all threads**:
- Dedicated mining system
- Good cooling
- Maximize throughput

#### Cache Sizing

Larger cache = more memory, potentially better I/O:

```yaml
hdd_read_cache_in_warps: 32  # 32 warps = 8 MiB buffer
```

**Recommendations**:
- **Few disks (1-5)**: 16-32 warps
- **Many disks (6-20)**: 8-16 warps
- **Memory-constrained**: 4-8 warps
- **Abundant memory**: 32-64 warps

**Constraint**: Must be power of 2 if compression enabled.

#### I/O Optimization

**Enable Direct I/O** (default):
```yaml
hdd_use_direct_io: true
```

**Disable for network shares**:
```yaml
hdd_use_direct_io: false
```

**HDD Wakeup**:
```yaml
hdd_wakeup_after: 30  # Wake HDDs every 30 seconds
```

Set to `0` if:
- Using SSDs (no spin-down)
- Power management disabled
- Want to allow drives to sleep

### Benchmarking

Test I/O and CPU performance independently.

#### I/O Benchmark

Measure disk read performance:

```yaml
benchmark: 'I/O'
```

**Behavior**:
- Reads plot files from disk
- Skips quality calculation
- Shows effective disk throughput

**Use case**: Test storage performance, identify slow disks.

#### CPU Benchmark

Measure computation performance:

```yaml
benchmark: 'CPU'
```

**Behavior**:
- Skips disk reads (uses dummy data)
- Performs quality calculations
- Shows effective hashing throughput

**Use case**: Test CPU and SIMD performance.

#### Disable Benchmark (Normal Mining)

```yaml
benchmark: 'disabled'
```

Default setting for production mining.

---

## Troubleshooting

### Configuration Issues

#### Config File Not Found

**Error**:
```
Failed to open config file 'miner_config.yaml': No such file or directory
```

**Solutions**:
1. Ensure `miner_config.yaml` exists in current directory
2. Specify path explicitly: `pocx_miner -c /path/to/miner_config.yaml`
3. Check file permissions: `chmod 644 miner_config.yaml`

#### Invalid YAML Syntax

**Error**:
```
failed to parse config
```

**Solutions**:
1. Validate YAML syntax with online validator
2. Check indentation (use spaces, not tabs)
3. Ensure quotes match (`'` or `"`)
4. Verify no trailing commas

#### Invalid Plot Directory

**Warning**:
```
[Warn] path /invalid/path does not exist
[Warn] path /some/file is not a directory
```

**Solutions**:
- Create directory: `mkdir -p /path/to/plots`
- Check path spelling and capitalization
- Verify mount points (external drives)

#### No Plots Found

**Warning**:
```
[Warn] no plots in /path/to/plots
```

**Solutions**:
1. Verify plot files exist: `ls /path/to/plots/*.pocx`
2. Check plot file extension (`.pocx`, not `.tmp`)
3. Ensure plots are readable: `chmod 644 /path/to/plots/*.pocx`

#### Invalid Cache Size for Compression

**Error**:
```
Configuration error: hdd_read_cache_in_warps (12) must be power of 2 for compression (2, 4, 8, 16, 32, ...)
```

**Solution**:
Set to power of 2: 2, 4, 8, 16, 32, 64, 128

### Connection Issues

#### Cannot Connect to Pool/Node

**Error**:
```
[Chain Name], error getting mining info => connection outage...
```

**Diagnostics**:
1. Check network connectivity: `ping pool.example.com`
2. Verify URL is correct (protocol, host, port)
3. Test endpoint manually:
   ```bash
   curl -X POST http://pool.example.com:8080/pocx \
     -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","method":"getMiningInfo","params":[],"id":1}'
   ```

**Solutions**:
- Fix URL in config (check for typos)
- Verify pool/node is online
- Check firewall rules
- Increase timeout: `timeout: 10000`

#### Authentication Failures

**Symptoms**:
- Submissions rejected with 401/403 errors
- Connection immediately fails

**Solutions**:
1. Verify `auth_token` is correct
2. Check pool account is active
3. Verify custom headers if required
4. Contact pool support for token issues

#### Timeout Errors

**Error**:
```
[Chain], error getting mining info => timeout after 5000ms
```

**Solutions**:
1. Increase timeout: `timeout: 10000`
2. Check network latency: `ping pool.example.com`
3. Try different pool/node if consistently slow

### Plot Reading Issues

#### Direct I/O Errors

**Error**:
```
[Error] reader: Direct I/O error: Invalid argument
```

**Solutions**:
1. Disable Direct I/O: `hdd_use_direct_io: false`
2. Check filesystem compatibility (network shares often don't support it)
3. Verify sector alignment

#### Slow Read Performance

**Symptoms**:
- Scanning takes much longer than expected
- Progress bar moves slowly

**Diagnostics**:
1. Run I/O benchmark: `benchmark: 'I/O'`
2. Check disk health: `smartctl -a /dev/sdX` (Linux)
3. Monitor I/O: `iostat -x 5` (Linux) or Task Manager (Windows)

**Solutions**:
1. Verify disks are spinning (not in standby)
2. Enable HDD wakeup: `hdd_wakeup_after: 30`
3. Check for failing drives (reallocated sectors)
4. Reduce concurrent operations
5. Enable Direct I/O: `hdd_use_direct_io: true`

#### File Permission Problems

**Error**:
```
[Error] reader: Permission denied: /path/to/plot.pocx
```

**Solutions**:
1. Fix permissions: `chmod 644 /path/to/plots/*.pocx`
2. Check directory permissions: `chmod 755 /path/to/plots`
3. Verify ownership: `chown user:group /path/to/plots/*.pocx`
4. Run miner with appropriate user (avoid root)

### Quality Submission Issues

#### Rejected Submissions

**Error**:
```
[Error] submission not accepted: height=12345, ...
    code: 400
    message: Nonce too old
```

**Common rejection reasons**:

| Message | Cause | Solution |
|---------|-------|----------|
| `Nonce too old` | Block already found | Normal, not an issue |
| `Stale nonce` | Block height mismatch | Ensure node is synchronized |
| `Quality too high` | Doesn't meet requirements | Reduce `target_quality` or mine more |
| `Invalid nonce` | Plot corruption | Verify plot file integrity |
| `Rate limit exceeded` | Too many submissions | Increase `target_quality` |

#### Wrong Height Errors

**Symptoms**:
- Submissions for wrong block height
- Frequent "stale nonce" rejections

**Causes**:
1. Pool/node out of sync
2. Network latency
3. System time incorrect

**Solutions**:
1. Verify node is synchronized
2. Check system time: `date` (should match UTC)
3. Sync system time: `ntpdate pool.ntp.org`
4. Try different pool if persistent

#### Quality Mismatch

**Warning**:
```
[Error] quality mismatch: height=12345, ..., quality_server=350
```

**Cause**: Plot corruption or bug

**Solutions**:
1. Verify plot file with `pocx_verifier`
2. If persistent: Re-plot the file

### Performance Issues

#### Low Hash Rate

**Symptoms**:
- Scanning takes much longer than expected
- CPU usage low

**Diagnostics**:
1. Check SIMD detection in startup: Should see AVX2 or better
2. Run CPU benchmark: `benchmark: 'CPU'`
3. Monitor CPU usage

**Solutions**:
1. Verify SIMD optimizations: Startup should show AVX2+
2. Ensure cpu_threads = 0 (auto-detect)
3. Enable thread pinning: `cpu_thread_pinning: true`
4. Check thermal throttling (cooling)
5. Update to latest version

#### High Memory Usage

**Symptoms**:
- System runs out of memory
- Miner crashes with OOM

**Solutions**:
1. Reduce cache size: `hdd_read_cache_in_warps: 8`
2. Reduce thread count: `cpu_threads: 8`
3. Close other applications
4. Add more RAM
5. Disable compression: `enable_on_the_fly_compression: false`

#### System Unresponsive

**Symptoms**:
- Mouse/keyboard lag during mining
- Other applications slow

**Solutions**:
1. Reduce threads: `cpu_threads: 12` (leave some for system)
2. Increase polling interval: `get_mining_info_interval: 3000`
3. Disable progress bar: `show_progress: false`
4. Use lower log level: `console_log_level: 'warn'`

### Multi-Chain Issues

#### Lower Priority Chain Never Mines

**Symptoms**:
- Secondary/tertiary chains always paused
- Never get to mine lower-priority chains

**Causes**:
- Higher-priority chain has constant new blocks
- Block times too short

**Solutions**:
1. Reorder chains (put slower chain first)
2. Mine only one chain if conflicts persistent
3. Use separate miner instances for different chains

#### Excessive Pausing/Resuming

**Symptoms**:
- Constant pause/resume cycles
- Low efficiency

**Solutions**:
1. Reduce chain count
2. Reorder by block time (longer first)
3. Increase `get_mining_info_interval` to reduce polling

---

## FAQ

### General Mining Questions

#### What's a good quality/deadline?

Quality depends on your plot size relative to network capacity:

**Formula**:
```
Expected quality = (network_capacity / plot_size) × block_time
```

**Example** (100 TiB plots, 5 PiB network, 240s blocks):
```
Expected = (5000 TiB / 100 TiB) × 240s = 12,000 seconds
```

**Rule of thumb**:
- Quality < 100,000: Excellent (likely to win)
- Quality < 500,000: Very good (frequent submissions)
- Quality < 1,000,000: Good (regular submissions)
- Quality > 5,000,000: Poor (rare submissions)

#### Why aren't my submissions accepted?

**Common reasons**:

1. **Quality too high**: Your quality doesn't meet pool/network requirements
   - Solution: Mine more, increase plot size, or lower `target_quality` to submit more

2. **Stale nonce**: Block already found by someone else
   - Normal in competitive mining, not an issue

3. **Node out of sync**: Pool/node not synchronized
   - Verify node is caught up with blockchain

4. **Plot corruption**: Invalid data in plot file
   - Verify plots with `pocx_verifier`

5. **Configuration error**: Wrong account ID or setup
   - Double-check configuration

#### How do I calculate my effective plot size?

**Effective size** considers compression:

```
Effective size = Physical size × Compression factor
```

**Example**:
- 100 TiB of POCX4 plots
- Compression factor = 4
- Effective size = 100 × 4 = 400 TiB

Networks requiring POCX4 treat your 100 TiB POCX4 plots as 400 TiB relative to POCX1.

#### What is network capacity?

**Network capacity** is the estimated total effective plot size of all miners on the network.

**Calculation** (displayed on each block):
```
genesis_base_target = 2^42 / block_time_seconds
capacity_ratio = genesis_base_target / current_base_target
network_capacity = capacity_ratio × 2^40 bytes
```

**Interpretation**:
- Your chances of winning ≈ (your plots / network capacity)
- Higher network capacity = more competition
- Lower network capacity = better odds

#### Should I use Direct I/O?

**Yes (default)**, unless:
- Mining from network shares (NFS, SMB)
- Filesystem doesn't support it
- Experiencing compatibility issues

**Benefits**:
- Predictable performance
- Doesn't pollute OS page cache
- Better for dedicated mining systems

**Disable** with `hdd_use_direct_io: false` if needed.

### Configuration Questions

#### Can I mine multiple pools/chains simultaneously?

**Yes!** Configure multiple chains in `miner_config.yaml`:

```yaml
chains:
  - name: 'Chain 1'
    rpc_transport: http
    rpc_host: 'chain1.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    submission_mode: pool

  - name: 'Chain 2'
    rpc_transport: http
    rpc_host: 'chain2.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    submission_mode: pool
```

Chains are mined by priority (order in config). See [Multi-Chain Mining](#multi-chain-mining).

#### How do I mine solo?

Configure your local node:

```yaml
chains:
  - name: 'Solo Node'
    rpc_transport: http
    rpc_host: '127.0.0.1'
    rpc_port: 18332
    rpc_auth:
      type: cookie
      cookie_path: '/home/yourname/.bitcoin-pocx/testnet/.cookie'
    block_time_seconds: 120
    submission_mode: wallet
```

**Requirements**:
- Node must be running and synchronized
- JSON-RPC endpoint or IPC socket enabled
- Use `submission_mode: wallet` for solo mining

#### What polling interval should I use?

**Recommendations**:

| Scenario | Interval |
|----------|----------|
| Pool mining | 1000-3000ms |
| Solo mining | 1000-5000ms |
| Slow network | 3000-5000ms |
| Fast network | 1000-2000ms |

```yaml
get_mining_info_interval: 1000  # 1 second (default)
```

Balance between:
- **Faster**: Catch new blocks quickly, more network traffic
- **Slower**: Less network traffic, slightly delayed block detection

#### How do I limit submissions?

Set `target_quality` to only submit your best nonces:

```yaml
chains:
  - name: 'Pool'
    rpc_transport: http
    rpc_host: 'pool.example.com'
    rpc_port: 8080
    rpc_auth:
      type: none
    submission_mode: pool
    target_quality: 1000000  # Only submit if quality < 1,000,000
```

**Benefits**:
- Reduce network traffic
- Avoid rate limits
- Submit only competitive nonces

**Drawback**:
- May miss some potential wins if set too high

### Performance Questions

#### How much CPU does mining use?

**During scanning**: Near 100% of allocated threads
**Between scans**: Minimal (<5%)

**Control with**:
```yaml
cpu_threads: 8  # Limit to 8 threads instead of all cores
```

#### How much memory does mining use?

**Base usage**: ~100-500 MB
**Plus cache**: `hdd_read_cache_in_warps × 256 KiB × num_disks`

**Example** (16 warps, 5 disks):
```
Cache = 16 × 4 MiB × 5 = 320 MiB
Total ≈ 320 MB + 200 MB = 520 MB
```

**Control with**:
```yaml
hdd_read_cache_in_warps: 8  # Reduce cache size
```

#### How can I improve mining performance?

**Optimization checklist**:

1. ✅ **Ensure AVX2 support**: Check startup for "AVX2" or "AVX512"
2. ✅ **Enable thread pinning**: `cpu_thread_pinning: true`
3. ✅ **Use all CPU threads**: `cpu_threads: 0`
4. ✅ **Enable Direct I/O**: `hdd_use_direct_io: true`
5. ✅ **Keep HDDs awake**: `hdd_wakeup_after: 30`
6. ✅ **Optimize cache size**: Try 16-32 warps for few disks
7. ✅ **Check disk health**: Failing drives slow everything
8. ✅ **Close background apps**: Free resources for mining

### Compression Questions

#### What is on-the-fly compression?

Compress lower-compression plots in memory to mine higher-compression networks.

**Example**: Mine POCX1 plots on POCX4 network
- Read POCX1 from disk
- Compress to POCX4 in RAM
- Mine as POCX4

**Enable with**:
```yaml
enable_on_the_fly_compression: true
```

#### Does compression slow down mining?

**Yes, slightly**: 5-15% overhead for compression operations.

**Benefits outweigh costs**:
- No need to re-plot for different compression levels
- Multi-chain mining with single plot set
- Flexibility to mine any network

#### What compression level should I plot at?

**Recommendation**: Plot at **X1** (minimum compression)

**Reasoning**:
- Fastest plotting
- Lowest memory requirements
- On-the-fly compression allows mining any network
- Maximum flexibility

Only plot at higher compression if:
- Dedicated to single high-compression network
- Have abundant resources (RAM, CPU)
- Want to maximize plot value per TiB

---

## Additional Resources

- **[[Plotter Guide]]** - Create plot files
- **[[Plot Format|Plot Format Specification]]** - Technical format details
- **[GitHub Repository](https://github.com/PoC-Consortium/pocx)** - Source code and issues
- **[Proof of Capacity Consortium](https://poc-consortium.org)** - Organization homepage

---

**Document Version**: 1.1.0
**Last Updated**: 2026-01-10
**Maintained by**: Proof of Capacity Consortium
