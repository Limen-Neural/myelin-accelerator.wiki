# GPU Memory

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## `GpuBuffer<T>`

Safe helper over device allocations (`src/gpu/memory.rs`, `cuda` feature).

| Method | Role |
|--------|------|
| `alloc(len)` | Device allocation |
| `from_slice(&[T])` | Host → device |
| `to_vec()` | Device → host |
| `upload(&[T])` | Overwrite device contents |
| `len` / `is_empty` | Length |
| `as_device_ptr()` | Pass into `cust` launches |

`T: DeviceCopy` (cust constraint).

## VRAM policy

- Keep kernel scratch **bounded** and static where possible.  
- Large tensors are **caller-owned** — allocate with `GpuBuffer` and pass into launches.  
- Aux buffers for multi-pass SAT reduce are cached inside `GpuAccelerator` (RefCell) so repeated reduces do not thrash alloc.

## Stub path

Without `cuda`, stub types expose the same names but operations fail or no-op safely so code compiles in CI.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

