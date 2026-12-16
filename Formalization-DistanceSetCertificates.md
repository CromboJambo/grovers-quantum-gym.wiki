# Formalization: DistanceSetCertificates

`lean/DistanceSetCertificates.lean` — 31 declarations (17 theorems + 14 definitions), zero sorries, dependencies within {propext, Classical.choice, Quot.sound} only. Module-system file on Lean 4.37-rc2 + pinned Mathlib; built via explicit target (`lake build DistanceSetCertificates`). The finite-certificate library for the [[Station: Distance Sets]] station (OpenAI Math families 073/166/167), formalizing the station's own exact claims after lattice-energies and projection-convex — theta-lift precedent.

## What It Proves

Three general mechanism theorems plus kernel-decidable instances mirroring the station's tables:

- **Grid difference sets (family 166).** `realized_sqdist_eq_box_sums`: the squared distances between distinct pairs of {0..k−1}^d grid points EQUAL the nonzero box sums Σaᵢ² over differences −(k−1) ≤ aᵢ ≤ k−1, for every dimension d and every k ≥ 1. This is the exact content of the station's O(k^d) difference-vector counting trick — the Rust pair-based cross-check becomes a corollary of the equality rather than an independent witness.
- **Fiber invariance (family 167).** `fiber_invariant`: any distance-preserving injective self-map of any finite point set preserves per-pin fiber sizes at corresponding pins — polymorphic in the point type, no group structure required. Generalizes the station's exhaustive D₄ orbit-consistency check from group theory; `transpose_fiber_invariant` instantiates it with decidable hypotheses and a theorem-derived conclusion (not brute force).
- **Circle+center exception (family 167).** `center_sees_one_distance` + `center_fiber_is_all`: the center of a lattice circle sees exactly one distance, with fiber = all circle points — for every r ≥ 1, not just the station's samples {5, 25, 65}.
- **Decidable instances.** Grid distinct-distance counts (2×2 → 2, 3×3 → 5), unit-pair counts m = 2..4 (ordered = 2 × 2m(m−1)), Jacobi r₂(s) = 4(d₁−d₃) at s ∈ {5, 25} (the r=5 instance is exactly the station's 12-point circle count), Gauss circle partial sum at N = 20. Every instance is pure kernel `decide` — zero native_decide anywhere; maxRecDepth raised locally (8000 general, 20000 for r₂(25), 40000 for the Gauss sum) to let the Finset computations reduce.

## Key Theorems

- Part 1: `realized_sqdist_eq_box_sums` — grid difference-set equality (general d, k ≥ 1).
- Part 2: `fiber_invariant` — distance-preserving injective maps preserve fiber sizes (polymorphic).
- Part 3: `center_sees_one_distance`, `center_fiber_is_all` — circle+center exception (general r ≥ 1).
- Part 4 instances: `grid2_distinct_count`, `grid3_distinct_count`, `unit_pairs_2/3/4`, `transpose_preserves_grid3`, `transpose_preserves_sqDistZ_grid3`, `transpose_fiber_invariant`, `jacobi_r2_5`, `jacobi_r2_25`, `gauss_circle_sum_20`.

## Scope Notes

- Statement-fidelity note: `docs/lean/distance-set-certificates-audit-2026-12-16.md` in the code repository — full Lean ↔ Rust claim mapping. Three honest gaps recorded: (1) the general unit-pair formula 2m(m−1) proof is future work (Rust brute force carries it for m ≤ 20); (2) Jacobi's theorem itself stays attributed — Mathlib carries `GaussianInt` and Fermat's two-squares characterization but not the exact divisor formula (checked Dec 2026), so formalizing it would be a substantial independent project; (3) the ratio tables are corollary-level with no additional exact content.
- The papers' analytic cores remain attributed inputs in both artifacts: Falconer's conjecture (limit concept, no finite certificate — attributed not simulated), the Erdős c_d·n^(2/d) constant (family 166 has NO Lean formalization anywhere upstream as of d8a83e95f), and the D₄ group structure itself (used as a certifier, not reproved).
- Module-system file: constants are not visible via classic import, so the axiom sweep uses the concat method (`scripts/lean-audit/concat-sweep.py`, library in TARGETS) — same situation as §7 of the repo audit.

## Build

```bash
cd lean && lake build DistanceSetCertificates   # explicit target; clean build verified via forced recompile
python3 scripts/lean-audit/concat-sweep.py      # sweeps all TARGETS incl. DistanceSetCertificates
```

## Status

✅ Complete (17 theorems, 0 sorries — audited Dec 2026). Axiom sweep: 31/31 declarations resolved, rc=0, zero unknown identifiers, dependencies within {propext, Classical.choice, Quot.sound}; zero sorryAx, zero native_decide. Station `distance_sets` bumped 0.0.1 → 0.1.0, `formalized: true`, per the refined versioning policy.