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

## Devin DeepWiki mirror

Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `26651ca`, branch `main`) by **Devin (Cognition)**.

- [1. Overview](deepwiki/1-Overview)
- [1.1. Getting Started](deepwiki/1.1-Getting-Started)
- [1.2. Repository Layout](deepwiki/1.2-Repository-Layout)
- [2. Core Architecture](deepwiki/2-Core-Architecture)
- [2.1. Public API and Feature Flags](deepwiki/2.1-Public-API-and-Feature-Flags)
- [2.2. GPU Abstraction Layer (src/gpu/)](deepwiki/2.2-GPU-Abstraction-Layer-srcgpu)
- [2.2.1. GpuAccelerator](deepwiki/2.2.1-GpuAccelerator)
- [2.2.2. GpuContext, GpuBuffer, and GpuError](deepwiki/2.2.2-GpuContext-GpuBuffer-and-GpuError)
- [2.2.3. KernelModule and PTX Loading](deepwiki/2.2.3-KernelModule-and-PTX-Loading)
- [2.3. CPU Stub (src/gpu_stub.rs)](deepwiki/2.3-CPU-Stub-srcgpu-stubrs)
- [3. CUDA Kernels (cu/)](deepwiki/3-CUDA-Kernels-cu)
- [3.1. Shared Utilities (cu/common.cuh)](deepwiki/3.1-Shared-Utilities-cucommoncuh)
- [3.2. Spiking Network Kernels (cu/spiking_network.cu)](deepwiki/3.2-Spiking-Network-Kernels-cuspiking-networkcu)
- [3.3. SAT Solver Kernels (cu/satsolver.cu)](deepwiki/3.3-SAT-Solver-Kernels-cusatsolvercu)
- [3.4. Vector Similarity Kernels (cu/vector_similarity.cu)](deepwiki/3.4-Vector-Similarity-Kernels-cuvector-similaritycu)
- [3.5. Ternary GEMM Kernels (cu/ternary_gemm.cu)](deepwiki/3.5-Ternary-GEMM-Kernels-cuternary-gemmcu)
- [4. Bitpacking System (src/bitpacking.rs)](deepwiki/4-Bitpacking-System-srcbitpackingrs)
- [4.1. Binary and Ternary Packing](deepwiki/4.1-Binary-and-Ternary-Packing)
- [4.2. Group Scaling and Reference Implementations](deepwiki/4.2-Group-Scaling-and-Reference-Implementations)
- [5. Build System](deepwiki/5-Build-System)
- [5.1. Cargo Build Script (build.rs)](deepwiki/5.1-Cargo-Build-Script-buildrs)
- [5.2. CMake Integration](deepwiki/5.2-CMake-Integration)
- [5.3. Docker and Container Build](deepwiki/5.3-Docker-and-Container-Build)
- [6. Testing and CI](deepwiki/6-Testing-and-CI)
- [6.1. Test Suite](deepwiki/6.1-Test-Suite)
- [6.2. CI Pipeline (.github/workflows/ci.yml)](deepwiki/6.2-CI-Pipeline-githubworkflowsciyml)
- [7. Benchmarking](deepwiki/7-Benchmarking)
- [7.1. Benchmark Harness and Reporting](deepwiki/7.1-Benchmark-Harness-and-Reporting)
- [7.2. Profiling and Developer Tooling](deepwiki/7.2-Profiling-and-Developer-Tooling)
- [8. Glossary](deepwiki/8-Glossary)
