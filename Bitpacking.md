# Bitpacking

![Wiki hero](assets/hero-16x9.jpg)

Host-side utilities in `src/bitpacking.rs` (always available; no `cuda` feature required).

## Binary (1-bit)

- 32 values per `u32` word
- Bit `i` of word `w` → element `w * 32 + i`
- Set = true/1, clear = false/0

```rust
use myelin_accelerator::bitpacking::{pack_binary, unpack_binary, binary_word_count};

let packed = pack_binary(&[true, false, true]);
assert_eq!(binary_word_count(3), 1);
let back = unpack_binary(&packed, Some(3));
```

## Ternary (2-bit)

- 16 values per `u32` word
- Bits `(2*i, 2*i+1)` of word `w` → element `w * 16 + i`:

| Code | Value |
|------|-------|
| `0b00` | `0` |
| `0b01` | `+1` |
| `0b10` | `-1` |
| `0b11` | `0` (reserved; decode as zero) |

```rust
use myelin_accelerator::bitpacking::{pack_ternary, unpack_ternary};

let packed = pack_ternary(&[-1i8, 0, 1]);
let back = unpack_ternary(&packed, Some(3));
```

## Group-scaled ternary for device matmul

The device kernels need per-group scales next to the packed words:

- `pack_ternary_matrix` / `packed_words_for_matrix` — row-major `M × words_per_row(K)` packed weights
- `uniform_group_scales` / `groups_per_row` — `M × groups_per_row(K, group_size)` f32 scales (`DEFAULT_GROUP_SIZE`)
- `ternary_gemv_ref` / `ternary_gemm_ref` — host reference implementations (GPU golden tests compare against these)
- `ternary_payload_byte_len` / `packed_u32_as_le_bytes` / `packed_u32_from_le_bytes` — wire helpers

## Alignment

Packed buffers are `u32` (4-byte). For CUDA vectorized 128-bit loads, prefer 16-byte alignment on device-side consumers.

## Device GEMV/GEMM (shipped in 0.2.0)

Host packing feeds the **packed ternary device kernels** shipped in #26 (`cu/ternary_gemm.cu`, launched via `GpuAccelerator::{ternary_gemv, ternary_gemm}`) — the old "future work" note no longer applies. See [Kernels](Kernels) and [Benchmarking](Benchmarking).

## Lint note

`packed_u32_from_le_bytes` uses `slice::as_chunks::<4>()` — Rust/Clippy 1.98's `chunks_exact_to_as_chunks` lint fires on the old `chunks_exact` form under `-D warnings` (#29).

---

*Last updated: September 18, 2026 · Package tip: `26651ca` (main @ 0.2.0) · Devin (Cognition)*
