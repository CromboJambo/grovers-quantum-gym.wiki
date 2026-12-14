# Lean Formalization: MagnitudeGeometry

Leinster magnitude for two-point and equilateral metric spaces, plus a star-metric certificate that realizability and magnitude are independent invariants. 25 theorems across four sections, no `sorry` — it surpasses both other formalizations in the gym in size and scope, and rests entirely on established mathematics (Leinster, Schoenberg, classical MDS) rather than new claims.

## What It Proves

Formal companion to experiments 6–8 of the [Multidimensional Scaling station](Station-Multidimensional-Scaling). Three result clusters:

**1. Two-point magnitude** — for two points at distance L > 0, Leinster's weighting equation Z w = 1 (similarity matrix Z_ij = e^(−d(i,j))) has the unique constant solution w = 1/(1+e^(−L)), and the magnitude is

    |X₂| = 2 / (1 + e^(−L))

strictly between the merged value 1 and the separated limit 2.

**2. n-point equilateral generalization** — for `Fin n` with all pairwise distances L > 0:

```lean
theorem equilateralMagnitude_eq (n : ℕ) (L : ℝ) :
    equilateralMagnitude n L = (n : ℝ) / (1 + ((n : ℝ) - 1) * exp (-L))
```

The unique weighting is constant — the formal shadow of vertex-transitivity: every point has an identical similarity row, so no point can be distinguished by its magnitude data. Strict bounds 1 < |X_n| < n for n ≥ 2; specializes to the two-point theorem at n = 2; |X₁| = 1.

**3. Star certificate** — the star metric on four points (center–leaf 1, leaf–leaf 2) has strictly positive Leinster magnitude — explicit positive weighting: center (1−2e⁻¹)/(1+e⁻¹), leaves 1/(1+e⁻¹), magnitude 2(2e−1)/(e+1) ≈ 2.386 — yet the mean-zero witness ξ = (3,−1,−1,−1) gives ∑ ξᵢξⱼ d(i,j)² = 6 > 0, so the star is **not of negative type** and admits no isometric embedding into any real inner product space. Together: **realizability and magnitude are independent invariants.**

The formalization is in `lean/MagnitudeGeometry.lean` (455 lines, four sections).

## Key Theorems

**Two-point** — `twoPointWeighting_solves`, `twoPointWeighting_unique` (uniqueness makes the magnitude well-defined), `twoPointMagnitude_eq`, `twoPointMagnitude_bounds`.

**Equilateral** — `equilateralDist_self/nonneg/triangle` (the distance function is a genuine metric; triangle inequality by case analysis on which pairs coincide), `equilateral_den_pos` (denominator positive for every n, including n = 0), `equilateralWeighting_solves/unique`, `equilateralMagnitude_eq/one/bounds`, `equilateral_two_consistency`. The uniqueness proof sums the row identity over all points to pin down the total weight, then cancels pointwise — no division needed until the final step.

**Negative type and star** — `embedded_negative_type` (Schoenberg's easy direction, embeddable ⇒ negative type, assembled from mathlib's `inner_sum_smul_sum_smul_of_sum_eq_zero`), `star_weight_solves/pos`, `star_magnitude_eq/pos`, `starWitness_sum`, `star_witness_value` (defect exactly 6), `star_not_negative_type`, `star_not_embeddable`, `star_no_euclidean_embedding`, and the capstone `star_independence`: not realizable ∧ positive magnitude.

## Scope Notes

1. Only Schoenberg's easy direction (embeddable ⟹ negative type) is used — mathlib already supplies it; the converse is neither needed nor formalized here.
2. As of the pinned mathlib rev (`8b31bd71`), no theory of metric magnitude exists in mathlib; the weighting equations are formalized from scratch.
3. Numerical evaluations live in the Rust station — experiment 6(d) checkpoints the equilateral closed form against the solver to 10⁻⁹; this file carries exact statements only.

## Build

```bash
cd lean
lake build MagnitudeGeometry
```

## Status

✅ Complete — 25 theorems + 10 definitions across four sections, no `sorry`. PositionalCompress has one inductive case remaining; KvCacheCompress is complete at 8 theorems. MagnitudeGeometry is the largest and only one built entirely on established distance geometry.

## References

- [T. Leinster: The magnitude of metric spaces](https://arxiv.org/abs/1012.5857) — Doc. Math. 18 (2013) 857–905; magnitude as a cardinality-like invariant and the Z w = 1 system
- I.J. Schoenberg (1935): "Remarks to Maurice Fréchet's article…", Ann. of Math. 36:724–732 — isometric embeddability in Hilbert space ⇔ negative type
- [Multidimensional Scaling station](Station-Multidimensional-Scaling) — the computational companion (eight experiments, 20 tests)
- [Lean 4 documentation](https://leanprover.github.io/lean4/doc/) — the proof assistant
- [Mathlib documentation](https://mathlib4.github.io/mathlib/) — the Lean math library
- [Wikipedia: Formal verification](https://en.wikipedia.org/wiki/Formal_verification) — why we do this