<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [cu/common.cuh](cu/common.cuh)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/TERNARY.md](docs/TERNARY.md)

</details>



## Purpose and Scope

This glossary defines codebase-specific terms, abbreviations, architectural components, and domain concepts used throughout the `myelin-accelerator` repository. It bridges high-level neuromorphic, SAT solving, and tensor quantization concepts with their concrete implementations in CUDA and Rust.

---

## Core Domain Concepts

### sm_120
The target NVIDIA GPU architecture specification corresponding to Blackwell-class hardware (such as the RTX 5080) [README.md:11](). Kernels and PTX generation are tuned specifically for `sm_120` execution characteristics [docs/ARCHITECTURE.md:25]().

### Trit
A signed ternary value belonging to the set $\{-1, 0, +1\}$ [docs/TERNARY.md:14](). Trits form the foundational weight representation for quantized models in the accelerator [README.md:16]().

### GOZ1
A byte-level interop layout format that packs 4 trits per byte using LSB-first ordering, aligning directly with the prefix of myelin's `u32` ternary bitpacking representation [docs/TERNARY.md:70-85]().

### Binary Bitpacking
A memory-layout strategy where 32 boolean values are packed into a single 32-bit unsigned integer (`u32`). Bit `i` of word `w` encodes element `w * 32 + i` [cu/common.cuh:66-68]().

### Ternary Bitpacking
An encoding scheme where 16 signed trits are packed into a single `u32` word using 2 bits per trit [cu/common.cuh:70-72](). Row-major matrix layouts ensure rows do not share words when column counts are not multiples of 16 [docs/TERNARY.md:32-39]().

### Group Scaling
A quantization scaling strategy where a block of weights along the inner dimension $K$ (with a default group size of 128) shares a single `f32` scale factor [docs/TERNARY.md:45-53](). This maintains high numerical precision without sacrificing 2-bit weight compaction.

### Stub Path
The CPU-safe fallback implementation (`src/gpu_stub.rs`) used when the `cuda` feature flag is disabled, allowing builds, unit tests, and validation in environments without an NVIDIA toolkit [README.md:26](), [docs/ARCHITECTURE.md:29]().

**Sources**: [README.md:11](), [cu/common.cuh:66-88](), [docs/TERNARY.md:14-85](), [docs/ARCHITECTURE.md:25-29]()

---

## Code Entity Mapping

The following diagram maps high-level architectural concepts to their concrete code entities in the repository.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["GpuAccelerator"]
        B["TernaryGEMV"]
        C["GroupScaling"]
        D["StubPath"]
    end

    subgraph "Code Entity Space"
        A1["src/lib.rs: GpuAccelerator"]
        B1["cu/ternary_gemm.cu: ternary_gemv"]
        C1["src/bitpacking.rs: group_scales_from_abs_max"]
        D1["src/gpu_stub.rs: NoGpu"]
    end

    A --> A1
    B --> B1
    C --> C1
    D --> D1
```
**Sources**: [README.md:23-28](), [docs/TERNARY.md:8-10]()

---

## CUDA Kernels and Algorithms

### WalkSAT
A parallel stochastic local-search algorithm implemented in `cu/satsolver.cu` for solving Boolean satisfiability (SAT) problems using multiple hardware walkers and warp-shuffle reductions [README.md:13](), [docs/ARCHITECTURE.md:82]().

### LIF (Leaky Integrate-and-Fire)
A spiking neural network (SNN) neuron model implemented in `cu/spiking_network.cu` that computes membrane potential updates, threshold checks, and reset dynamics [docs/ARCHITECTURE.md:80]().

### STDP (Spike-Timing-Dependent Plasticity)
A neuro-synaptic learning rule supported in the spiking network kernel module for plasticity updates based on relative spike timing [docs/ARCHITECTURE.md:80]().

### NVTX (NVIDIA Tools Extension)
Instrumentation annotations embedded around kernel launches and module loads to facilitate timeline profiling with NVIDIA Nsight Systems [docs/ARCHITECTURE.md:28](), [docs/TERNARY.md:148]().

---

## Data Flow: Ternary Execution

The data flow diagram below illustrates how host-side ternary packing and group scaling feed into device-side execution kernels.

```mermaid
graph LR
    subgraph "Host Space"
        H1["RawWeights"] --> H2["pack_ternary_matrix"]
        H3["FloatWeights"] --> H4["group_scales_from_abs_max"]
    end

    subgraph "Device Space"
        H2 --> D1["GpuBuffer packed_w"]
        H4 --> D2["GpuBuffer scales"]
        D1 --> D3["ternary_gemv kernel"]
        D2 --> D3
        D3 --> D4["DeviceOutputBuffer y"]
    end

    H1 -.-> H3
```
**Sources**: [docs/TERNARY.md:8-10](), [docs/ARCHITECTURE.md:30]()

---

## Technical Abbreviations

| Abbreviation | Full Term | Context | Code Pointer |
| :--- | :--- | :--- | :--- |
| **PTX** | Parallel Thread Execution | Low-level virtual machine and ISA for NVIDIA GPUs | [README.md:29]() |
| **JIT** | Just-In-Time | Runtime compilation of PTX modules via `cust` | [docs/ARCHITECTURE.md:89-91]() |
| **GEMV** | General Matrix-Vector | Matrix-vector multiplication kernel routine | [docs/TERNARY.md:124]() |
| **GEMM** | General Matrix-Matrix | Matrix-matrix multiplication kernel routine | [docs/TERNARY.md:125]() |
| **LIF** | Leaky Integrate-and-Fire | Spiking neural network neuron model | [docs/ARCHITECTURE.md:80]() |
| **STDP** | Spike-Timing-Dependent Plasticity | Synaptic adaptation learning rule | [docs/ARCHITECTURE.md:80]() |
| **NVTX** | NVIDIA Tools Extension | Profiling and marker library | [docs/ARCHITECTURE.md:28]() |
| **LCG** | Linear Congruential Generator | Lightweight pseudo-random number generator on device | [cu/common.cuh:53-62]() |
| **SNN** | Spiking Neural Network | Neuromorphic computing workload domain | [docs/ARCHITECTURE.md:15-16]() |

**Sources**: [README.md:29](), [docs/ARCHITECTURE.md:16-89](), [docs/TERNARY.md:124-125](), [cu/common.cuh:53-62]()
