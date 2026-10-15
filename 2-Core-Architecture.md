<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# Core Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [src/lib.rs](src/lib.rs)

</details>



The `myelin-accelerator` codebase is structured into a three-layer hierarchy designed to provide safe, high-performance GPU compute for neuromorphic inference, SAT solving, and Mixture-of-Experts (MoE) routing. The architecture emphasizes a clear separation between raw device kernels, a Rust abstraction layer, and a stable public API that supports both real CUDA execution and a CPU-only fallback.

## System Layers Overview

The following diagram illustrates the relationship between the physical CUDA kernels, the internal Rust abstraction modules, and the final public interface.

### Architecture Topology
```mermaid
graph TD
    subgraph "Public API (src/lib.rs)"
        API["GpuAccelerator / GpuBuffer / KernelModule"]
    end

    subgraph "Rust Abstraction Layer (src/gpu/)"
        direction TB
        ACCEL["accelerator.rs (Launch Logic)"]
        KERN["kernel.rs (PTX Loading)"]
        MEM["memory.rs (RAII Buffers)"]
        CTX["context.rs (Device Init)"]
        ERR["error.rs (GpuError)"]
    end

    subgraph "Device Kernels (cu/)"
        direction LR
        SNN["spiking_network.cu"]
        SAT["satsolver.cu"]
        VEC["vector_similarity.cu"]
        GEMM["ternary_gemm.cu"]
        COMMON["common.cuh"]
    end

    API --> ACCEL
    ACCEL --> KERN
    ACCEL --> MEM
    KERN -.-> SNN
    KERN -.-> SAT
    KERN -.-> VEC
    KERN -.-> GEMM
    SNN & SAT & VEC & GEMM --> COMMON
```
Sources: [docs/ARCHITECTURE.md:74-101](), [src/lib.rs:5-18]()

---

## 1. Public API and Feature Flags

The top layer of the architecture is defined in `src/lib.rs`. It provides a stable surface for consumers like `corinth-canal` or `Spikenaut`. This layer uses a conditional compilation model to switch between the real GPU implementation and a functional CPU stub.

- **Stable Surface**: Re-exports core types like `GpuAccelerator`, `GpuContext`, and `GpuBuffer` at the crate root [src/lib.rs:14-18]().
- **Conditional Provider Pattern**: The `cuda` feature flag determines whether the `gpu` module points to the real CUDA implementation in `src/gpu/` or the simulation in `src/gpu_stub.rs` [src/lib.rs:7-12]().
- **Bitpacking**: A dedicated `bitpacking` module provides host-side utilities for preparing data in binary and ternary formats compatible with device kernels [src/lib.rs:5-5]().

For details, see [Public API and Feature Flags](#2.1).

Sources: [docs/ARCHITECTURE.md:113-134](), [src/lib.rs:1-18]()

---

## 2. GPU Abstraction Layer (`src/gpu/`)

This layer provides a safe Rust wrapper around the `cust` (CUDA Storage) crate and the raw PTX modules. It is organized into five functional modules that manage the lifecycle of GPU resources.

| Module | Primary Responsibility |
| :--- | :--- |
| `accelerator.rs` | High-level launch wrappers (e.g., `poisson_encode`, `ternary_gemm`) and grid calculation [src/gpu/mod.rs:8-8](). |
| `kernel.rs` | PTX embedding via `include_str!` and JIT compilation of modules [src/gpu/mod.rs:11-11](). |
| `memory.rs` | RAII-based `GpuBuffer<T>` for device memory allocation and H2D/D2H transfers [src/gpu/mod.rs:12-12](). |
| `context.rs` | Initialization of the CUDA driver and selection of the primary device context [src/gpu/mod.rs:9-9](). |
| `error.rs` | Centralized `GpuError` enum and `GpuResult` type alias [src/gpu/mod.rs:10-10](). |

For details, see [GPU Abstraction Layer (src/gpu/)](#2.2).

Sources: [docs/ARCHITECTURE.md:88-94](), [src/gpu/mod.rs:1-18]()

---

## 3. Device Kernels (`cu/`)

The foundation of the project consists of first-party CUDA C++ kernels. These are compiled to PTX during the build process and embedded into the Rust binary.

- **Domain-Specific Kernels**: Four specialized modules handle spiking neural networks, parallel SAT walking, vector similarity for MoE, and quantized ternary GEMM [docs/ARCHITECTURE.md:78-83]().
- **Shared Utilities**: A common header (`common.cuh`) provides warp-level reduction primitives, LCG random number generation, and bit-unveiling logic for packed formats [docs/ARCHITECTURE.md:79-79]().
- **Hardware Targeting**: Kernels are specifically tuned for `sm_120` (Blackwell) architectures, utilizing 128-bit vectorized loads and optimized reduction pipelines [docs/ARCHITECTURE.md:25-25]().

For details, see [CUDA Kernels (cu/)](#3).

Sources: [docs/ARCHITECTURE.md:21-36](), [docs/ARCHITECTURE.md:78-83]()

---

## 4. CPU Stub (`src/gpu_stub.rs`)

To facilitate development on non-GPU environments and CI/CD pipelines, the project maintains a mirror of the GPU API that runs on the CPU.

- **Simulation**: `GpuBuffer<T>` is mirrored as a host-side `Vec<T>` [docs/ARCHITECTURE.md:29-29]().
- **Error Handling**: Most kernel launch methods in the stub return `GpuError::NoGpu`, allowing applications to gracefully handle the absence of hardware [src/gpu_stub.rs]().
- **Validation**: Includes property-based tests to ensure that data round-trips through the bitpacking system work identically on CPU and GPU [src/gpu_stub.rs]().

For details, see [CPU Stub (src/gpu_stub.rs)](#2.3).

Sources: [docs/ARCHITECTURE.md:29-30](), [src/gpu_stub.rs:1-50]()

---

## Mapping Architecture to Code Entities

### Code-to-Module Association
```mermaid
classDiagram
    class GpuAccelerator {
        +new()
        +poisson_encode()
        +ternary_gemm()
        +satsolver_extract()
    }
    class KernelModule {
        +load()
        +get_function(name)
    }
    class GpuBuffer {
        +alloc(size)
        +upload(slice)
        +to_vec()
    }
    class GpuContext {
        +is_available()
    }

    GpuAccelerator "1" *-- "n" KernelModule : manages
    GpuAccelerator ..> GpuBuffer : operates on
    KernelModule ..> GpuContext : requires
```
Sources: [docs/ARCHITECTURE.md:119-126](), [src/gpu/mod.rs:14-18]()

### Execution Path (Kernel Launch)
```mermaid
sequenceDiagram
    participant App as "Consumer App"
    participant Accel as "GpuAccelerator"
    participant Kern as "KernelModule"
    participant Buf as "GpuBuffer"
    participant GPU as "CUDA Device"

    App->>Accel: ternary_gemm(input_buf, weight_buf)
    Accel->>Kern: get_function("ternary_gemm")
    Kern-->>Accel: Function Pointer
    Accel->>Buf: device_ptr()
    Accel->>GPU: cuLaunchKernel(grid, block, params)
    GPU-->>Accel: Stream/Async handle
    Accel-->>App: GpuResult
```
Sources: [docs/ARCHITECTURE.md:135-149](), [src/gpu/accelerator.rs:1-100]()

## v0.2.0 additions (Wiki Keeper refresh, main @ `3bc0bea`)

`src/lib.rs` now declares five top-level modules besides the GPU layer: `bench` (benchmark manifests and regression budgets), `bitpacking`, `capability` (typed probe and execution policy), a private `error` (the shared `GpuError`), and `oracle` (scalar CPU references). The crate root re-exports the capability types alongside `GpuAccelerator`, `GpuBuffer`, `GpuContext`, `GpuError`, and `KernelModule`.

```mermaid
flowchart TD
    L["lib.rs (crate root re-exports)"] --> CAP["capability: probe, policy, FallbackReason"]
    L --> ERR["error: GpuError (shared)"]
    L --> G{"cuda feature?"}
    G -- "on" --> GPU["gpu/: context, kernel (PTX), memory, accelerator"]
    G -- "off" --> STUB["gpu_stub (CPU-safe stand-ins)"]
    L --> BP["bitpacking: host binary/ternary layouts"]
    L --> OR["oracle: CPU references for tests"]
    L --> BEN["bench: manifests, stats, budgets"]
    GPU --> CAP
    STUB --> CAP
    GPU --> PTX["cu/*.cu compiled to PTX by build.rs"]
```

See [Capability Probe and Fallback Policy](2.4-Capability-Probe-and-Fallback-Policy) and [CPU Oracles and Differential Tests](6.3-CPU-Oracles-and-Differential-Tests).
