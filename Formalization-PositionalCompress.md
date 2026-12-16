# Lean Formalization: PositionalCompress

Proves the lossless roundtrip property of positional compression: for every sequence inside a bounded-width domain, `reconstruct (compress S k) = some S`. 22 theorems + 19 definitions — 41 declarations, zero `sorry`, every dependency within [propext, Classical.choice, Quot.sound] (import-method sweep, Dec 2026).

## What It Proves

Given a sequence of natural numbers and a compression parameter k, the compressor selects anchors and encodes each element as raw / delta / anchor depending on cost. The formalization proves the roundtrip is lossless:

```lean
theorem positional_compress_lossless
    (S : List ℕ) (k : ℕ)
    (h_width : ∀ s ∈ S, s < 2 ^ 63)
    (h_cost : ∀ s ∈ S, raw_cost s < COST_INF) :
    let pc := compress S k
    reconstruct pc = some S
```

The formalization is in `lean/PositionalCompress/PositionalCompress.lean`.

Two statement-level facts worth knowing:

- **Sortedness is not required.** All three representation types decode unconditionally inside the domain — sortedness is what makes delta encoding *pay off*, not what makes it correct.
- **The domain hypotheses mirror the Rust implementation.** `h_width` (values < 2^63) keeps the two's-complement anchor packing `(idx << 32) | offset` in range (Rust: `EncodedElement.payload: i128`); `h_cost` (raw costs below the COST_INF = 2^64 sentinel) rules out the two pathologies where delta/anchor encoding is chosen but cannot be decoded when no nearest anchor exists. Outside the domain the station's own i64/i128 casts would overflow — so the conditional theorem is exactly what the code guarantees, no more and no less.

## Key Lemmas

- **Per-representation decode correctness**: `decode_raw_correct`, `decode_delta_correct_sorted/neg`, `decode_anchor_correct_nonneg/neg` — each representation type decodes unconditionally inside the domain
- **Sentinel discipline**: `choose_repr_ne_delta_of_none`, `choose_repr_ne_anchor_of_none` — when no nearest anchor exists, delta/anchor encoding is never chosen (the cost comparison rules it out); proved via a two-step `option_map_none_getD` helper that avoids elaboration blowup on composed Option.map+getD expressions
- **Anchor bookkeeping**: `anchors_subset_sequence`, `anchor_pack_roundtrip`, `nearest_anchor_spec`, `nearest_fold_states`
- **Stateful induction**: `compress_reconstruct_aux_lossless` — the core lemma with the state universally quantified *inside* the statement, so the induction hypothesis can be instantiated at `some a` in the cons step; the main theorem is its corollary at prev = none

## Build

```bash
cd lean
lake build PositionalCompress
```

## Status

✅ Complete — discharged Dec 2026. The aux lemma that blocked the station at the 2026-12-15 audit (`compress_reconstruct_aux_lossless`, one admitted inductive case) is proved by restructuring the stateful induction; import-method axiom sweep resolved 41/41 declarations, zero sorryAx. Statement-fidelity note (what changed from the audited statement and why): `docs/lean/positional-compress-discharge-2026-12-16.md` in the code repository. The station re-earned 0.1.0 per the versioning policy's discharge clause.

## References

- [Station: Positional Tracing](Station-Positional-Tracing) — the computational companion
- [Lean: KvCacheCompress](Formalization-KvCacheCompress) — bounded-error proof for LLM KV caches (same station, different guarantee)
- `docs/lean/audit-2026-12-15.md` and `docs/lean/positional-compress-discharge-2026-12-16.md` (code repository) — audit + discharge records
- [Lean 4 documentation](https://leanprover.github.io/lean4/doc/) — the proof assistant
- [Mathlib documentation](https://mathlib4.github.io/mathlib/) — the Lean math library