# Grover's Quantum Gym

Classical simulations of quantum algorithms and mathematical structures. Think Gold's Gym for math: you walk in knowing what kind of place it is.

## Quick Start

```bash
cargo build --release
cargo run --release            # full session through all 29 stations
cargo test                     # 202 tests
cargo run --example rh_report  # Riemann Hypothesis verification report
```

Requires Rust 1.80+. Lean 4 formalizations are in `lean/` (separate build via `lake`).

## The Stations

| Station | What It Does | Key Concept |
|---------|-------------|-------------|
| [Grover Search](Station-Grover) | Unstructured search in O(√N) | Amplitude amplification |
| [Shor Factoring](Station-Shor) | Integer factorization via period-finding | Quantum Fourier Transform |
| [Positional Tracing](Station-Positional-Tracing) | KV cache positional compression | Bounded-error quantization |
| [Riemann Hypothesis](Station-RH) | Zeta function on the critical strip | Euler-Maclaurin summation |

## Formalizations (Lean 4)

| Formalization | What It Proves | Status |
|--------------|---------------|--------|
| [PositionalCompress](Formalization-PositionalCompress) | Lossless roundtrip for positional compression | ✅ Complete |
| [KvCacheCompress](Formalization-KvCacheCompress) | Bounded reconstruction error for LLM KV caches | ✅ Complete |

## Concepts

- [Why Classical Simulations?](Concept-Classical-Simulations) — what this repo is and isn't
- [The P vs NP Connection](Concept-PvsNP) — how these stations relate to complexity classes

## About the Name

It's like Gold's Gym or World's Gym. Not a description of every exercise available — a *brand*. You walk in knowing what kind of place it is: heavy, serious, structured work on fundamental problems.

## References

- [Wikipedia: Quantum computing](https://en.wikipedia.org/wiki/Quantum_computing)
- [Wikipedia: Grover's algorithm](https://en.wikipedia.org/wiki/Grover%27s_algorithm)
- [Wikipedia: Shor's algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm)
- [Wikipedia: Riemann hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis)
- [Lean 4 documentation](https://leanprover.github.io/lean4/doc/)
