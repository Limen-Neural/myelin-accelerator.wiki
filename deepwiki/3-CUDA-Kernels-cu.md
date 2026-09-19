<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# CUDA Kernels (cu/)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [cu/common.cuh](cu/common.cuh)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

</details>



The `myelin-accelerator` repository contains a suite of high-performance CUDA kernels specialized for neuromorphic inference, SAT solving, and quantized linear algebra [docs/ARCHITECTURE.md:13-17](). These kernels are written in C++17 and targeted at `sm_120` (Blackwell) architecture, while maintaining compatibility with earlier generations [cu/common.cuh:7]() [docs/ARCHITECTURE.md:25]().

The device-side logic is partitioned into four primary functional modules and a shared utility header [docs/ARCHITECTURE.md:77-83](). These kernels are compiled to PTX during the build process and embedded into the Rust binary for JIT loading at runtime [docs/ARCHITECTURE.md:26]().

### Kernel Module Organization

The following diagram illustrates the relationship between the CUDA source files and the logical kernel domains:

**Kernel Domain Mapping**
```mermaid
graph TD
    subgraph "Device Code Space (cu/)"
        COMMON["common.cuh (Shared Utilities)"]
        SN["spiking_network.cu (SNN)"]
        SAT["satsolver.cu (SAT)"]
        VS["vector_similarity.cu (MoE)"]
        TG["ternary_gemm.cu (GEMM)"]
    end

    COMMON -.-> SN
    COMMON -.-> SAT
    COMMON -.-> VS
    COMMON -.-> TG

    subgraph "Function Entities"
        SN_F["poisson_encode<br/>lif_step<br/>stdp_update"]
        SAT_F["satsolver_step<br/>satsolver_extract"]
        VS_F["cosine_similarity_batched<br/>cosine_similarity_top_k"]
        TG_F["ternary_gemv<br/>ternary_gemm"]
    end

    SN --> SN_F
    SAT --> SAT_F
    VS --> VS_F
    TG --> TG_F
```
Sources: [docs/ARCHITECTURE.md:77-83](), [cu/common.cuh:1-15]()

---

### 3.1 [Shared Utilities (cu/common.cuh)](./3.1)
The `common.cuh` header provides foundational primitives used across all kernel modules. It focuses on warp-level synchronization, fast pseudo-random number generation, and bitpacked memory access [cu/common.cuh:1-145]().

*   **Warp Reductions:** Implements `warp_reduce_sum`, `warp_reduce_max`, and integer variants using `__shfl_down_sync` [cu/common.cuh:25-50]().
*   **LCG Randomness:** Provides a lightweight Linear Congruential Generator (`lcg_next`, `lcg_float`) to avoid the overhead of `cuRAND` [cu/common.cuh:53-62]().
*   **Bitpacking Helpers:** Defines constants for memory layout (`BINARY_VALUES_PER_WORD=32`, `TERNARY_VALUES_PER_WORD=16`) and device-side unpacking functions [cu/common.cuh:77-108]().
*   **Vectorized Loads:** Includes `load_u32x4` for 128-bit memory transactions on aligned addresses [cu/common.cuh:114-126]().

For details, see [Shared Utilities (cu/common.cuh)](./3.1).

Sources: [cu/common.cuh:1-145]()

### 3.2 [Spiking Network Kernels (cu/spiking_network.cu)](./3.2)
This module implements the core dynamics of Leaky Integrate-and-Fire (LIF) neurons and Spike-Timing-Dependent Plasticity (STDP) [docs/ARCHITECTURE.md:80]() [docs/ARCHITECTURE.md:154]().

*   **Neuron Dynamics:** `lif_step` and `lif_step_weighted` manage membrane potential updates and spike generation [docs/ARCHITECTURE.md:154]().
*   **Plasticity:** `stdp_update` performs weight adjustments based on eligibility traces [docs/ARCHITECTURE.md:154]().
*   **Reductions:** A two-pass reduction pipeline calculates aggregate statistics like `routing_entropy` and `membrane_dv_dt` [docs/ARCHITECTURE.md:154]().

For details, see [Spiking Network Kernels (cu/spiking_network.cu)](./3.2).

Sources: [docs/ARCHITECTURE.md:80](), [docs/ARCHITECTURE.md:154]()

### 3.3 [SAT Solver Kernels (cu/satsolver.cu)](./3.3)
Implements a massively parallel WalkSAT algorithm designed to run thousands of independent walkers across the GPU grid [docs/ARCHITECTURE.md:82]() [docs/ARCHITECTURE.md:156]().

*   **Walker Parallelism:** Each thread or warp acts as an independent stochastic search agent [docs/ARCHITECTURE.md:156]().
*   **Heuristics:** Uses a noise vs. greedy flip strategy with a break-count heuristic [docs/ARCHITECTURE.md:156]().
*   **Global Sync:** Employs a two-pass reduction to identify the best solution across all walkers without global atomics [docs/ARCHITECTURE.md:33]() [docs/ARCHITECTURE.md:156]().

For details, see [SAT Solver Kernels (cu/satsolver.cu)](./3.3).

Sources: [docs/ARCHITECTURE.md:82](), [docs/ARCHITECTURE.md:156]()

### 3.4 [Vector Similarity Kernels (cu/vector_similarity.cu)](./3.4)
Optimized for Mixture-of-Experts (MoE) routing and high-dimensional vector search [docs/ARCHITECTURE.md:81]() [docs/ARCHITECTURE.md:155]().

*   **Cosine Similarity:** `cosine_similarity_batched` computes full Q×K matrices [docs/ARCHITECTURE.md:155]().
*   **Top-K Selection:** `cosine_similarity_top_k` uses a register-resident insertion sort to find the best matches without spilling to global memory [docs/ARCHITECTURE.md:155]().

For details, see [Vector Similarity Kernels (cu/vector_similarity.cu)](./3.4).

Sources: [docs/ARCHITECTURE.md:81](), [docs/ARCHITECTURE.md:155]()

### 3.5 [Ternary GEMM Kernels (cu/ternary_gemm.cu)](./3.5)
High-performance kernels for matrix multiplication operations using 2-bit ternary weights ({-1, 0, +1}) [docs/ARCHITECTURE.md:83]() [docs/ARCHITECTURE.md:142]().

*   **Decompression:** Uses `unpack_ternary` to expand weights on-the-fly, maximizing effective memory bandwidth [cu/common.cuh:102-108]() [docs/ARCHITECTURE.md:142]().
*   **Scaling:** Supports group-scaled quantization where each group of weights has a unique float scale factor [docs/ARCHITECTURE.md:142]().
*   **Sparsity:** Includes a `skip_zeros` path to accelerate operations when activations are sparse [docs/ARCHITECTURE.md:142]().

For details, see [Ternary GEMM Kernels (cu/ternary_gemm.cu)](./3.5).

Sources: [docs/ARCHITECTURE.md:83](), [docs/ARCHITECTURE.md:142](), [cu/common.cuh:102-108]()

---

### Kernel Integration Overview

The Rust layer interacts with these kernels by mapping string symbols to PTX entry points [docs/ARCHITECTURE.md:91]() [docs/ARCHITECTURE.md:124]().

**Host-to-Device Symbol Mapping**
```mermaid
graph LR
    subgraph "Rust Host (GpuAccelerator)"
        LAUNCH["launch_kernel()"]
    end

    subgraph "Kernel Registry (KernelModule)"
        MOD_SN["spiking_network.ptx"]
        MOD_VS["vector_similarity.ptx"]
    end

    LAUNCH -->|"get_function('poisson_encode')"| MOD_SN
    LAUNCH -->|"get_function('cosine_similarity_top_k')"| MOD_VS
```
Sources: [docs/ARCHITECTURE.md:150-156](), [src/gpu/kernel.rs:1-20]()
