# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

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

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

