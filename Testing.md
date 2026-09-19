# Testing

![Wiki hero](assets/hero-16x9.jpg)

## CPU (default)

```bash
cargo test --locked
cargo build --locked --no-default-features
cargo build --locked --no-default-features --release
```

Integration-style surface checks: `tests/api_contract.rs`.

## GPU (local / self-hosted)

```bash
cargo test --features cuda -- --ignored
```

Ignored tests expect a real device + successful PTX load.

## Format / lint

```bash
cargo fmt --check
cargo clippy --locked --no-default-features -- -D warnings
```

CI sets `RUSTFLAGS=-D warnings`.

## Related

- [CI and Quality](CI-and-Quality)
- [Benchmarking](Benchmarking)

---

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*

