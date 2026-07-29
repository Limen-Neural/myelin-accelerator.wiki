# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Canonical detail: [docs/ARCHITECTURE.md](https://github.com/Limen-Neural/myelin-accelerator/blob/main/docs/ARCHITECTURE.md) on `main`.

## Owns (this crate)

| Area | Examples |
|------|----------|
| CUDA kernels | `cu/*.cu`, `cu/common.cuh`, `sm_120`-tuned reductions |
| PTX build | `build.rs` (`nvcc -ptx`), CMake `cuda_kernels`, embedded PTX |
| Safe GPU FFI | `GpuContext`, `KernelModule`, `GpuBuffer`, launch wrappers |
| Features | `cuda` (cust + nvtx), `bench` |
| CPU stub | `src/gpu_stub.rs` when `cuda` off |
| Host packing | `src/bitpacking.rs` |
| Local QA | CTest / GPU `#[ignore]` tests, `examples/benchmark.rs` |

**Rule:** if another project would copy a `.cu` or re-implement `cust` load/launch for the same primitive → it belongs here.

## Does not own

| Area | Put it in… |
|------|------------|
| Agent policies, chat loops | Product repos |
| Dataset / eval harnesses | Experiment / MLOps |
| High-level SAAQ recipes / manifests | e.g. corinth-canal |
| Full SNN training / optimizers | plasticity / training crates |
| Cloud multi-tenant runners | Infra (except this repo’s CI) |
| UI / dashboards | Viz projects |

## Consumers (expected)

- corinth-canal — routing / SAAQ GPU primitives  
- SNN / Spikenaut-class stacks — encode, LIF, rate, STDP when wrapped  
- Quant prototypes — packing + future ternary GEMV/GEMM  
- SAT research — satsolver path  
- Telemetry experiments — launches + nvtx  

Depend on **crate-root re-exports**, not private `src/gpu/*` or raw `OUT_DIR` PTX paths.

## Decision checklist

1. Reusable kernel / packing / launch? → myelin  
2. Needs model weights / datasets / experiment config? → higher-level  
3. Would two consumers copy this if refused? → myelin  
4. Fused product policy? → policy out; generic kernel only if reusable  
5. Public API change? → update ARCHITECTURE.md + rustdoc  

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

