# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

Workflows: `.github/workflows/ci.yml` (main @ `26651ca`) and `.github/workflows/docker-cuda.yml`.

## Jobs (`ci.yml`)

| Job | Runner | What |
|-----|--------|------|
| **Lint** | `ubuntu-latest` | `cargo fmt --check`, clippy (`--no-default-features`) |
| **CPU checks** | `ubuntu-latest` | `cargo test --locked`, debug + release builds without defaults, CPU bench-example compile |
| **CUDA PTX compile [cloud, toolkit 13.3.1]** | `nvidia/cuda:13.3.1-devel` container (pinned digest) | Build + clippy with `cuda` feature, verify PTX is non-stub and ternary symbols present, offline `ptxas` assemble (sm_120), upload PTX artifacts |
| **CUDA build [self-hosted] (sm_120)** | `[self-hosted, linux, x64, gpu, cuda]` | CUDA build (debug + release) + PTX validation, GPU golden tests (`-- --ignored`), short GPU benchmark (`bench,cuda`), upload PTX artifacts |

Triggers: PR, push to `main`, `workflow_dispatch`. Permissions: `contents: read`. Env: `RUSTFLAGS=-D warnings`.

## `docker-cuda.yml`

**Docker CUDA 13.3.1** — builds the image (compile-only on GH-hosted runners) against the CUDA 13.3.1 devel image on PR / push to `main`.

## Self-hosted notes

- Job targets labels documented in the workflow comments.
- If no runner matches, the job queues until pool timeout.
- PTX artifacts uploaded under per-profile names when the job runs.
- The `cuda-build` job checks `nvcc --version` (required) and runs `nvidia-smi` (informational).

## Local parity

Match lint + CPU checks on every change; run the CUDA path on a labeled GPU machine before claiming device-side correctness.

```bash
cargo fmt --check
cargo clippy --locked --no-default-features -- -D warnings
cargo test --locked
cargo test --features cuda -- --ignored   # GPU goldens: real device + PTX load required
```

---

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*
