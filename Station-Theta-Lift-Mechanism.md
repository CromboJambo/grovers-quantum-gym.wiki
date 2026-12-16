# Station: Theta-Lift Mechanism

Michel Planat's worked-examples exposition (arXiv:2612.05457, Dec 2026) of the theta-lift mechanism behind Alpöge–Claude's Lean formalization of RH/GRH (Nov 2026). The station reproduces the "size-versus-divisibility" bookkeeping in exact arithmetic — conductor-4 characters over ℚ(i), Gram-determinant index costs, Chebyshev product formulas — as finite elementary calculations cross-checked against the paper text. It is a mechanism checkpoint, not a new proof: the theta construction and determinant lower bounds are retained as attributed inputs (Rubinstein, Eto, Adriazola).

## What It Does

```bash
cargo run --release --bin shor-grover-exploration -- --station theta_lift_mechanism
cargo test --lib theta_lift   # 7 tests: χ₄ table, λ₄ excess, splitting criterion, Gram identity, integrality, product formula, comparison determinants
```

Three parts, each mirroring a section of Planat's paper:

- **Part 1 — χ₄ and splitting (Appendix A.2).** Conductor-4 character χ₄ = (−4/·) over ℚ(i); the table for n ∈ {2,…,16}; the splitting criterion "p splits ⟺ −1 is a square mod p" checked by brute force for odd primes p ≤ 17; ramification at 2 via (1+i)(1−i) = 2; the λ₄ excess table as a floating-point checkpoint.
- **Part 2 — Projection / Gram determinant (§5.3, Eto's example completed).** Orthogonal projected basis z₁, z₂ with Gram matrix G = diag(1/5, 4/5); D = 4/25 — the denominator 5² is the index cost; rescaling det U = 5 gives det(UGUᵀ) = 4; coefficient integrality a·z₁ + b·z₂ ∈ ℤ² ⟺ a ≡ b (mod 5), brute-forced over [−10,10]².
- **Part 3 — Chebyshev / product formula (§5.4).** Fixed determinant D₀ = det(T₀T₀ᵀ) = 1/225 with v₃(D₀) = v₅(D₀) = −2; comparison determinants D₃ = 1/25, D₅ = 1/9 (ratios 1/9, 1/25); row corrections carrying v₃(det U₃) = v₅(det U₅) = 1.

## Key Concepts

- **Size-versus-divisibility**: local divisibility forces prime sums; archimedean norms give competing size bounds; one arithmetic determinant estimate compares both using the same main term H, which cancels in the difference — Planat's framing of the Alpöge–Claude argument.
- **Index cost of Gram determinants**: for a sublattice of index I, det Gram = I² · det Gram — clearing an index costs 2 log I, not one dimension. The exponent 2 on det U is what makes the log-5 coefficient equal 2.
- **Mechanism vs analytic core**: everything in the station is finite elementary arithmetic. The analytic inputs (Planat's Theorem H: simultaneous data at every large cutoff, upper/lower determinant hypotheses) are attributed, not reproduced — nothing here claims to touch the analytic core of Alpöge–Claude.

## Verification Status

Formalized in Lean: `lean/ThetaLiftMechanism.lean` — 35 declarations (28 theorems + 7 definitions), module-system file. Audited per the refined versioning policy (`docs/lean/theta-lift-audit-2026-12-15.md` in the code repository): `lake build ThetaLiftMechanism` clean under forced recompile; concat-method axiom sweep resolved 35/35 declarations, zero sorryAx, all dependencies within [propext, Classical.choice, Quot.sound]. The station's two floating-point log checkpoints are replaced in Lean by strictly stronger exact content (D·5² = 4; valuations instead of |ln D₀ − (−2 ln 3 − 2 ln 5)| < 1e-9); the λ₄ excess table stays a floating-point checkpoint — its exact content is the formalized χ₄ values. Ships at version 0.1.0, `formalized: true`.

See [Lean: ThetaLiftMechanism](Formalization-ThetaLiftMechanism) for the per-part statement-fidelity tables.

## Why It Matters

- **Riemann station connection**: this is the mechanism layer of the same Alpöge RH+GRH world the Riemann station computes below. Planat's exposition makes the algebraic bookkeeping accessible without the full ~300K-line Lean development; the gym tracks the community cleanup (leanprover-community/riemann-hypothesis) as the summit — this station is a worked example at its foot.
- **Honest scope**: kernel checks and statement fidelity are different layers. The in-repo formalization proves exactly the finite exact-arithmetic claims, and says so; the analytic core stays attributed.

## References

- [M. Planat: *From Prime Sums to Gram Determinants — Worked Examples in a Theta-Lift Approach to Dirichlet GRH*](https://arxiv.org/abs/2612.05457) (arXiv:2612.05457 [math.NT], Dec 2026) — local copy in `papers/theta_lift_dirichlet_grh/` in the code repository
- Alpöge–Claude Dirichlet GRH / RH argument (Nov 2026), as expounded by Planat; pinned Lean source [lsernau/grh-lean](https://github.com/lsernau/grh-lean) @ `72fead1`
- Attributed inputs: Rubinstein (theta construction, determinant bounds), Eto (projection example), Adriazola — retained as attributed claims, not formalized here
- [Lean: ThetaLiftMechanism](Formalization-ThetaLiftMechanism) — the formalization page with build + audit evidence