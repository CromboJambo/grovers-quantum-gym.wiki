# Station: Schanuel's Conjecture & Algebraic Independence

OpenAI's claimed proof of Schanuel's conjecture (Math Family 382, December 2026) — the grand unifier of transcendental number theory. The station walks through what the conjecture says, why it subsumes Lindemann–Weierstrass, Hermite–Lindemann, and the four exponentials conjecture, and runs empirical shadow experiments on algebraic independence.

## What It Does

```bash
cargo run --release --bin shor-grover-exploration -- --station schanuel
cargo test --lib schanuel   # 8 tests: bookkeeping, relation search controls, rank shadow
```

Experiments:

- **Argument/exponential bookkeeping** — cos(π) = −1 style checks in f64 as a sanity layer for the claim structure.
- **Integer-polynomial relation search with control** — exhaustive degree ≤ 2 search on (π, 2π) finds a polynomial vanishing exactly on the line (best |P| = 0); the same search on (e, π) finds nothing, which is what independence predicts.
- **Sampled affine search on the five constants** — e, π, log π, e^π, π^e with LLM-style height bounds; no small relation found.
- **Rational-rank shadow** — min |a + b·π| over growing denominators reproduces the continued-fraction approximation structure (355/113 among them) that makes π hard to pin down rationally.

## Key Concepts

- **Schanuel's conjecture (Theorem 1.1)**: for any z ∈ ℂ^m, trdeg_ℚ ℚ(z₁,…,z_m, e^{z₁},…,e^{z_m}) ≥ rk_ℚ z — the transcendence degree of a number and its exponentials is at least the rational rank of the inputs.
- **Corollary 1.2**: e, π, log π, e^π, π^e are algebraically independent over ℚ — no polynomial with rational coefficients relates them.
- **Corollary 1.3**: four exponentials conjecture (strong form); π and the real logarithms of all primes are jointly algebraically independent.
- **Corollary 1.4**: Th(ℝ, <, +, ·, exp) is decidable — Tarski's 1948 problem, via Macintyre–Wilkie plus Berarducci–Gallinaro completeness.
- **Theorem 1.5**: differential-independence bound on the exponential graph — the intermediate step implying Theorem 1.1.
- **Proof strategy (paper's framing)**: write each z as ∫₁^{e^z} du/u along the path u = exp(s·z) and study how these period-like integrals vary under algebraic relations; machinery is "arithmetic tensor geometry" — 2-adic relative homology, Galois action on loop paths, monodromy groups.

## Verification Status

The claim is AI-produced (OpenAI internal model) and the Lean formalization was re-verified independently by Andrew Sutherland (MIT): all nine challenges pass every check across con-leche, con-ron, nanoda, both Lean kernels (default and paranoid), and the full lake comparator judge ("Your solution is okay!", exit 0).

The caveat the gym tracks apart: kernel checks verify the solution proves OpenAI's challenge statements — whether those statements capture every claim of the manuscript is a separate question. Kernel trust and statement fidelity are different layers. No Lean proof lives in this repo, so the station carries `formalized: false`, version 0.0.1 (simulation).

## Why It Matters

- The **Riemann station** connection: Corollary 1.3 lifts multiplicative independence of the primes to transcendence level — the same December release family as VP ≠ VNP and ω ≤ 9/4 (Family 107, the matmul_exponent station).
- The **Gödel/Turing stations** connection: decidability of the real exponential field moves the boundary of what computation can decide.
- OpenAI frames these manuscripts as "raw research data, rather than polished academic papers" — the gym treats them the same way: runnable experiments and honest verification status, not a press release.

## References

- [Schanuel's conjecture preprint (OpenAI Math Release, Family 382)](https://github.com/openai/math) — `preprints/Schanuels-conjecture-December-11-2026`, citation key `OAI:Schanuels-conjecture-December-11-2026`; local copy in `papers/schanuel_conjecture/`
- [Andrew Sutherland's verification page (MIT)](https://math.mit.edu/~drew/schanuel/) — all nine challenges, multi-kernel re-verification details
- [openai/math repository](https://github.com/openai/math) — 748 manuscripts, 379 families, Lean formalizations
- [Wikipedia: Schanuel's conjecture](https://en.wikipedia.org/wiki/Schanuel%27s_conjecture) — overview and known partial results
- [Wikipedia: Four exponentials conjecture](https://en.wikipedia.org/wiki/Four_exponentials_conjecture) — the strong-form corollary
- Companion preprint: "Monodromy and algebraic relations among periods" (same release, reference [19])