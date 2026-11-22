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

## Formalization

See [Lean: KvCacheCompress](Formalization-KvCacheCompress) for the bounded-error proof in Lean 4.

## Running This Station

```bash
cargo run --release       # runs positional tracing as part of the full session
cargo test -- positional  # tests for compression, reconstruction, error bounds
```
