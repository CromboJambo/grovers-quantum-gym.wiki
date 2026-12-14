# Station: Multidimensional Scaling — Geometry from Distances

Classical MDS (Torgerson 1952; Gower 1966): recover a point configuration from pairwise distances alone, up to rigid motion. The station's question is what *position* means when there is no origin — and it ends at two invariants of the distance matrix that turn out to be **independent**, with fiber structure showing the collapse from geometry to magnitude loses Schoenberg's line entirely. The mathematics is standard distance geometry; nothing here is new.

## What It Does

```bash
cargo run --release --bin shor-grover-exploration -- --station multidimensional_scaling
cargo test --release multidimensional_scaling   # 22 tests: recovery invariants, bipolar trick, magnitude solvers, Schoenberg spectra, fiber collision
```

Double-centering B = −½ J D² J (J = I − 𝟙𝟙ᵀ/n) turns a distance matrix into a Gram matrix; a self-contained Jacobi rotation eigensolver recovers coordinates from its spectrum. Nine experiments probe what survives when the origin is removed:

## The Experiments

- **Line and plane recovery** — configurations recovered from distances alone, up to rigid motion.
- **Two-anchor bipolar trick** — with anchors at ±a, x = (d₁² − d₂²)/4a recovers the horizontal offset regardless of vertical height: the perpendicular components cancel in the difference of squared distances.
- **Magnitude from origin vs magnitude to the whole set** — naive origin-based weighting diverges under asymmetry; Leinster's fix weights each point against *all* others, not just against a distinguished one.
- **Reflection ambiguity** — distances are invariant under reflection, so symmetric configurations cannot pin down orientation; MDS recovers geometry only up to rigid motion (including mirrors).
- **Schoenberg realizability** — a distance matrix embeds isometrically into Euclidean space iff the doubly-centered −½ J D² J is positive semidefinite; a negative eigenvalue certifies non-embeddability.
- **Leinster magnitude** — solve Z w = 1 with Z_ij = e^(−d(i,j)); |X| = Σᵢ wᵢ. Two points: closed form 2/(1+e^(−L)) with unique weighting. Equilateral n points (experiment 6d): |X_n| = n/(1+(n−1)e^(−L)), verified numerically for n ∈ {3,4,5} against the Rust solver; weights constant to 10⁻⁹ — vertex-transitivity made algebraic.
- **Embedding dimension** — the rank of the centered Gram matrix is the minimal embedding dimension; kernel witnesses identify which directions collapse.
- **Realizability vs magnitude independence** — the star metric on four points (center–leaf 1, leaf–leaf 2) has strictly positive Leinster magnitude — explicit positive weighting: center (1−2e⁻¹)/(1+e⁻¹), leaves 1/(1+e⁻¹) — yet its doubly-centered Gram matrix has a negative eigenvalue. No isometric Euclidean embedding exists; the two invariants are independent.
- **Reference profiles & the magnitude fiber** — each row of D is a viewpoint P_r; symmetry classes of row-equality (distances to all third parties agree) detect vertex orbits: star → {center}, {leaves}; equilateral → one class, every reference sees the same world. The unique triangle side length sharing the star's magnitude, L₀ = log(2m/(3−m)) ≈ 2.051246, collides exactly through the solver — yet the two spaces sit on opposite sides of Schoenberg's line (planar rank-2 Gram vs negative eigenvalue −0.25). Magnitude does not determine geometry.

## The Equilateral Formula

For n points pairwise at distance L, the unique Leinster weighting is constant, w = 1/(1+(n−1)e^(−L)), and

    |X_n| = n / (1 + (n−1) e^(−L))

The limits interpolate between two extremes: L → ∞ gives |X_n| → n (n discrete points), L → 0 collapses everything to a single point of magnitude 1. At n = 2 it reduces to the two-point formula. Constant weights need no embedding argument — symmetry alone forces them, and Lean makes that precise.

## Formalization

[Formalization:MagnitudeGeometry](Formalization-MagnitudeGeometry) carries the full inventory; `lean/MagnitudeGeometry.lean` — 32 theorems, no `sorry`:

- Two-point magnitude 2/(1+e^(−L)) with unique Leinster weighting (Z positive definite, hence invertible).
- The n-point equilateral generalization above: existence, uniqueness, constant weights for L > 0, strict bounds 1 < |X_n| < n for n ≥ 2, and specialization to the two-point formula at n = 2.
- Star-metric independence certificate: an explicit positive weighting solves Z w = 1 (magnitude > 0), while negative type fails.
- Fiber structure: L ↦ |X_n(L)| strictly increasing with explicit witness log(m(n−1)/(n−m)); the star's magnitude value is attained by a realizable planar triangle (`star_fiber_realizable`) — magnitude does not determine realizability.

The station is at **0.2.0** with `formalized: true` — MagnitudeGeometry covers the key claims of experiments 3 and 5–9; experiment 6(d) numerically checkpoints the equilateral closed form and experiment 9 the fiber collision against the Rust solver. Version policy: 0.0.x = simulation · 0.1.0 = Lean-backed core · 0.2.x = extended formal coverage · 1.0.0 = full coverage.

## References

- [T. Leinster: The magnitude of metric spaces](https://arxiv.org/abs/1012.5857) — Doc. Math. 18 (2013) 857–905; magnitude as a cardinality-like invariant and the Z w = 1 system
- I.J. Schoenberg (1935): "Remarks to Maurice Fréchet's article…", Ann. of Math. 36:724–732 — isometric embeddability in Hilbert space ⇔ negative type; the centered-Gram criterion this station computes
- Torgerson (1952), Gower (1966): double-centering and latent-root methods for classical MDS
- [Wikipedia: Multidimensional scaling](https://en.wikipedia.org/wiki/Multidimensional_scaling) — overview and history
- [Negative type and bi-Lipschitz embeddings into Hilbert space](https://arxiv.org/abs/2309.16070) — modern treatment of Schoenberg's criterion