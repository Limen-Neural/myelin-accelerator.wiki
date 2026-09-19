# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

```text
myelin-accelerator/
├── cu/
│   ├── common.cuh
│   ├── spiking_network.cu
│   ├── vector_similarity.cu
│   └── satsolver.cu
├── src/
│   ├── lib.rs                 # public re-exports
│   ├── bitpacking.rs          # host pack/unpack (public)
│   ├── gpu_stub.rs            # no-cuda stand-ins
│   └── gpu/                   # feature = "cuda"
│       ├── mod.rs
│       ├── accelerator.rs     # high-level launches
│       ├── kernel.rs          # PTX embed + function map
│       ├── memory.rs          # GpuBuffer
│       ├── context.rs
│       └── error.rs
├── examples/benchmark.rs      # feature bench
├── tests/api_contract.rs
├── build.rs                   # nvcc → OUT_DIR PTX
├── CMakeLists.txt             # CLion/CTest nvcc -ptx gate
├── docs/ARCHITECTURE.md
├── .github/workflows/ci.yml
├── Cargo.toml
└── LICENSE-MIT / LICENSE-APACHE
```

Obsolete / non-docs: agent worktrees, generated PTX, CMake build trees (gitignored).

---

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*

