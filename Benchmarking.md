# Benchmarking

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Example harness

`examples/benchmark.rs` — latency / GPU info style harness.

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

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

