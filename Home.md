# myelin-accelerator

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/myelin-accelerator?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

**Blackwell-first CUDA kernels + safe Rust FFI for neuromorphic inference, SAT search, and routing-heavy GPU work.**

**Version:** 0.2.0 | **Edition:** 2024 | **License:** MIT OR Apache-2.0

Low-level compute layer: first-party `cu/*.cu` → PTX (`sm_120`), `cust` load/launch wrappers, host binary/ternary bitpacking, **group-scaled packed ternary GEMV/GEMM kernels** for SAAQ-style quantized inference, and a CPU-safe stub when `cuda` is off. Not an experiment orchestrator or training framework.

## Features

| Area | Capability |
|------|------------|
| Quantized matmul | **Packed ternary GEMV/GEMM** (`cu/ternary_gemm.cu`): `y = scale(W) @ x`, `C = scale(W) @ B`, group-scaled f32 scales, optional zero-trit skipping, NVTX ranges |
| Spiking | Poisson encode, LIF, STDP, reduce passes |
| Similarity / routing | Batched cosine + warp top-k |
| SAT | Parallel walkers, aux reduce (no hot-path `atomicMin`) |
| Host packing | Binary (1-bit) / ternary (2-bit) layouts |
| Build | `build.rs` / CMake `nvcc -ptx`, embedded PTX |
| Features | default stub · `cuda` · `bench` |

## Public API (crate root)

| Symbol | Role |
|--------|------|
| `GpuAccelerator` | Context + launches (incl. `ternary_gemv` / `ternary_gemm`) |
| `GpuContext` | Device / primary context |
| `GpuBuffer` | Device buffer helper |
| `KernelModule` | Loaded PTX + `get_function` |
| `GpuError` | Error type |
| `bitpacking` | `pack_binary` / `pack_ternary` / unpack |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Wiki map + Cubic outline |
| [Getting Started](Getting-Started) | Install, features, smoke tests |
| [Architecture](Architecture) | Ownership boundary |
| [Hardware Targets](Hardware-Targets) | sm_120 / VRAM discipline |
| [Project Structure](Project-Structure) | Tree |
| [Kernels](Kernels) | Spiking, SAT, similarity, ternary symbols |
| [Bitpacking](Bitpacking) | Host pack layouts |
| [GpuAccelerator API](GpuAccelerator-API) | Wrappers vs raw launches |
| [Kernel Loading](Kernel-Loading) | PTX embed + JIT |
| [GPU Memory](GPU-Memory) | `GpuBuffer` |
| [Cargo Features](Cargo-Features) | Feature matrix |
| [PTX Pipeline](PTX-Pipeline) | build.rs / CMake |
| [Testing](Testing) | CPU + ignored GPU |
| [CI and Quality](CI-and-Quality) | GHA + CUDA 13.3.1 |
| [Benchmarking](Benchmarking) | `examples/benchmark` |
| [Ecosystem](Ecosystem) | Consumers / siblings |
| [Glossary](Glossary) | Terms |

## Quick start

```toml
[dependencies]
myelin-accelerator = { git = "https://github.com/Limen-Neural/myelin-accelerator", features = ["cuda"] }
```

```rust
use myelin_accelerator::{GpuAccelerator, bitpacking};

let gpu = GpuAccelerator::new();
if gpu.is_ready() {
    // launch wrappers when a device is present
}
let packed = bitpacking::pack_ternary(&[-1, 0, 1, 1]);
let _ = packed;
```

CPU-safe:

```bash
cargo test --locked
cargo build --locked --no-default-features
```

## Docs

- In-repo: [docs/ARCHITECTURE.md](https://github.com/Limen-Neural/myelin-accelerator/blob/main/docs/ARCHITECTURE.md)
- Cubic AI wiki: [Limen-Neural/myelin-accelerator](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction)

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*

*Devin DeepWiki: [myelin-accelerator](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/myelin-accelerator?branch=main) @ `26651ca`*
