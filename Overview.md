# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **Limen-Neural/myelin-accelerator**, grounded in package `main` @ `7ed09a8`.

**Cubic wiki** (AI outline used as topology, same source commit):  
https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction

Cubic sections (for orientation):

| Cubic section | GitHub wiki pages |
|---------------|-------------------|
| Overview | Home, Getting Started, Hardware Targets, Architecture |
| Core features | Kernels, Bitpacking |
| Data management | GPU Memory |
| Backend systems | GpuAccelerator API, Kernel Loading |
| Developer tools | PTX Pipeline, CI and Quality |
| Testing | Testing, Benchmarking |
| Deployment | Cargo Features |

## One-line mission

Low-level, reusable GPU compute for neuromorphic / routing / SAT workloads: first-party CUDA → PTX, safe Rust FFI, device memory helpers, local quality/benchmark harness. **Not** a research orchestrator.

## Page map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro and API table |
| [Getting Started](Getting-Started) | Install / smoke |
| [Architecture](Architecture) | Owns vs not |
| [Hardware Targets](Hardware-Targets) | sm_120, 16 GB discipline |
| [Project Structure](Project-Structure) | Tree |
| [Kernels](Kernels) | Registered device symbols |
| [Bitpacking](Bitpacking) | Host pack/unpack |
| [GpuAccelerator API](GpuAccelerator-API) | High-level methods |
| [Kernel Loading](Kernel-Loading) | PTX embed |
| [GPU Memory](GPU-Memory) | Buffers |
| [Cargo Features](Cargo-Features) | `cuda` / `bench` |
| [PTX Pipeline](PTX-Pipeline) | nvcc paths |
| [Testing](Testing) | Tests |
| [CI and Quality](CI-and-Quality) | Workflows |
| [Benchmarking](Benchmarking) | Harness |
| [Ecosystem](Ecosystem) | Consumers |
| [Glossary](Glossary) | Terms |

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

