# myelin-accelerator

![Banner](images/banner.jpg)

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/myelin-accelerator?branch=main)


**Blackwell-first CUDA kernels + safe Rust FFI for neuromorphic inference, SAT search, and routing-heavy GPU work.**




| Area | Capability |
|------|------------|
| Quantized matmul | **Packed ternary GEMV/GEMM** (`cu/ternary_gemm.cu`): `y = scale(W) @ x`, `C = scale(W) @ B`, group-scaled f32 scales, optional zero-trit skipping, NVTX ranges |
| Spiking | Poisson encode, LIF, STDP, reduce passes |
| Similarity / routing | Batched cosine + warp top-k |
| SAT | Parallel walkers, aux reduce (no hot-path `atomicMin`) |
| Host packing | Binary (1-bit) / ternary (2-bit) layouts |
| Build | `build.rs` / CMake `nvcc -ptx`, embedded PTX |
| Features | default stub · `cuda` · `bench` |
| Capability probe | `probe_capabilities()`, `ExecutionPolicy::{PreferGpu, RequireGpu}`, stable `FallbackReason` codes |
| CPU oracles | `oracle` module: scalar references for differential GPU tests |
| Bench manifests | `bench` module: reproducible manifests, median/MAD stats, opt-in regression budgets |

| | |
|--|--|
| **Version** | **0.2.0** on crates.io (published from `6cfb49c`, tag `v0.2.0`) |
| **Tip (main)** | `3bc0bea` |
| **Edition** | 2024 · CUDA target `sm_120` |
| **License** | MIT OR Apache-2.0 |

> [!IMPORTANT]
> **Refreshed by Wiki Keeper (Grok Bot) to main @ `3bc0bea` (v0.2.0).** New pages: [Capability Probe and Fallback Policy](2.4-Capability-Probe-and-Fallback-Policy), [Release Process](5.4-Release-Process), [CPU Oracles and Differential Tests](6.3-CPU-Oracles-and-Differential-Tests). The Docker build was removed in v0.2.0. Code always wins over DeepWiki/Notion.

> Originally mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `26651ca0`, branch `main`) by **Devin (Cognition)** against `main` @ `26651ca`.
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/myelin-accelerator?branch=main)

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | The project follows a "Blackwell-first" philosophy, optimizing for RTX 5080-class hardware while maintaining a… |
| [2. Core Architecture](2-Core-Architecture) | The myelin-accelerator codebase is structured into a three-layer hierarchy designed to provide safe, high-perf… |
| [3. CUDA Kernels (cu/)](3-CUDA-Kernels-cu) | The myelin-accelerator repository contains a suite of high-performance CUDA kernels specialized for neuromorph… |
| [4. Bitpacking System (src/bitpacking.rs)](4-Bitpacking-System-srcbitpackingrs) | The bitpacking module serves as the host-side data preparation layer for the Myelin Accelerator. Its primary p… |
| [5. Build System](5-Build-System) | The myelin-accelerator build system is a multi-tool pipeline designed to bridge the Rust host environment with… |
| [6. Testing and CI](6-Testing-and-CI) | This section provides a high-level overview of the testing strategy and Continuous Integration (CI) infrastruc… |
| [7. Benchmarking](7-Benchmarking) | This page covers the benchmarking infrastructure provided by examples/benchmark.rs, designed to measure and va… |
| [8. Glossary](8-Glossary) | This glossary defines codebase-specific terms, abbreviations, architectural components, and domain concepts us… |

<details>
<summary><b>Full index</b> — 33 pages</summary>

- [1. Overview](1-Overview)
- [1.1. Getting Started](1.1-Getting-Started)
- [1.2. Repository Layout](1.2-Repository-Layout)
- [2. Core Architecture](2-Core-Architecture)
- [2.1. Public API and Feature Flags](2.1-Public-API-and-Feature-Flags)
- [2.2. GPU Abstraction Layer (src/gpu/)](2.2-GPU-Abstraction-Layer-srcgpu)
- [2.2.1. GpuAccelerator](2.2.1-GpuAccelerator)
- [2.2.2. GpuContext, GpuBuffer, and GpuError](2.2.2-GpuContext-GpuBuffer-and-GpuError)
- [2.2.3. KernelModule and PTX Loading](2.2.3-KernelModule-and-PTX-Loading)
- [2.3. CPU Stub (src/gpu_stub.rs)](2.3-CPU-Stub-srcgpu-stubrs)
- [2.4. Capability Probe and Fallback Policy](2.4-Capability-Probe-and-Fallback-Policy)
- [3. CUDA Kernels (cu/)](3-CUDA-Kernels-cu)
- [3.1. Shared Utilities (cu/common.cuh)](3.1-Shared-Utilities-cucommoncuh)
- [3.2. Spiking Network Kernels (cu/spiking_network.cu)](3.2-Spiking-Network-Kernels-cuspiking-networkcu)
- [3.3. SAT Solver Kernels (cu/satsolver.cu)](3.3-SAT-Solver-Kernels-cusatsolvercu)
- [3.4. Vector Similarity Kernels (cu/vector_similarity.cu)](3.4-Vector-Similarity-Kernels-cuvector-similaritycu)
- [3.5. Ternary GEMM Kernels (cu/ternary_gemm.cu)](3.5-Ternary-GEMM-Kernels-cuternary-gemmcu)
- [4. Bitpacking System (src/bitpacking.rs)](4-Bitpacking-System-srcbitpackingrs)
- [4.1. Binary and Ternary Packing](4.1-Binary-and-Ternary-Packing)
- [4.2. Group Scaling and Reference Implementations](4.2-Group-Scaling-and-Reference-Implementations)
- [5. Build System](5-Build-System)
- [5.1. Cargo Build Script (build.rs)](5.1-Cargo-Build-Script-buildrs)
- [5.2. CMake Integration](5.2-CMake-Integration)
- [5.3. Docker and Container Build](5.3-Docker-and-Container-Build)
- [5.4. Release Process](5.4-Release-Process)
- [6. Testing and CI](6-Testing-and-CI)
- [6.1. Test Suite](6.1-Test-Suite)
- [6.2. CI Pipeline (.github/workflows/ci.yml)](6.2-CI-Pipeline-githubworkflowsciyml)
- [6.3. CPU Oracles and Differential Tests](6.3-CPU-Oracles-and-Differential-Tests)
- [7. Benchmarking](7-Benchmarking)
- [7.1. Benchmark Harness and Reporting](7.1-Benchmark-Harness-and-Reporting)
- [7.2. Profiling and Developer Tooling](7.2-Profiling-and-Developer-Tooling)
- [8. Glossary](8-Glossary)

</details>

---

*Last updated: 2026-10-20*
*Updated by: Wiki Keeper (Grok Bot)*
*Package tip reference: `6cdc3e4` (main)*
