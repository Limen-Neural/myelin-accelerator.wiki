# Hardware Targets

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Primary target: `sm_120` (Blackwell / RTX 5080-class)

- Kernels are built and tuned for **sm_120**.
- PTX is produced for that architecture family; build tooling floors Blackwell PTX version appropriately (see `build.rs` / quality docs).
- Self-hosted CI job name: **CUDA build [self-hosted] (sm_120)**.

## VRAM discipline (~16 GB class)

- Kernel **scratch** footprints stay static and bounded.
- Large memory costs belong in **user-managed** tensors / buffers, not hidden temporary blow-ups inside wrappers.
- Host bitpacking reduces host↔device traffic and future device packing density.

## Occupancy / reduction design notes

- SAT best-score path: warp shuffles + shared memory; **no** `atomicMin` on the hot reduction.
- Cosine top-k: warp-participating selection instead of a single-thread tail.

## Without GPU

Default feature set uses **stubs** so CI and sandboxes build without `nvcc`. Real launches require `features = ["cuda"]` and a working driver/toolkit.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

