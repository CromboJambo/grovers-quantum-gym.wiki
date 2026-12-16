# Station: Positional Tracing

KV cache positional compression with provable error bounds. Exploits temporal smoothness of LLM attention patterns to compress position encodings.

## What It Does

```rust
use shor_grover_exploration::positional_tracing::{compress, reconstruct};

let positions = vec![0.1, 0.12, 0.15, 0.14, 0.18, 0.22];  // smooth sequence
let compressed = compress(&positions, 3);  // keep 3 anchors
let reconstructed = reconstruct(&compressed);
// Max error is bounded by the quantization step × sequence properties
```

## Key Concepts

- **Anchor selection**: pick representative positions that minimize reconstruction error
- **Temporal smoothness**: LLM attention patterns change slowly — adjacent positions are correlated
- **Bounded error**: unlike lossless compression, we prove an upper bound on reconstruction error
- **Quantization step**: the trade-off knob — smaller steps = better accuracy, more storage

## Why It Matters

KV caches are the dominant memory cost in LLM inference. Positional encodings within those caches exhibit strong temporal correlations that can be exploited for compression without significant quality loss. This station formalizes *when* and *how much* you can compress with provable guarantees.

Related work on KV cache compression:
- [Infini-Attention](https://arxiv.org/abs/2404.07143) — infinite context via compressed KV cache
- [H2O: Heavy-Hitter Oracle](https://arxiv.org/abs/2306.14048) — selective KV cache eviction
- [StreamingLLM](https://arxiv.org/abs/2309.17453) — attention sinks for long-context inference

## Formalization

Two Lean libraries back this station (see [Station Versioning Policy](Station-Versioning-Policy)):

- [Lean: PositionalCompress](Formalization-PositionalCompress) — lossless roundtrip for positional compression, proved for every sequence inside a bounded-width domain mirroring the Rust i64/i128 arithmetic. Discharged Dec 2026: 41/41 declarations axiom-clean, zero sorryAx.
- [Lean: KvCacheCompress](Formalization-KvCacheCompress) — bounded reconstruction error for LLM KV caches; 15/15 declarations axiom-clean.

The station ships at version 0.1.0, `formalized: true` — re-earned on the PositionalCompress discharge per the audit's discharge clause (`docs/lean/positional-compress-discharge-2026-12-16.md` in the code repository).

## Running This Station

```bash
cargo run --release       # runs positional tracing as part of the full session
cargo test -- positional  # tests for compression, reconstruction, error bounds
```

## References

- [Wikipedia: Key–value store](https://en.wikipedia.org/wiki/Key%E2%80%93value_store) — general KV data structures
- [Wikipedia: Quantization (signal processing)](https://en.wikipedia.org/wiki/Quantization_(signal_processing)) — the math behind bounded-error quantization
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — attention mechanism visualization
