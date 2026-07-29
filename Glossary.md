# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Meaning here |
|------|----------------|
| **sm_120** | CUDA arch target for RTX 5080 / Blackwell-class |
| **PTX** | Intermediate assembly; embedded and driver-JITed |
| **GpuAccelerator** | High-level launch + lifecycle entry |
| **KernelModule** | Loaded PTX modules + symbol map |
| **GpuBuffer** | Device memory helper |
| **Stub path** | CPU-safe API when `cuda` feature is off |
| **Binary packing** | 1 bit/value, 32 per `u32` |
| **Ternary packing** | 2 bits/value, 16 per `u32`, codes for {-1,0,+1} |
| **Top-k cosine** | Warp-parallel routing selection kernel |
| **SAT aux reduce** | Multi-pass best walker/score reduction |
| **NVTX** | NVIDIA Tools Extension ranges (optional, with `cuda`) |
| **Cubic wiki** | AI-generated docs at cubic.dev (outline source for this GitHub wiki) |

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

