# Lean Formalization: PositionalCompress

Proves the lossless roundtrip property of positional compression.

## What It Proves

Given a sequence of positions and a compression algorithm that selects anchors and quantizes residuals:

```lean
theorem compress_reconstruct_roundtrip :
  ∀ (positions : List ℝ) (k : ℕ),
    reconstruct (compress positions k) = positions
```

The formalization is in `lean/PositionalCompress/PositionalCompress.lean`.

## Key Lemmas

- **Anchor selection preserves order**: selected anchors maintain the original sequence ordering
- **Residual reconstruction**: each position can be exactly reconstructed from its anchor + residual
- **Losslessness**: no information is lost in the compress → reconstruct cycle

## Build

```bash
cd lean
lake build PositionalCompress
```

## Status

✅ Complete — all theorems proven, no `sorry` remaining.
