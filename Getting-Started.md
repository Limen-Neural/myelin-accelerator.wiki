# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Dependency

```toml
[dependencies]
myelin-accelerator = { git = "https://github.com/Limen-Neural/myelin-accelerator" }
# GPU path:
# myelin-accelerator = { git = "https://github.com/Limen-Neural/myelin-accelerator", features = ["cuda"] }
```

From a clone:

```bash
cd myelin-accelerator
cargo test --locked
cargo build --locked --no-default-features
```

## Minimal host packing (always available)

```rust
use myelin_accelerator::bitpacking;

let packed = bitpacking::pack_ternary(&[-1i8, 0, 1, 1, 0, -1]);
let unpacked = bitpacking::unpack_ternary(&packed, Some(6));
assert_eq!(unpacked, vec![-1, 0, 1, 1, 0, -1]);

let bits = bitpacking::pack_binary(&[true, false, true]);
let _ = bits;
```

## GPU path

Requires CUDA toolkit / driver appropriate for the build machine and an `sm_120`-capable GPU for full hardware runs (RTX 5080-class). Feature `cuda` pulls in `cust` and `nvtx`.

```rust
use myelin_accelerator::GpuAccelerator;

let gpu = GpuAccelerator::new();
if !gpu.is_ready() {
    // no device, PTX load failure, or stream failure → CPU-safe fallback instance
    return;
}
// high-level wrappers: poisson_encode, satsolver_extract, satsolver_aux_reduce_best, …
// advanced: gpu.kernels()?.get_function("lif_step") + cust launch
```

## Benchmark example

```bash
cargo run --example benchmark --features "bench,cuda" --release
```

## Quality gate (local)

See [Testing](Testing) and [CI and Quality](CI-and-Quality). Agent recipes also live in `AGENTS.md` / `CLAUDE.md` in the repo.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

