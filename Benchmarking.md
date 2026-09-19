# Benchmarking

![Wiki hero](assets/hero-16x9.jpg)

## Packed ternary GEMV/GEMM (headline)

The headline benchmarked capability is the **packed ternary matmul** shipped in #26 (`cu/ternary_gemm.cu`, `GpuAccelerator::{ternary_gemv, ternary_gemm}`): group-scaled `y = scale(W) @ x` and `C = scale(W) @ B` for SAAQ / quantized-inference consumers (e.g. grok-ozempic).

- Host packing + scales + reference goldens: `pack_ternary`, `pack_ternary_matrix`, `uniform_group_scales`, `ternary_gemv_ref` / `ternary_gemm_ref` in `src/bitpacking.rs`.
- GPU goldens: `tests/ternary_gpu.rs` (`#[ignore]`, requires CUDA + sm_120 driver) compare device results against the host refs with `max_abs_diff` tolerances.
- CI runs a **short GPU benchmark** (`bench,cuda`) on the self-hosted job and a **CUDA 13.3.1 PTX compile** on the cloud job (offline `ptxas` assemble for sm_120). See [CI and Quality](CI-and-Quality).

## Example harness

`examples/benchmark.rs` — latency / GPU info style harness (includes ternary pack/unpack rows: `bitpack_ternary_pack_256`, …).

```bash
cargo run --example benchmark --features "bench,cuda" --release
```

`bench` feature enables serde JSON/CSV dependencies used by the example. Pair with `cuda` for device runs.

## Design goals measured

- Keep the GPU busy (avoid single-thread reduction tails).
- Static, bounded scratch vs user tensors.
- Compare stub vs real readiness paths where useful.

Result files such as `benchmark_results.{csv,json}` may appear locally and are not the durable docs surface.

---

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*
