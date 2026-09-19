<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.toml](Cargo.toml)
- [README.md](README.md)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

</details>



`myelin-accelerator` is a low-level GPU compute abstraction layer designed for Blackwell-class hardware (`sm_120`). It provides high-performance CUDA kernels and safe Rust bindings for neuromorphic inference (spiking networks), parallel SAT solving, and Mixture-of-Experts (MoE) routing workloads [README.md:1-5]().

The project follows a "Blackwell-first" philosophy, optimizing for RTX 5080-class hardware while maintaining a strict 16 GB VRAM discipline [README.md:9-12](). It serves as a shared compute foundation for higher-level research and orchestration frameworks [docs/ARCHITECTURE.md:13-17]().

### System Purpose and Scope
The accelerator focuses on providing reusable primitives rather than high-level model orchestration. Its core mission is to keep the GPU busy by avoiding host-side serialization and global atomic bottlenecks [README.md:51-57]().

| Domain | Key Capabilities |
|:---|:---|
| **Neuromorphic** | Poisson encoding, LIF membrane dynamics, and STDP updates [docs/ARCHITECTURE.md:152-154](). |
| **SAT Solving** | Multi-walker parallel WalkSAT with warp-level reductions [README.md:47](). |
| **Routing / MoE** | Register-resident top-K selection and batched cosine similarity [README.md:48](). |
| **Quantization** | Group-scaled ternary GEMV/GEMM with zero-skipping optimizations [README.md:17](). |

Sources: [README.md:1-17](), [docs/ARCHITECTURE.md:13-34]()

---

### Three-Layer Architecture
The codebase is structured into three distinct layers to bridge the gap between raw CUDA C++ and ergonomic Rust APIs.

#### 1. Device Kernels (`cu/`)
The foundational layer consists of C++ CUDA kernels located in the `cu/` directory. These are compiled to PTX during the build process. Key modules include `spiking_network.cu`, `satsolver.cu`, `vector_similarity.cu`, and `ternary_gemm.cu` [docs/ARCHITECTURE.md:78-83]().

#### 2. Rust Abstraction Layer (`src/gpu/`)
This layer wraps the `cust` library to provide safe management of GPU resources. It handles PTX loading via `KernelModule`, device memory via `GpuBuffer<T>`, and context initialization via `GpuContext` [docs/ARCHITECTURE.md:88-94]().

#### 3. Public API (`src/lib.rs`)
The top-level API provides ergonomic access to the accelerator's features. The `GpuAccelerator` struct acts as the primary entry point for launching kernels and synchronizing work [docs/ARCHITECTURE.md:115-126]().

System Concept to Code Entity Map
```mermaid
graph TD
    subgraph "Public API (src/lib.rs)"
        GA["GpuAccelerator"]
        GB["GpuBuffer<T>"]
        BP["bitpacking::*"]
    end

    subgraph "Host Abstraction (src/gpu/)"
        KM["KernelModule [kernel.rs]"]
        GC["GpuContext [context.rs]"]
        GM["memory.rs"]
    end

    subgraph "Device Kernels (cu/)"
        SNK["spiking_network.cu"]
        SSK["satsolver.cu"]
        TGK["ternary_gemm.cu"]
    end

    GA --> KM
    GA --> GC
    GB --> GM
    KM -- "loads" --> SNK
    KM -- "loads" --> SSK
    KM -- "loads" --> TGK
```
Sources: [src/lib.rs:5-18](), [docs/ARCHITECTURE.md:75-101]()

---

### Feature Flag Duality: `cuda` vs. `stub`
To support environments without a CUDA Toolkit (such as standard CI runners or CPU-only development), the project utilizes a conditional compilation pattern [src/lib.rs:7-18]().

*   **`cuda` feature enabled**: Links against `cust` and `nvtx`, loading real PTX modules and executing on the GPU [Cargo.toml:17]().
*   **Default (No-CUDA)**: Uses `src/gpu_stub.rs`, which provides a no-op implementation of the API. This allows consumers to compile and test host-side logic (like bitpacking) without a GPU [docs/ARCHITECTURE.md:29]().

Architecture Feature Gating
```mermaid
graph LR
    subgraph "Feature: cuda"
        REAL["src/gpu/mod.rs"]
        CUST["cust crate"]
        NVTX["nvtx crate"]
    end

    subgraph "Feature: default"
        STUB["src/gpu_stub.rs"]
        VEC["Host Vec<T> simulation"]
    end

    LIB["src/lib.rs"] -- "cfg(feature = 'cuda')" --> REAL
    LIB -- "cfg(not(feature = 'cuda'))" --> STUB
```
Sources: [Cargo.toml:14-18](), [src/lib.rs:7-18](), [docs/ARCHITECTURE.md:103-110]()

---

### Next Steps

For further details on specific components of `myelin-accelerator`, refer to the child pages:

*   **[Getting Started](#1.1)** — Practical onboarding, prerequisites (CUDA ≥12.8, driver ≥570, sm_120), feature flags, and running the first benchmark or CPU stub path.
*   **[Repository Layout](#1.2)** — Detailed directory structure map (`src/`, `cu/`, `docs/`, `tests/`, `examples/`, `scripts/`) and the rationale for splitting Rust and CUDA C++.
