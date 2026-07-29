# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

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

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

