# PoCX Wiki

Welcome to the PoCX documentation wiki. PoCX is a high-performance Proof-of-Capacity mining framework written in Rust.

## Documentation

### User Guides

- **[[Plotter Guide]]** - Complete guide to creating PoCX plot files. Two plotters are shipped: **`pocx_plotter_v2`** is recommended for most users (GPU-fused pipeline, minimal host memory); **`pocx_plotter`** (v1) remains the fallback for GPUs with less than 3 GiB of memory.
- **[[Miner Guide]]** - Mining configuration and operation guide
- **[[Aggregator Guide]]** - Mining proxy/aggregator configuration and operation guide

### Technical Documentation

- **[[Plot Format]]** - PoCX plot format specification
- **[[Technical Details]]** - Nonce construction and security analysis

## Quick Links

- **[GitHub Repository](https://github.com/PoC-Consortium/pocx)** - Source code and releases
- **[Proof of Capacity Consortium](https://poc-consortium.org)** - Organization homepage

## What is PoCX?

PoCX is a next-generation Proof-of-Capacity framework that provides:

- **High Performance**: SIMD-optimized cryptographic operations (SSE2/AVX/AVX2/AVX512)
- **GPU Acceleration**: OpenCL support for faster plotting
- **Enhanced Security**: Fixed POC2 vulnerabilities (Helix attack prevention)
- **Scalable PoW**: Adjustable proof-of-work for plot generation
- **Multi-Chain Ready**: Support for multiple PoC blockchains

## Getting Started

1. **Create Plot Files**: Follow the [[Plotter Guide]] to generate plot files
2. **Configure Miner**: Set up your mining configuration using the [[Miner Guide]]
3. **Start Mining**: Begin mining with your pre-computed plot files

## About Proof of Capacity

Proof of Capacity is an eco-friendly consensus algorithm that uses pre-computed plot files stored on hard drives to participate in blockchain consensus. Unlike energy-intensive Proof-of-Work mining, PoC mining consumes minimal electricity after the initial plotting phase.

---

**Last Updated**: 2026-01-10
**Maintained by**: Proof of Capacity Consortium
