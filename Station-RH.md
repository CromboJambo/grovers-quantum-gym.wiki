# Station: Riemann Hypothesis Verification

Euler-Maclaurin zeta computation on the critical strip. Verifies known zeros and scans for off-critical-line candidates.

## What It Does

```rust
use shor_grover_exploration::riemann::rh_verification::{
    zeta, verify_known_zeros, scan_critical_line
};

// Compute zeta(1/2 + it) at a known zero
let t = 14.134725;  // first non-trivial zero
let value = zeta(0.5, t);  // |value| should be ≈ 0

// Verify all known zeros
let results = verify_known_zeros();

// Scan for off-line zeros
let suspicious = scan_critical_line(0.7, 0.0, 100.0);  // σ=0.7, t∈[0,100]
```

## Key Concepts

- **Euler-Maclaurin summation**: approximates the zeta function using finite sums + correction terms
- **Bernoulli corrections**: B₁=1/2, B₂=1/6, B₄=-1/30 — the higher-order terms that make the approximation accurate
- **Critical line**: Re(s) = 1/2 — where all non-trivial zeros are conjectured to lie
- **Known zeros**: t ≈ 14.135, 21.022, 25.011, 30.425, 32.935, 37.586, 40.919, 43.327, 48.005, 49.774

## Why It Matters

This is a *verification* station — it doesn't prove the Riemann Hypothesis (that's beyond reach), but it demonstrates the numerical methods used to check it. The Euler-Maclaurin approach with sufficient Bernoulli terms can verify zeros to high precision.

Context: Levent Alpöge announced a Lean 4 formalization of RH verification on November 20, 2026. This station is the computational counterpart.

## Zeta Champions Experiment (Dec 2026)

A *zeta champion* is a local maximum of |ζ(1/2 + it)| exceeding every earlier value. Conrey–Farmer–Hiary–Looi–Pearce-Crump–Rubinstein–Stahura–Stahura compute the complete list below t < 2^59 assuming RH: 237 champions, largest |ζ| ≈ 1423.45 at t ≈ 3.8·10^17 (arXiv:2612.39589; local copy `papers/riemann_zeta_champions/`). The list is RH-conditional — on RH, |Z(t)| has a unique local maximum between consecutive zeros (their Lemma B.10), which is what lets them certify completeness with interval arithmetic + Turing's method.

The station reproduces the detection methodology at accessible heights:

```bash
cargo run --release --bin shor-grover-exploration -- --station riemann  # ZETA CHAMPIONS section
cargo test --lib riemann::zeta_champions                                # 8 structural tests
```

Scan of t ∈ [50, 1000] (step 0.01, 95k samples via the station's Riemann–Siegel machinery): **639 local maxima, 13 champions** vs an i.i.d.-peaks null expectation H_639 = 7.04 — the ~85% excess is the growing |ζ| envelope manufacturing records, directionally the paper's "champions are more numerous than independent-peak models predict". All 13 gym champions fall within 30° of phase 0 — the paper's "nearly real and positive at champions" observation holds at small t. Largest champion |ζ| = 9.4060 at t = 897.84, cross-validated via the eta-function identity (4-decimal agreement). Detector sanity: 639 maxima ≈ N(1000) − N(50) ≈ 638 zeros — one inter-zero peak each, as Lemma B.10 predicts. Protocol + limits: `docs/riemann/zeta-champions.md`.

Scope honesty: grid-based and resolution-limited (not certified like the paper's list), small-t only — a methodology reproduction, not a completeness claim. The i.i.d.-peaks null is the gym's own baseline, not the paper's Gaussian-peaks model or the Farmer–Gonek–Hughes conjecture.

The December 2026 scanner sweep completes the station's zeta-statistics thread: Wang's unconditional sixth-moment lower bound (`papers/riemann_sixth_moment/`) and Ji's CLTs for smoothed integrals (`papers/riemann_zeta_clt/`) join the record-value picture above. Three distinct Gaussian stories live on this station — GUE spacing statistics (conjectural, numerically supported), champion record values, and smoothed-integral fluctuations — plus Caprio's credal-set RH equivalence (`papers/riemann_imprecise_probabilist/`) and Doukali's restricted primorial criterion (`papers/riemann_primorial_criterion/`) as two more lenses on the conjecture itself.

## Running This Station

```bash
cargo run --example rh_report  # standalone report: known zeros + off-line scan
cargo test -- riemann          # tests for zeta computation and zero verification
```

## References

- [Wikipedia: Riemann hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis) — the conjecture and its significance
- [Wikipedia: Riemann zeta function](https://en.wikipedia.org/wiki/Riemann_zeta_function) — definition, properties, known zeros
- [Wikipedia: Euler–Maclaurin formula](https://en.wikipedia.org/wiki/Euler%E2%80%93Maclaurin_formula) — the summation method used here
- [Wikipedia: List of Riemann zeta function zeros](https://en.wikipedia.org/wiki/List_of_Riemann_zeta_function_zeros) — verified zero locations
- [Bernoulli numbers](https://en.wikipedia.org/wiki/Bernoulli_number) — the correction terms in Euler-Maclaurin
- [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) — community-maintained Lean formalization of Alpöge's RH + GRH proof (the summit our computations point toward)
- [anthropics/formal-math/zeta23](https://github.com/anthropics/formal-math/tree/main/zeta23) — Alpöge–Furman result: >⅔ of zeta zeros are simple and on the critical line (Lean formalized)
- [openai/math](https://github.com/openai/math) — 730 formal math manuscripts, 375 families (~42% with Lean proofs); includes RH-related work
- [Champions of the Riemann zeta function](https://arxiv.org/abs/2612.39589) (Conrey–Farmer–Hiary–Looi–Pearce-Crump–Rubinstein–Stahura–Stahura, Dec 2026) — RH-conditional complete list of record-setting |ζ(½+it)| maxima below 2^59: 237 champions, largest ≈ 1423.45. Vendored in `papers/riemann_zeta_champions/` with attribution note; the station's zeta_champions experiment reproduces its detection methodology at small t
- [The Integers We Thought We Knew: Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI](https://arxiv.org/abs/2612.39031) (Eto, Dec 2026) — meta-analysis of the announced extended-RH proofs; sum law ≙ Strassen spectral structure; product inequality behind abc / elliptic-curve-RH / BSD / Beal. Vendored in `papers/arithmetic_tensor_geometry/`; referenced from the station display beside the post-RH-proof anchor section
- [Coupling nearby heights in the sixth moment of the Riemann zeta function](https://arxiv.org/abs/2612.15262) (Wang, Dec 2026) — UNCONDITIONAL liminf > 41.7623 for the Conrey–Ghosh normalized sixth moment (conjectured limit 42; previous bound 41.6609), via ten-height coupling of Hardy's function + Dirichlet-polynomial projection. Vendored in `papers/riemann_sixth_moment/`; display block after ZETA CHAMPIONS
- [Two Central Limit Theorems for the Riemann ζ Function](https://arxiv.org/abs/2612.11409) (Ji, Dec 2026) — smoothed integrals of Hardy's Z and of Z(u)² − log(|u|/2π) − 2γ converge to the standard Gaussian for uniformly random centers in [T,2T]. Vendored in `papers/riemann_zeta_clt/`; display block after ZETA CHAMPIONS
- [Bernhard Riemann, the Imprecise Probabilist](https://arxiv.org/abs/2612.15215) (Caprio, Warwick CS, Dec 2026) — uniform estimation guarantees across a credal set exist IFF RH holds; equivalence Lean-verified per abstract (artifact not inspected). Vendored in `papers/riemann_imprecise_probabilist/`; display block after the Eto post-RH-proof section
- [Primes Between Consecutive Cubes in Lean](https://arxiv.org/abs/2612.13952) (Chen, Dec 2026) — formalization artifact: a prime in (n³, (n+1)³) via Schoenfeld's explicit bound for n ≥ 511 + kernel-checked Pratt certificates below; final declarations RH-free (Schoenfeld bound imported from a pinned RH formalization). Vendored in `papers/riemann_primes_between_cubes/`; display block at the end of PART 3 prime gaps
- [Restricted Primorial Criteria and Second-Order Extremal Values of the Euler Totient Function Equivalent to the Riemann Hypothesis](https://arxiv.org/abs/2612.05104) (Doukali, Dec 2026) — Nicolas's first-order primorial criterion generalized: for every fixed finite set F of primes, RH ⟺ Q_j(F)/φ(Q_j(F)) > e^{γ_F} log log Q_j(F) for all j ≥ 1; second-order limsup e^{γ_F}(4+γ−log 4π) under RH, +∞ otherwise. Vendored in `papers/riemann_primorial_criterion/`; display block after the Caprio equivalence, grouping the two RH-equivalence attachments
