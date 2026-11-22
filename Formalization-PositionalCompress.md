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

🔄 In progress — 10 of 11 lemmas/theorems proven. The main roundtrip theorem (`compress_reconstruct_roundtrip`) has one remaining inductive case (the cons step). All supporting lemmas (anchor selection preserves order, residual reconstruction, etc.) are complete.

## References

- [Lean 4 documentation](https://leanprover.github.io/lean4/doc/) — the proof assistant
- [Mathlib documentation](https://mathlib4.github.io/mathlib/) — the Lean math library
- [Wikipedia: Formal verification](https://en.wikipedia.org/wiki/Formal_verification) — why we do this
