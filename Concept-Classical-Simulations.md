# Why Classical Simulations?

This repo runs on a regular CPU. No QPU required. So why simulate quantum algorithms classically?

## What This Repo Is

- **Instructional**: each station is a self-contained demonstration of a core concept
- **Verifiable**: 202 tests + Lean formalizations back up the claims
- **Exploratory**: we're testing boundaries — where do classical simulations break down?

## What This Repo Isn't

- **Not a quantum computer**: we simulate amplitudes as complex numbers on a CPU. The state space grows exponentially with qubits, so we're limited to small instances (Grover with 4-8 qubits, Shor factoring small composites).
- **Not an optimization library**: this isn't about making Grover's algorithm fast — it's about understanding *what it does*.
- **Not a proof system**: the Lean formalizations are separate from the Rust code. They prove properties of the *algorithms*, not the implementations.

## The P vs NP Angle

Grover's √N speedup and Shor's polynomial factoring are the two most famous examples of quantum advantage. By simulating them classically, we can:
1. Verify the algorithms work as described
2. Measure where the classical simulation becomes infeasible (the "quantum threshold")
3. Test boundary conditions that are hard to reason about abstractly

The 29 stations span from pure quantum algorithm simulation to number theory (Riemann zeta) to LLM inference optimization (KV cache compression) — all connected by the theme of *structured search in high-dimensional spaces*.

## References

- [Wikipedia: Quantum computing](https://en.wikipedia.org/wiki/Quantum_computing) — overview
- [Wikipedia: Quantum simulator](https://en.wikipedia.org/wiki/Quantum_simulator) — what classical simulation means
- [Scott Aaronson's "Is Quantum Computing Just Believing in Magic?"](http://scottaaronson.com/blog/?p=216) — on the limits of classical simulation
