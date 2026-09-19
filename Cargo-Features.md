# Cargo Features

![Wiki hero](assets/hero-16x9.jpg)

From `Cargo.toml` @ `26651ca`:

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

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*

