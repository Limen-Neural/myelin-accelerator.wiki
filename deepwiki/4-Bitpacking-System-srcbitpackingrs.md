<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# Bitpacking System (src/bitpacking.rs)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/bitpacking.rs](src/bitpacking.rs)

</details>



The `bitpacking` module serves as the host-side data preparation layer for the Myelin Accelerator. Its primary purpose is to transform standard high-level data structures (like `bool` arrays or `f32` weight matrices) into dense, hardware-optimized bit-packed formats required by the CUDA kernels. This module ensures that the memory layout on the host perfectly matches the expectations of the device-side decompressors in `cu/common.cuh` [src/bitpacking.rs:4-47]().

### System Overview

The system is divided into two main categories of packing: **Binary (1-bit)** for spike masks and SAT assignments, and **Ternary (2-bit)** for quantized neural network weights. Additionally, it provides a reference implementation suite used to validate GPU kernel outputs against a "golden" CPU baseline [src/bitpacking.rs:4-47]().

#### Data Flow: Host to Device

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Boolean Array"]
        B["Ternary Weights (-1, 0, 1)"]
        C["Weight Scaling"]
    end

    subgraph "Code Entity Space (src/bitpacking.rs)"
        A --> D["pack_binary"]
        B --> E["pack_ternary"]
        C --> F["scale_count"]
        
        D --> G["Vec<u32> (Packed Binary)"]
        E --> H["Vec<u32> (Packed Ternary)"]
        F --> I["Vec<f32> (Scales)"]
    end

    subgraph "GPU Space (cu/)"
        G --> J["unpack_binary (Device)"]
        H --> K["unpack_ternary (Device)"]
        I --> L["Scale Application"]
    end
```
Sources: [src/bitpacking.rs:4-47]()

---

### Packing Layouts

The system utilizes `u32` words as the primary storage unit to ensure natural 4-byte alignment, which is critical for efficient memory access patterns on the GPU [src/bitpacking.rs:45-47]().

| Type | Elements per `u32` | Encoding Logic | Code Reference |
| :--- | :--- | :--- | :--- |
| **Binary** | 32 | 1 bit per value (`true`=1, `false`=0) | `BINARY_VALUES_PER_WORD` [src/bitpacking.rs:50-50]() |
| **Ternary** | 16 | 2 bits per trit (`0`, `+1`, `-1`) | `TERNARY_VALUES_PER_WORD` [src/bitpacking.rs:53-53]() |
| **Byte-Ternary**| 4 | GOZ1-compatible 4 trits per byte | `TERNARY_VALUES_PER_BYTE` [src/bitpacking.rs:59-59]() |

For detailed documentation on bit-level layouts, row-alignment for matrices, and GOZ1 byte interop, see **[Binary and Ternary Packing](#4.1)**.

Sources: [src/bitpacking.rs:48-60]()

---

### Quantization and Reference Models

For neural network operations (GEMV/GEMM), the system implements a **Group Scaling** strategy. Instead of a single scale for a whole matrix, scales are applied to small groups of weights (defaulting to 128 elements) to preserve dynamic range [src/bitpacking.rs:26-36]().

```mermaid
graph LR
    subgraph "src/bitpacking.rs"
        direction TB
        subgraph "Quantization Logic"
            GS["scale_count"]
            US["groups_per_row"]
        end
        subgraph "Golden References"
            GV["ternary_gemv_ref"]
            GM["ternary_gemm_ref"]
        end
    end

    subgraph "Validation Path"
        GM -- "Compares with" --> GK["ternary_gemm (CUDA)"]
        GV -- "Compares with" --> GKV["ternary_gemv (CUDA)"]
    end
```
Sources: [src/bitpacking.rs:26-44](), [src/bitpacking.rs:173-186]()

The module includes "Golden" CPU implementations of ternary matrix multiplication (`ternary_gemv_ref` / `ternary_gemm_ref`) [src/bitpacking.rs:41-43](). These functions are not intended for production performance but serve as the source of truth for the integration test suite in `tests/ternary_gpu.rs`.

For details on scale calculation, group indexing, and the CPU reference implementations, see **[Group Scaling and Reference Implementations](#4.2)**.

Sources: [src/bitpacking.rs:26-47](), [src/bitpacking.rs:173-186]()

---

### Alignment and Performance

The packing system is designed to support **CUDA vectorized 128-bit loads**. While the `u32` words are naturally 4-byte aligned, users are encouraged to ensure 16-byte alignment for the start of packed buffers to allow the GPU to use vector load instructions [src/bitpacking.rs:45-47]().

Sources: [src/bitpacking.rs:45-47]()
