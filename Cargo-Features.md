# Cargo Features

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

From `Cargo.toml` @ `7ed09a8`:

| Feature | Effect |
|---------|--------|
| *(default empty)* | Stub GPU API; no `nvcc` / no `cust` |
| `cuda` | Real `src/gpu/*`, deps `cust` + `nvtx` |
| `bench` | Serde deps for `examples/benchmark` (pair with `cuda` for GPU runs) |

```toml
[features]
default = []
cuda = ["dep:cust", "dep:nvtx"]
bench = ["dep:serde", "dep:serde_json"]
```

## Common combos

```bash
# CI / sandbox
cargo test --locked
cargo build --locked --no-default-features

# Local GPU
cargo test --features cuda -- --ignored
cargo run --example benchmark --features "bench,cuda" --release
```

Edition **2024**, license **MIT OR Apache-2.0**, crate name `myelin-accelerator` / lib `myelin_accelerator`.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

