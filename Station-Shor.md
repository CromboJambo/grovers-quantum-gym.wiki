# Station: Shor Factoring

Period-finding and integer factorization. The algorithm that threatens RSA.

## What It Does

```rust
use shor_grover_exploration::shor::{ShorFactoring, find_order};

// Find the multiplicative order of a mod n
let order = find_order(7, 15);  // 7^4 ≡ 1 (mod 15) → order = 4

// Full factoring
let factors = ShorFactoring::factor(15);  // [3, 5]
```

## Key Concepts

- **Order finding**: find smallest r such that a^r ≡ 1 (mod N)
- **Periodicity → factors**: if r is even and a^(r/2) ≢ -1 (mod N), then gcd(a^(r/2) ± 1, N) gives non-trivial factors
- **Quantum Fourier Transform (QFT)**: extracts the hidden period from a superposition of states
- **Classical post-processing**: GCD computation to extract factors from the measured period

## Why It Matters

Shor's algorithm runs in O((log N)³) time — polynomial where all known classical algorithms are sub-exponential. This is why RSA with 2048-bit keys would fall to a sufficiently large quantum computer.

The reduction from factoring to order-finding is the key insight: if you can find the period of a^x mod N, you can factor N with high probability using just GCD computations.

## Running This Station

```bash
cargo run --release       # runs Shor as part of the full session
cargo test -- shor        # tests for order finding, QFT simulation, factoring
```

## References

- [Peter W. Shor (1994). "Algorithms for quantum computation: discrete logarithms and factoring"](https://arxiv.org/abs/funcc/9508027) — the original paper
- [Wikipedia: Shor's algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm) — step-by-step with examples
- [Wikipedia: Quantum Fourier transform](https://en.wikipedia.org/wiki/Quantum_Fourier_transform) — the QFT in detail
- [Wikipedia: Integer factorization](https://en.wikipedia.org/wiki/Integer_factorization) — classical algorithms for comparison
- [IBM Quantum: Shor's Algorithm tutorial](https://quantum.ibm.com/learn/tutorial/shors-algorithm) — interactive walkthrough
