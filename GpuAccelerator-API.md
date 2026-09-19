# GpuAccelerator API

![Wiki hero](assets/hero-16x9.jpg)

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
| **`ternary_gemv` / `_async`** | Group-scaled packed ternary GEMV: `y = scale(W) @ x` (packed `GpuBuffer<u32>` W, f32 scales, f32 x → y) |
| **`ternary_gemm` / `_async`** | Group-scaled packed ternary GEMM: `C = scale(W) @ B` (B: K×N row-major f32, C: M×N) |

Async variants enqueue; sync methods call `synchronize` after launch. Input lengths are validated (`expect_len` against M/K/N shapes); `m`/`k`/`n` must be ≥ 0 and `group_size` > 0. An empty product (`m == 0`) returns without touching `y`; `k == 0` zeroes the output prefix on device.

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

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*
