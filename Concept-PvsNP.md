# The P vs NP Connection

How do these stations relate to one of the biggest open problems in computer science?

## The Short Version

- **Grover**: gives a quadratic speedup for unstructured search. Doesn't solve NP-hard problems efficiently — 3-SAT on n variables still takes O(2^(n/2)) with Grover, which is exponential.
- **Shor**: solves integer factorization and discrete log in polynomial time. These are in BQP (bounded-error quantum polynomial time) but not known to be in P or NP-complete.
- **The gap**: no one has found an NP-complete problem that a quantum computer solves in polynomial time. If P ≠ NP (which most believe), then quantum computers won't solve NP-complete problems efficiently — they'll just make some specific problems (factoring, search) faster.

## What the Stations Show

| Station | Complexity Class Insight |
|---------|------------------------|
| Grover | BQP ⊇ P, but BQP ≠ NP (probably) — quadratic speedup only |
| Shor | Factoring ∈ BQP ∩ co-RP, not known to be in P — the "quantum advantage" sweet spot |
| Positional Tracing | Classical: exploiting structure (smoothness) for compression — analogous to how quantum algorithms exploit superposition |
| Riemann Hypothesis | Number theory at the boundary of what's computationally tractable |

## The Deeper Point

Quantum computers don't make NP-hard problems easy. They make *specific structured problems* easier by exploiting interference and entanglement in ways classical algorithms can't match. The stations here demonstrate that structure: periodicity (Shor), amplitude concentration (Grover), temporal smoothness (KV cache).

## References

- [Wikipedia: P versus NP problem](https://en.wikipedia.org/wiki/P_versus_NP_problem) — the problem itself
- [Wikipedia: BQP](https://en.wikipedia.org/wiki/Bounded-error_quantum_polynomial_time) — what quantum computers can do efficiently
- [Wikipedia: Quantum computational supremacy](https://en.wikipedia.org/wiki/Quantum_computational_supremacy) — where quantum beats classical
- [Clay Mathematics Institute: P vs NP](https://www.claymath.org/millennium-problems/p-vs-np-problem) — the $1M prize problem
