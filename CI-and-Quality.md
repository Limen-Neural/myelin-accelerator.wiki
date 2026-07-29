# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Workflow: `.github/workflows/ci.yml` (main @ `7ed09a8`).

## Jobs

| Job | Runner | What |
|-----|--------|------|
| **Lint** | `ubuntu-latest` | `cargo fmt --check`, clippy `--no-default-features` |
| **CPU checks** | `ubuntu-latest` | `cargo test --locked`, debug + release build without defaults |
| **CUDA build [self-hosted] (sm_120)** | `[self-hosted, linux, x64, gpu, cuda]` | CUDA build + PTX validation (debug + release in one job) |

Triggers: PR, push to `main`, `workflow_dispatch`.

Permissions: `contents: read`. Env: `RUSTFLAGS=-D warnings`.

## Self-hosted notes

- Job targets labels documented in the workflow comments.  
- If no runner matches, the job queues until pool timeout.  
- PTX artifacts uploaded under per-profile names when the job runs.

## Local parity

Match lint + CPU checks on every change; run CUDA path on a labeled GPU machine before claiming device-side correctness.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

