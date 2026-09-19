<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# Build System

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CMakeLists.txt](CMakeLists.txt)
- [build.rs](build.rs)

</details>



The `myelin-accelerator` build system is a multi-tool pipeline designed to bridge the Rust host environment with high-performance CUDA device kernels. It manages the compilation of C++17 CUDA source files into Parallel Thread Execution (PTX) ISA, handles Blackwell-specific ISA requirements, and provides containerized reproducibility.

### Build Pipeline Overview

The pipeline operates across three primary tools: **Cargo** (via `build.rs`) for the Rust crate lifecycle, **CMake** for IDE indexing and standalone kernel compilation, and **Docker** for environment standardization.

Build Pipeline Flow
```mermaid
graph TD
    subgraph "Source Space"
        CU["cu/spiking_network.cu"]
        RS["build.rs"]
    end

    subgraph "Build Entity Space"
        NVCC["find_nvcc()"]
        BRS["main()"]
        CMA["CMakeLists.txt"]
    end

    subgraph "Artifact Space"
        PTX["spiking_network_sm_120.ptx"]
        BIN["src/lib.rs"]
    end

    CU --> NVCC
    RS --> BRS
    BRS -- "executes" --> NVCC
    NVCC -- "generates" --> PTX
    PTX -- "include_str!" --> BIN
    CMA -- "optional target" --> NVCC
```
**Sources:** [build.rs:18-23](), [CMakeLists.txt:34-50]()

---

### Cargo Build Script (`build.rs`)

The `build.rs` script is the primary orchestrator for GPU builds. It detects the presence of the `cuda` feature flag and locates the CUDA toolkit to compile device kernels into PTX files that are embedded into the Rust binary.

Key responsibilities include:
*   **NVCC Discovery:** Implements a search hierarchy using `CUDA_NVCC`, `CUDA_HOME`, and `CUDA_PATH` environment variables [build.rs:101-124]().
*   **ISA Versioning:** Specifically targets `sm_120` (Blackwell) which requires PTX ISA ≥ 9.0 [build.rs:14-16](). It includes logic to patch PTX headers if the compiler emits an incompatible version [build.rs:72-97]().
*   **Conditional Stubs:** If the `cuda` feature is disabled, it emits minimal stub PTX files to satisfy `include_str!` requirements without requiring a GPU compiler [build.rs:42-47]().

For a deep dive into environment variables and PTX patching, see [Cargo Build Script (build.rs)](#5.1).

**Sources:** [build.rs:49-61](), [build.rs:72-86](), [build.rs:161-183]()

---

### CMake Integration

The project includes a `CMakeLists.txt` primarily for developer experience and IDE support (e.g., CLion indexing). It intentionally avoids `enable_language(CUDA)` to bypass compatibility issues between `nvcc` and modern `libstdc++` headers [CMakeLists.txt:7-10]().

*   **Kernel Indexing:** Provides the `cuda_kernels` target, allowing IDEs to resolve symbols in `cu/*.cu` and `cu/common.cuh` [CMakeLists.txt:63-72]().
*   **Cargo Wrappers:** Includes `add_test` entries that wrap `cargo test` and `cargo clippy`, allowing developers to run the full Rust suite via CTest [CMakeLists.txt:81-129]().

For details on how CMake manages custom commands for PTX generation, see [CMake Integration](#5.2).

**Sources:** [CMakeLists.txt:12-24](), [CMakeLists.txt:39-50](), [CMakeLists.txt:140-143]()

---

### Docker and Container Build

The `Dockerfile` provides a reproducible environment based on the official NVIDIA CUDA development base image. It ensures that all builds use consistent versions of the Rust toolchain and CUDA toolkit.

*   **Environment Defaults:** Sets `MYELIN_CUDA_ARCH=sm_120` and `RUSTFLAGS="-D warnings"` to enforce strict build quality.
*   **Build Context:** The `.dockerignore` file uses a default-deny strategy to prevent host artifacts (like local `.ptx` files) from polluting the container build.

For information on CI workflows and GitHub Action caching, see [Docker and Container Build](#5.3).

**Sources:** [build.rs:25-47](), [CMakeLists.txt:1-143]()

---

### System Entity Mapping

This diagram maps build system configuration variables to the specific code entities and files they control.

Build Configuration Mapping
```mermaid
graph LR
    subgraph "Configuration Space"
        CFG_ARCH["MYELIN_CUDA_ARCH"]
        CFG_FEAT["CARGO_FEATURE_CUDA"]
        CFG_VER["MYELIN_PTX_VERSION"]
    end

    subgraph "Code Entity Space"
        BRS_M["main()"]
        PTX_PATCH["patch_ptx_version_any"]
        STUB_EMIT["emit_stub_ptx"]
        KRN_LIST["KERNELS constant"]
    end

    CFG_ARCH --> BRS_M
    CFG_FEAT --> STUB_EMIT
    CFG_VER --> PTX_PATCH
    BRS_M --> KRN_LIST
    PTX_PATCH --> BRS_M
```
**Sources:** [build.rs:18-23](), [build.rs:25-47](), [build.rs:74-86]()
