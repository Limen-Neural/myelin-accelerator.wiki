# Kernel Loading

![Wiki hero](assets/hero-16x9.jpg)

## Compile-time embed

`src/gpu/kernel.rs` embeds PTX with `include_str!` from Cargo `OUT_DIR`:

- `spiking_network_sm_120.ptx`
- `vector_similarity_sm_120.ptx`
- `satsolver_sm_120.ptx`
- `ternary_gemm_sm_120.ptx` (packed ternary GEMV/GEMM, 0.2.0)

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

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*

