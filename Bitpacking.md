# Bitpacking

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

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

## Alignment

Packed buffers are `u32` (4-byte). For CUDA vectorized 128-bit loads, prefer 16-byte alignment on device-side consumers.

## Device GEMV/GEMM

Host packing is present; **packed ternary device kernels** are tracked as future in-boundary work (e.g. GH #9) — not required for host APIs today.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `7ed09a8` (main)*
*Cubic wiki outline: [home-introduction](https://www.cubic.dev/wikis/Limen-Neural/myelin-accelerator?page=home-introduction) (source commit 7ed09a8)*

