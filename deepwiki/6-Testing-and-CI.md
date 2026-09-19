<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# Testing and CI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](.github/workflows/ci.yml)
- [tests/api_contract.rs](tests/api_contract.rs)

</details>



This section provides a high-level overview of the testing strategy and Continuous Integration (CI) infrastructure for the `myelin-accelerator`. The project employs a multi-tiered validation approach that spans from host-side bitpacking logic to Blackwell-class GPU kernel correctness.

## Testing Strategy

The testing architecture is designed to handle the dual-path nature of the codebase (CPU-only vs. CUDA-enabled). It ensures that data integrity is maintained during bitpacking, and that GPU kernels produce results within strict numerical tolerances compared to host-side reference implementations.

### Component Validation Map
The following diagram illustrates how natural language test requirements map to specific code entities and files.

**Testing Entity Mapping**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["API Contract"]
        B["Kernel Correctness"]
        C["Property Testing"]
    end

    subgraph "Code Entity Space"
        A1["tests/api_contract.rs"]
        B1["tests/ternary_gpu.rs"]
        C1["src/gpu_stub.rs"]
        
        D1["ternary_gemv_ref"]
        D2["ternary_gemm_ref"]
        D3["pack_binary / pack_ternary"]
    end

    A --> A1
    B --> B1
    C --> C1
    
    A1 -.-> D3
    B1 -.-> D1
    B1 -.-> D2
```
Sources: [tests/api_contract.rs:4-8]()

### Test Categories
*   **Bitpacking Round-trips**: Validates that `pack_binary` and `pack_ternary` operations are perfectly reversible [tests/api_contract.rs:12-36]().
*   **API Enforcement**: Ensures that the `GpuAccelerator` and `GpuBuffer` behave predictably when no GPU is present (returning `GpuError::NoGpu`) [tests/api_contract.rs:113-200]().
*   **GPU Goldens**: Compares GPU kernel outputs against host-side reference functions like `ternary_gemv_ref` using strict numerical tolerances.
*   **Property-Based Testing**: Uses `proptest` within the stub implementation to validate memory lifecycle and data consistency.

For a deep dive into the integration tests and golden validation, see **[Test Suite](#6.1)**.

Sources: [tests/api_contract.rs:12-200]()

## CI Pipeline

The CI pipeline, defined in `.github/workflows/ci.yml`, automates the verification of both the Rust host code and the CUDA device kernels. It utilizes a dual-target strategy to ensure code quality even in environments without physical GPU hardware.

### Pipeline Flow
The following diagram shows the progression from source code to artifact validation within the GitHub Actions environment.

**CI Pipeline Architecture**
```mermaid
graph LR
    subgraph "Standard GHA (Ubuntu)"
        Lint["cargo clippy"]
        CPU["cargo test (Stub)"]
        PTX["nvcc --ptx (sm_120)"]
    end

    subgraph "Self-Hosted (Blackwell)"
        GPU["cargo test --features cuda"]
    end

    Lint --> CPU
    CPU --> PTX
    PTX --> GPU
```
Sources: [.github/workflows/ci.yml:27-190]()

### Key Quality Gates
*   **PTX Validation**: The pipeline compiles kernels for `sm_120` and performs a size heuristic check (>1000 bytes) to ensure real kernels were generated instead of stubs [.github/workflows/ci.yml:137-142]().
*   **Architecture Integrity**: A `grep` check confirms that the generated PTX explicitly targets `.target sm_120` [.github/workflows/ci.yml:143-148]().
*   **Symbol Verification**: The CI ensures that critical entry points like `.entry ternary_gemv` are present in the final PTX artifact [.github/workflows/ci.yml:149-157]().
*   **Offline Assembly**: Uses `ptxas` to verify that the PTX is valid and can be assembled for the target Blackwell architecture [.github/workflows/ci.yml:159-168]().
*   **Hardware Validation**: Real-world performance and correctness are verified on self-hosted runners equipped with Blackwell GPUs [.github/workflows/ci.yml:180-191]().

For details on the GitHub Actions configuration and the PTX validation pipeline, see **[CI Pipeline (.github/workflows/ci.yml)](#6.2)**.

Sources: [.github/workflows/ci.yml:27-191]()

## Child Pages
*   **[Test Suite](#6.1)**: Detailed documentation of `api_contract.rs` and `ternary_gpu.rs`.
*   **[CI Pipeline (.github/workflows/ci.yml)](#6.2)**: Breakdown of the automated build and validation steps.
