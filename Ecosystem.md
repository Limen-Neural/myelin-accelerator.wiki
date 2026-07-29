# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`myelin-accelerator` is the **low-level GPU compute** crate for Limen-Neural neuromorphic / routing stacks.

| Package / area | Relation |
|----------------|----------|
| **myelin-accelerator** (this) | CUDA kernels + Rust FFI + host packing |
| **silicon-bridge / silicon-hdl** | FPGA export / RTL — different tier |
| **corinth-canal** | Expected consumer of routing/SAAQ primitives |
| **SNN / Spikenaut-class** | Encode / LIF / STDP consumers |
| **SpikeStream.jl / TemporalFocus** | Higher-level Julia feature / routing — may feed *into* GPU paths elsewhere |
| **hybrid-fusion / limbic-critic** | Orchestration / critic layers |
| **metabolic-ledger** | Energy accounting (host policy) |

Depend on published crate surface; do **not** vendor `cu/` into consumers.

## Related

- [Architecture](Architecture)
- Cubic: https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

