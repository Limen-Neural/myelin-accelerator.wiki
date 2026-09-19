# myelin-accelerator

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/myelin-accelerator?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

> Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `26651ca0`, branch `main`),
> mirrored by **Devin (Cognition)** 2026-09-18 against `main` @ `26651ca`.
>
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/myelin-accelerator?branch=main)

## Pages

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
- [6. Testing and CI](6-Testing-and-CI)
- [6.1. Test Suite](6.1-Test-Suite)
- [6.2. CI Pipeline (.github/workflows/ci.yml)](6.2-CI-Pipeline-githubworkflowsciyml)
- [7. Benchmarking](7-Benchmarking)
- [7.1. Benchmark Harness and Reporting](7.1-Benchmark-Harness-and-Reporting)
- [7.2. Profiling and Developer Tooling](7.2-Profiling-and-Developer-Tooling)
- [8. Glossary](8-Glossary)
