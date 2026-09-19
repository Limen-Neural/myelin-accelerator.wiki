# Kernels

![Wiki hero](assets/hero-16x9.jpg)

Device sources under `cu/`. Symbols registered in `KernelModule::load` (`src/gpu/kernel.rs`).

## PTX modules → symbols

### `ternary_gemm` (`cu/ternary_gemm.cu`) — shipped in 0.2.0

Group-scaled ternary device matmul (GH #9 / #26):

| Symbol | Role |
|--------|------|
| `ternary_gemv` | `y = scale(W) @ x` — M×K ternary × K vector; optional zero-trit skip |
| `ternary_gemm` | `C = scale(W) @ B` — M×K ternary × K×N dense, B/C row-major f32 |

16 ternary values per `u32`; per-group f32 scales (`group_size` validated > 0). Block 256, grid = ceil(m/256), NVTX ranges around each launch. Compiled to `ternary_gemm_sm_120.ptx`.

### `spiking_network` (`cu/spiking_network.cu`)

| Symbol | Role (summary) |
|--------|----------------|
| `poisson_encode` | Spike generation from rates |
| `lif_step` | LIF membrane step |
| `lif_step_weighted` | Weighted input LIF |
| `spike_rate` | Rate statistics |
| `reset_membrane` | Membrane reset |
| `stdp_update` | STDP-style weight update |
| `neuro_bias_logits` | Bias / logits helper |
| `membrane_dv_dt_reduce_pass1` | Membrane stats reduce |
| `routing_entropy_reduce_pass1` | Entropy reduce |
| `latent_reduce_pass2` | Second-pass reduce |

### `vector_similarity` (`cu/vector_similarity.cu`)

| Symbol | Role |
|--------|------|
| `cosine_similarity_batched` | Batched cosine |
| `cosine_similarity_top_k` | Warp-participating top-k routing |

### `satsolver` (`cu/satsolver.cu`)

| Symbol | Role |
|--------|------|
| `satsolver_init` | Walker init |
| `satsolver_step` | Search step |
| `satsolver_aux_update` | Aux state |
| `satsolver_check_solution` | Solution check |
| `satsolver_extract` | Extract assignment |
| `satsolver_best_reduce_pass1` | Best-score reduce pass 1 |
| `satsolver_best_reduce_pass2` | Final reduce |

Shared device helpers: `cu/common.cuh`.

## High-level wrappers today

`GpuAccelerator` currently wraps:

- `poisson_encode` / `_async`
- `satsolver_extract` / `_async`
- `satsolver_aux_reduce_best` / `_async`
- **`ternary_gemv` / `_async`** and **`ternary_gemm` / `_async`** (0.2.0)

Other registered kernels are available via `kernels()?.get_function("…")` + `cust` launch until dedicated methods land. Prefer growing stable methods for anything shared across consumers.

## Performance notes (mainline)

- SAT: multi-pass reduce; hot path avoids `atomicMin` serialization.
- Top-k similarity: parallel warp selection + block merge, not single-thread tail.
- Ternary GEMV/GEMM: row-major packed weights, one block per row (block 256), `skip_zeros` to bypass zero trits on device.

---

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*
