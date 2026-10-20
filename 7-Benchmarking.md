<!-- DeepWiki source=Limen-Neural/myelin-accelerator branch=main locale=en commit=26651ca0 generated_at=2026-09-19T01:11:02.763338 -->

# Benchmarking

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.toml](Cargo.toml)
- [examples/benchmark.rs](examples/benchmark.rs)

</details>



This page covers the benchmarking infrastructure provided by `examples/benchmark.rs`, designed to measure and validate performance across bitpacking utilities and CUDA kernels on Blackwell-class hardware.

For deep technical details, see the child pages:
- [Benchmark Harness and Reporting](#7.1)
- [Profiling and Developer Tooling](#7.2)

---

## CLI Interface and Suites

The benchmark tool uses a custom, minimal CLI parser to avoid external dependencies like `clap` while maintaining flexibility for automated performance regression testing.

| Flag | Argument | Description | Default |
| :--- | :--- | :--- | :--- |
| `--warmup` | `usize` | Number of non-timed iterations to prime the GPU/cache. | 10 |
| `--iterations` | `usize` | Number of timed iterations for statistics. | 100 |
| `--baseline` | `FILE` | Path to a previous JSON report for performance comparison. | None |
| `--output` | `PREFIX` | Prefix for generated `.json` and `.csv` reports. | `benchmark_results` |
| `--help` | N/A | Displays usage information and exits. | N/A |

### Execution Examples
- **CPU Bitpacking:** `cargo run --example benchmark --features bench` [examples/benchmark.rs:9-10]()
- **GPU Kernels:** `cargo run --example benchmark --features bench,cuda` [examples/benchmark.rs:12-13]()
- **Profiling:** `ncu --set full -o profile cargo run --example benchmark --features bench,cuda` [examples/benchmark.rs:33-33]()

Sources: [examples/benchmark.rs:46-153]()

---

## 7.1. Benchmark Harness and Reporting

The benchmarking harness handles warmup phases, timed executions, and nearest-rank percentile calculations ($P_{50}$, $P_{95}$, $P_{99}$), serializing results into structured JSON and CSV reports. 

For complete implementation details, metrics schema, baseline comparison logic, and execution harness flow, see [Benchmark Harness and Reporting](#7.1).

Sources: [examples/benchmark.rs:158-193](), [examples/benchmark.rs:196-241]()

---

## 7.2. Profiling and Developer Tooling

Kernel executions are instrumented with NVIDIA Tools Extension (NVTX) ranges to support timeline and hardware profiling via NVIDIA Nsight Systems and Nsight Compute. Developer tooling scripts also provide compile commands configuration and agent guides.

For full details on NVTX integration, profiling workflows, and contributor documentation, see [Profiling and Developer Tooling](#7.2).

Sources: [examples/benchmark.rs:11-41](), [Cargo.toml:16-18]()

## Baseline fixtures are repository-only

The sanitized baseline `tests/fixtures/bench/manifest.sanitized.json` and the other files in `tests/fixtures/bench/` live in the git repository for CI and local regression checks; they are not in the Cargo crate archive ([#36](https://github.com/Limen-Neural/myelin-accelerator/pull/36), `docs/BENCHMARKS.md`). From a full clone:

```bash
cargo run --locked --example benchmark --features bench -- \
  --baseline tests/fixtures/bench/manifest.sanitized.json \
  --output /tmp/myelin-bench-cmp
```

From a crates.io or `cargo package` checkout, point `--baseline` at a `{prefix}.manifest.json` you produced earlier. `--baseline` is read-only, and the harness refuses an `--output` prefix that would overwrite it.

*Section added 2026-10-20 by Wiki Keeper (Grok Bot) from main @ `6cdc3e4`.*
