# Station: Grover Search

Amplitude amplification for unstructured search. Finds a marked element in an unsorted database of N items in O(√N) queries instead of O(N).

## What It Does

```rust
use shor_grover_exploration::grover::{GroverSearch, Oracle};

let n = 4;  // 16 items
let marked = 0b1011u32;  // item 11 is the target
let mut search = GroverSearch::new(n);
search.set_oracle(Box::new(|x| x == marked));
let result = search.run();
assert_eq!(result, marked);
```

## Key Concepts

- **Oracle** (U_ω): phase-flips the marked state — |ψ⟩ → |ψ⟩ except |ω⟩ → -|ω⟩
- **Diffusion operator** (U_s): inverts amplitudes about the mean — amplifies the marked state
- **Optimal iterations**: ⌊(π/4)√N⌋ — overshooting *reduces* success probability (the algorithm is periodic)
- **Amplitude amplification**: generalization to any problem with a verification oracle

## Why It Matters

Grover's algorithm is the "workhorse" of quantum speedups for search problems. It's also the basis for understanding amplitude amplification, which appears in collision finding, database search, and many other quantum algorithms.

The √N speedup is optimal — no quantum algorithm can do better for unstructured search ([Bennett et al., 1997](https://arxiv.org/abs/quant-ph/9611025)).

## Running This Station

```bash
cargo run --release       # runs Grover as part of the full session
cargo test -- grover      # 12 tests: oracles, iterations, success probability
```

## References

- [Lov K. Grover (1996). "A fast quantum mechanical algorithm for database search"](https://arxiv.org/abs/quant-ph/9605043) — the original paper
- [Wikipedia: Grover's algorithm](https://en.wikipedia.org/wiki/Grover%27s_algorithm) — overview with worked examples
- [Wikipedia: Amplitude amplification](https://en.wikipedia.org/wiki/Amplitude_amplification) — the general framework
- [Scott Aaronson's lecture notes on Grover's algorithm](https://www.scottaaronson.com/qclec/grover.html) — clear pedagogical treatment
