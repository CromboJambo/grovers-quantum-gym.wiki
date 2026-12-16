# Lean Formalization: ThetaLiftMechanism

The exact-arithmetic core of Planat's theta-lift exposition (arXiv:2612.05457) of the Alpöge–Claude Dirichlet GRH argument: conductor-4 character splitting over ℚ(i), Gram-determinant index cost, and Chebyshev product formulas via p-adic valuations. 35 declarations (28 theorems + 7 definitions), zero `sorry`, every dependency within [propext, Classical.choice, Quot.sound]. Mechanism checkpoint only — the theta construction and determinant lower bounds are retained as attributed inputs (Rubinstein, Eto, Adriazola); nothing here touches the analytic core.

## What It Proves

Formal companion to the three parts of the [Theta-Lift Mechanism station](Station-Theta-Lift-Mechanism). Three result clusters:

**1. χ₄ splitting.** The conductor-4 character χ₄ = (−4/·) on ℚ(i): `chi4_table` reproduces Planat's Appendix A.2 values for n ∈ {2,…,16}; the splitting criterion is proved in general form — for all odd primes, p splits ⟺ −1 is a square mod p (`exists_sq_eq_neg_one_iff_mod_four`, via Mathlib's `ZMod.exists_sq_eq_neg_one_iff` plus the Legendre-symbol bridge `legendreSym_neg_one_eq_chi4`) — strictly stronger than the station's brute force over p ≤ 17; ramification at 2 via (1+i)(1−i) = 2 (`two_ramifies`).

**2. Gram-determinant index cost.** Eto's projection example completed: orthogonal projected basis z₁, z₂ with P² = P, Q² = Q, PQ = 0, P + Q = I; the dot products of the projected basis are *proved* to be exactly the entries of G = diag(1/5, 4/5) (`gram_of_projected_basis`), det G = 4/25 (`G2_det`); rescaling det U = 5 (`U2_det`) gives det(UGUᵀ) = 4 via the general identity det(M·N·Mᵀ) = (det M)² · det N over any CommRing (`det_mul_transpose_sq`, `ugu_transpose_det`). Coefficient integrality a·z₁ + b·z₂ ∈ ℤ² ⟺ a ≡ b (mod 5) is proved for all integers (`integrality_iff_mod_five`) — the station brute-forces [−10,10]².

**3. Chebyshev product formula.** Fixed determinant D₀ = det(T₀T₀ᵀ) = 1/225 with T₀ = diag(1/3, 1/5) (`D0_det`); p-adic valuations v₃(D₀) = v₅(D₀) = −2 via Mathlib `padicValRat` lemma chains (`v3_D0`, `v5_D0`); comparison determinants D₃ = 1/25, D₅ = 1/9 with ratios D₀/D₃ = 1/9, D₀/D₅ = 1/25; row corrections U₃ = diag(3,1), U₅ = diag(1,5) carrying v₃(det U₃) = v₅(det U₅) = 1.

The formalization is in `lean/ThetaLiftMechanism.lean` (module-system file, Lean 4.37-rc2 + pinned Mathlib).

## Key Theorems

**Part 1 — χ₄ splitting (8 theorems):** `mod_two_eq_one_of_ne_two`, `exists_sq_eq_neg_one_iff_mod_four`, `chi4_eq_one_iff_mod_four`, `not_prime_gaussianInt_iff_mod_four`, `legendreSym_neg_one_eq_chi4`, `legendreSym_neg_one_eq_one_iff_mod_four`, `two_ramifies`, `chi4_table`.

**Part 2 — Gram determinant (4 defs + 11 theorems/lemmas):** `P2`, `Q2`, `G2`, `U2`; `P2_sq`, `Q2_sq`, `P2Q2_zero`, `P2_add_Q2`, `gram_of_projected_basis`, `G2_det`, `U2_det`, `det_mul_transpose_sq`, `ugu_transpose_det`, `rat_div_five_isInt_iff_dvd`, `integrality_iff_mod_five`.

**Part 3 — product formula (3 defs + 9 theorems):** `T0`, `T3`, `T5`; `D0_det`, `D3_det`, `D5_det`, `v3_D0`, `v5_D0`, `ratio_D0_D3`, `ratio_D0_D5`, `v3_detU3`, `v5_detU5`.

## Scope Notes

1. **Every exact-arithmetic claim of the Rust station has a Lean counterpart** — per-part statement-fidelity tables in `docs/lean/theta-lift-audit-2026-12-15.md` (code repository). Two floating-point checkpoints are replaced by strictly stronger exact content; one table (λ₄ excess) is deliberately left as a floating-point checkpoint whose exact content — the χ₄ values — is formalized.
2. **Mechanism only.** The theta construction, determinant lower bounds, and analytic criteria remain attributed inputs in both artifacts. No overclaims in either direction.
3. Module-system file (leading `module` keyword): constants are not visible via classic `import` from outside; the axiom sweep uses same-file elaboration (concat method).

## Build

```bash
cd lean
lake build ThetaLiftMechanism              # explicit target; clean under forced recompile
python3 scripts/lean-audit/concat-sweep.py # axiom sweep (module-system file → concat method)
```

## Status

✅ Complete — audited 2026-12-15 per the refined versioning policy: 35/35 declarations resolved, zero sorryAx, all dependencies within [propext, Classical.choice, Quot.sound]. Station ships at 0.1.0 (`formalized: true`).

## References

- [M. Planat: *From Prime Sums to Gram Determinants*](https://arxiv.org/abs/2612.05457) (arXiv:2612.05457, Dec 2026) — the exposition this formalization mirrors
- [lsernau/grh-lean](https://github.com/lsernau/grh-lean) @ `72fead1` — pinned Lean source referenced by Planat's paper
- `docs/lean/theta-lift-audit-2026-12-15.md` (code repository) — audit record with per-part statement-fidelity tables
- [Theta-Lift Mechanism station](Station-Theta-Lift-Mechanism) — the computational companion (three parts, 7 tests)
- [Lean 4 documentation](https://leanprover.github.io/lean4/doc/) / [Mathlib documentation](https://mathlib4.github.io/mathlib/)