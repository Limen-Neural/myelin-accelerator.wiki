# Kernel Loading

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Compile-time embed

`src/gpu/kernel.rs` embeds PTX with `include_str!` from Cargo `OUT_DIR`:

- `spiking_network_sm_120.ptx`
- `vector_similarity_sm_120.ptx`
- `satsolver_sm_120.ptx`

There is **no runtime filesystem lookup** of PTX files; bytes travel with the binary.

## Runtime load

`KernelModule::load()`:

1. Creates CUDA modules from the embedded PTX strings  
2. Maps each registered symbol name → module  
3. CUDA driver **JIT-compiles** PTX for the present device on first load  

NVTX ranges wrap load when `cuda` (and nvtx) is enabled.

## Symbol map

See [Kernels](Kernels) for the full registered list. `get_function(name)` returns a `cust` `Function` handle or `GpuError` if missing / not ready.

## Partial load helper

`KernelModule::load_satsolver()` exists for SAT-only scenarios (see source); full stack uses `load()`.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

