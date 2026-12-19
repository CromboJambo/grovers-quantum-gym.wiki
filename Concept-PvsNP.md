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

## Recent Development: VP != VNP over Every Field (2026)

A 70-page paper claims superpolynomial lower bounds for general arithmetic circuits computing the permanent (characteristic != 2) and the unsigned Hamiltonian-cycle polynomial (all fields), hence **VP != VNP over every field**.

- **Model:** Claude · **Provider:** Anthropic (authors listed as "CLAUDE / ANTHROPIC")
- **Source:** <https://github.com/anthropics/formal-math/blob/main/vp-vnp/paper.pdf> · merged as PR #51, 2026-11-23
- **Formalization:** ~73k lines of Lean 4; locally reproduced build passes (9032 jobs) and `#print axioms` shows exactly `[propext, Classical.choice, Quot.sound]`
- **Reference copy in this repo:** `papers/vp_vnp/` (PDF + text + attribution/verification note)
- **Caveats:** proofs were found and written by AI and have not been checked by a human mathematician; the bound is quasi-polynomial (not exponential); this is algebraic complexity, so it does **not** settle the Boolean P vs NP question.

## Recent Development: the gym formalizes Cook–Levin in-repo (Dec 2026)

The P vs NP connection stopped being only a reading assignment this December: `lean/PvsNP.lean` now carries an in-progress formalization of the Cook–Levin theorem machinery itself.

- **`NP_reduces_to_SAT` is stated** — `∀ L, InNP L → PolyTimeReducible L SAT` — with the full equivalence chain `L w = SAT (f w)` proved across legs A–D (verifier simulation, soundness + completeness with padding invariance, encode/decode correctness).
- **One leg remains admitted**: leg 4a — TM2-computability of the builder `f` (the "G5b assembly wall") — carries a documented `sorry`. The obstacle was structural: the frozen encoding scheme's unary length prefixes doubled each child's encoded size at every and/or node → 2^Θ(depth) output. A December fix unfroze the encoder (prefix-stability lemmas added, `pairEncode` stays frozen); the computability proof and polynomial-bound bookkeeping are not yet assembled.
- **Machine substrate landed**: `CookLevinBuilder` (builder machines M0→M3′b), `WalkPhase` (the canonical 168-label walk machine, extracted as its own library under an extraction ruling that kept the dump output byte-identical), `StreamModel` (region-structured stream model of the initial gadget), and `WalkLedger` (bounded-termination measure — chain-phase well-founded reachability of the driver state is proved; `walk_terminates` itself is not yet assembled). All build green; WalkLedger carries zero sorries.
- **Cross-validation**: every Lean machine has a Rust port asserting identical step counts (`src/g3_machines.rs`, 54 controls; `src/cook_levin_formula.rs`, 11 tests) — two implementations agreeing on step counts, head, state, and cells is the evidence both match design intent.

Honest status: formalization in progress, not a completed theorem. The repo tracks it section by section (`docs/state/g3-evaluator-design.md`, `docs/state/walkledger-b2-measure-design.md`). The distinction that runs through this whole gym applies to the formalization too: stated ≠ proved.

## References

- [Wikipedia: P versus NP problem](https://en.wikipedia.org/wiki/P_versus_NP_problem) — the problem itself
- [Wikipedia: BQP](https://en.wikipedia.org/wiki/Bounded-error_quantum_polynomial_time) — what quantum computers can do efficiently
- [Wikipedia: Quantum computational supremacy](https://en.wikipedia.org/wiki/Quantum_computational_supremacy) — where quantum beats classical
- [Clay Mathematics Institute: P vs NP](https://www.claymath.org/millennium-problems/p-vs-np-problem) — the $1M prize problem
- [VP != VNP over every field](https://github.com/anthropics/formal-math/blob/main/vp-vnp/paper.pdf) — Claude (model) / Anthropic (provider), 2026; algebraic-complexity analogue, formalized in Lean 4
