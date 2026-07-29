# PTX Pipeline

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Cargo `build.rs`

When building with GPU tooling available, `build.rs` runs `nvcc -ptx` on `cu/*.cu` and writes `*_sm_120.ptx` into `OUT_DIR`. Those artifacts are then `include_str!`'d by `kernel.rs`.

## CMake / CLion quality gate

`CMakeLists.txt` provides a **CXX-oriented** project plus a custom `nvcc -ptx` target for CTest — it is **not** CMake’s native CUDA language project. See `CLAUDE.md` / `REVIEW.md` for hard “do not” rules (generator choices, PTX rewrite, nvtx placement).

## Artifacts

| Artifact | Location |
|----------|----------|
| Generated PTX | `OUT_DIR/*_sm_120.ptx` (build) |
| Embedded in binary | via `include_str!` |
| Local CMake trees | gitignored |

## Related

- [Kernel Loading](Kernel-Loading)
- [Hardware Targets](Hardware-Targets)
- [CI and Quality](CI-and-Quality)

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

