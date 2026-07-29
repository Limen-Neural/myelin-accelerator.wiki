# GpuAccelerator API

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Primary entry type. Re-exported at crate root (real path under `cuda`, stubs otherwise).

## Construction

```rust
let gpu = myelin_accelerator::GpuAccelerator::new();
if !gpu.is_ready() {
    // NoGpu / PTX load / stream failure → safe empty instance
}
```

`new` never panics for missing GPU: it logs and returns a non-ready accelerator.

## Lifecycle

| Method | Role |
|--------|------|
| `new()` | Init context, load PTX modules, create default stream |
| `is_ready()` | Context + modules + stream all present |
| `kernels()` | `&KernelModule` or `GpuError::NoGpu` |
| `synchronize()` | Sync default stream |

## High-level launches (today)

| Method | Notes |
|--------|-------|
| `poisson_encode` / `_async` | Spiking encode path |
| `satsolver_extract` / `_async` | Copy best walker assignment |
| `satsolver_aux_reduce_best` / `_async` | Multi-pass best reduce with aux buffers |

Async variants enqueue; sync methods call `synchronize` after launch. Input lengths are validated (see accelerator source for exact shape checks).

## Advanced launches

```rust
let f = gpu.kernels()?.get_function("cosine_similarity_top_k")?;
// launch with cust::launch! and GpuBuffer device pointers
```

## Related types

| Type | Role |
|------|------|
| `GpuContext` | Primary context init / availability |
| `GpuBuffer<T>` | Device allocation / upload / download |
| `KernelModule` | PTX modules + function name map |
| `GpuError` | Crate-root error enum |

`GpuResult<T>` is **not** re-exported at crate root; use `Result<T, GpuError>` or `myelin_accelerator::gpu::GpuResult`.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

