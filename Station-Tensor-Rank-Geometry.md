# Station: Tensor Rank Geometry — When Low-Rank Approximation Fails

Tensor rank: the fewest rank-1 tensors that sum to a given tensor. For matrices this behaves well — {rank ≤ r} is closed, and best rank-r approximations exist (Eckart–Young). For order-3 tensors it does not: de Silva & Lim showed the best low-rank approximation problem can have no solution at all. This station is an exact-arithmetic checkpoint: every identity is integer or rational arithmetic, fully testable, with no floating point near any boundary. The mathematics is classical; nothing here is new.

## What It Does

```bash
cargo run --release --bin shor-grover-exploration -- --station tensor_rank_geometry
cargo test --release tensor_rank_geometry # 17 tests: Strassen identity, semicontinuity expansion, Kruskal bounds
```

Three experiments, all exact arithmetic (i64 / rationals):

## The Experiments

- **Strassen ⟨2⟩** — 2×2 matrix multiplication as a trilinear tensor. The naive decomposition has 8 rank-1 terms; Strassen's has 7. Verified entrywise as an explicit integer identity over random matrix pairs, and the 7-product evaluation is re-derived from the decomposition itself.
- **Rank vs border rank** — the "eight numbers" tensor A = e₁⊗e₁⊗e₂ + e₁⊗e₂⊗e₁ + e₂⊗e₁⊗e₁ has rank 3 (de Silva–Lim, Lemma 20) but border rank ≤ 2. With vₙ = n·e₁ + e₂, the family Aₙ = (1/n²)vₙ^⊗3 − n·e₁^⊗3 is a difference of two rank-1 tensors — hence rank ≤ 2 — and the multinomial expansion vₙ^⊗3 − n³e₁^⊗3 = n²A + nT₂ + e₂^⊗3 is verified exactly for n = 1..8. So Aₙ = A + T₂/n + e₂^⊗3/n² → A with no floating point involved: {rank ≤ 2} is not closed, no best rank-2 approximation of A exists — low-rank approximation is ill-posed for tensors, unlike matrices.
- **Identifiability** — Kruskal's criterion k_A + k_B + k_C ≥ 2r + 2 (k = Kruskal rank, computed here by exact rational Gaussian elimination). Case A (identity factors, r = 3) certifies identifiability; case B fails the criterion. The station is careful about what the criterion does *not* say: a dependent triple witnesses non-identifiability explicitly — there is no bare "non-identifiable" claim floating free of a certificate.

## Status

0.0.1, `formalized: false` — the identities are integer arithmetic checkpointed by tests; a Lean deformalization of the ⟨2⟩ identity and the semicontinuity expansion is listed as next work in the station output. Version policy: 0.0.x = simulation · 0.1.0 = Lean-backed core · 0.2.x = extended formal coverage · 1.0.0 = full coverage.

## References

- [V. de Silva, L.-H. Lim: Tensor rank and the ill-posedness of the best low-rank approximation problem](https://arxiv.org/abs/math/0607647) — SIAM J. Matrix Anal. Appl. 30(3):1084–1127 (2008); Theorem 1 and Lemma 20 are what experiment 2 checkpoints
- [J.H. Strassen: Gaussian elimination is not optimal](https://doi.org/10.1007/BF02165411) — Numer. Math. 13:354–356 (1969); ⟨2⟩ in 7 products
- [J.B. Kruskal: Three-way arrays: rank and uniqueness of trilinear decompositions](https://doi.org/10.1016/0024-3795(77)90069-6) — Linear Algebra Appl. 18:95–138 (1977); the identifiability criterion
- J.M. Landsberg: *Tensors: Geometry and Applications*, AMS GSM 128 (2012) — modern reference for tensor geometry