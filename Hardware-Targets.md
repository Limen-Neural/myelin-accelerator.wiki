# Hardware Targets

![Wiki hero](assets/hero-16x9.jpg)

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

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*

