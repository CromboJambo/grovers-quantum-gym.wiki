# Awesome Resources

Curated list of formalization efforts, papers, and references this gym has been working with. Not a comprehensive bibliography — just the things that are actually shaping what we're doing here.

## Formalization Efforts (Active)

The big ongoing projects turning open math problems into machine-checked Lean 4 proofs. These are where the field is moving right now.

| Repo | What It Is | Why Read It |
|------|-----------|-------------|
| [leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis) | Community cleanup of Alpöge's RH + GRH proof (Lean 4, 3,800+ commits since Nov 20, 2026) | The actual proof our Riemann station computes below. 3,800 commits of community members making a 17M-line AI-generated proof readable and maintainable. Watch this repo to see how a formalization matures after announcement. |
| [anthropics/formal-math](https://github.com/anthropics/formal-math) | Anthropic's Lean 4 formalizations: zeta23, ETH refutation, 3sum-apsp | Three distinct results in one repo. The ETH refutation (deterministic TM counting k-CNF satisfying assignments faster than 2^n) directly contradicts what our ETH station assumes — worth reading carefully. |
| [openai/math](https://github.com/openai/math) | 730 manuscripts in 375 families from OpenAI's internal model (~42% formalized) | Raw research data at scale. The VP != VNP result we reference in `papers/vp_vnp/` comes from here. The "families" organization (principal result + companions + consequences) is a useful way to think about how proofs relate. |
| [ChatAndBuild/conjectures](https://github.com/ChatAndBuild/conjectures) | 17 Lean projects, each an RH/GRH consequence with explicit constants | The "consequence machine" — given RH is true (per Alpöge), what follows? Each conjecture is a submodule with proof tiers tracking how much depends on RH vs. being unconditionally known. Clean structure for formalization work. |
| [leanprover-community/batteries](https://github.com/leanprover-community/batteries) | Extended Lean library ("batteries included") | Infrastructure layer that many of the above build on. Where to look when a lemma is missing from Mathlib. The `proof_wanted` declaration system is a good model for tracking gaps. |

## The RH Landscape

Specific to Riemann Hypothesis work — both the proof and the computational side.

- **[Alpöge's original remark](https://alpo.ge/remark.pdf)** (Nov 20, 2026) — 4 pages announcing the proof. Local copy in `papers/riemann_hypothesis/paper.pdf`.
- **[Community Lean repo](https://github.com/leanprover-community/riemann-hypothesis)** — the maintained formalization. Proves RH + GRH for Dirichlet L-functions with no axioms beyond `propext`, `Quot.sound`, `Classical.choice`.
- **[Alpöge–Furman zero simplicity](https://github.com/anthropics/formal-math/tree/main/zeta23)** (arXiv:2608.13637) — more than two thirds of zeta zeros are simple and on the critical line. Formalized in Lean 4.33.
- **[Odlyzko 1987](https://www.ams.org/journals/mcom/1987-48-176/S0025-5718-1987-0866119-7/S0025-5718-1987-0866119-7.pdf)** — "The distribution of spacings between zeros of the zeta function." The original GUE comparison study. Our `docs/riemann/gue-comparison.md` is a smaller-scale replication of this.
- **[Montgomery 1973](https://www.ams.org/journals/proc/1973-048-02/S0002-9939-1975-0368176-X/S0002-9939-1975-0368176-X.pdf)** — "The pair correlation of zeros of the zeta function." The theoretical basis for expecting GUE statistics.
- **[List of Riemann zeta function zeros](https://en.wikipedia.org/wiki/List_of_Riemann_zeta_function_zeros)** — verified zero locations for cross-checking any computation.
- **[Champions of the Riemann zeta function](https://arxiv.org/abs/2612.39589)** (Conrey–Farmer–Hiary–Looi–Pearce-Crump–Rubinstein–Stahura–Stahura, Dec 2026) — RH-conditional complete list of zeta champions below t < 2^59: 237 record-setting local maxima of |ζ(½+it)|, largest ≈ 1423.45 at t ≈ 3.8·10^17. Champions are more numerous but much smaller than independent-Gaussian-peaks models predict; ζ is nearly real and positive at champions. Vendored in `papers/riemann_zeta_champions/`; the RH station's zeta_champions experiment reproduces the detection methodology at small t (13 champions vs i.i.d.-null 7.04 over [50, 1000], all within 30° of phase 0).
- **[Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI](https://arxiv.org/abs/2612.39031)** (Eto, Dec 2026) — what the announced extended-RH proofs have in common: a product inequality between local and global functionals behind the abc / elliptic-curve-RH / BSD / Beal proofs; the sum law is equivalent to Strassen's spectral structure. Vendored in `papers/arithmetic_tensor_geometry/`. Read alongside the openai/math entries — this is the published map of that territory, and it flags what is (axioms, preorders, square — Lean) vs isn't (the cross-proof comparison — source analysis) formalized.
- **[The ratios conjecture for the Riemann zeta function](https://arxiv.org/abs/2612.38276)** (Ye, Dec 2026) — under RH, verifies the leading asymptotic of the ratios conjecture for 2-of-2-factor moments with real sufficiently large shifts. Why read it: the moment side of the same random-matrix picture as the GUE spacing work above; a candidate future experiment for the RH station (low moments vs conjectured asymptotics).
- **[Coupling nearby heights in the sixth moment of the Riemann zeta function](https://arxiv.org/abs/2612.15262)** (Wang, Dec 2026) — UNCONDITIONAL lower bound: the normalized Conrey–Ghosh sixth moment has liminf > 41.7623 (previous 41.6609; conjectured limit 42). Ten-height coupling of Hardy's function via a polynomial identity + Dirichlet-polynomial projection recovers ~30% of the gap on the test region; ancillary files include rational certificates and verification scripts. Vendored in `papers/riemann_sixth_moment/`. Why read it: the extremal-moments side of the zeta-statistics picture — champions measure record values of |ζ|, this measures moment growth without assuming RH.
- **[Two Central Limit Theorems for the Riemann ζ Function](https://arxiv.org/abs/2612.11409)** (Ji, Dec 2026) — smoothed integrals of Hardy's Z and of Z(u)² − log(|u|/2π) − 2γ converge to the standard Gaussian when the center is uniform in [T,2T] (smoothing lengths T^{1/4}/L₁, T^{1/2}/L₂). Vendored in `papers/riemann_zeta_clt/`. Why read it: Gaussian FLUCTUATIONS of smoothed integrals — a third distinct Gaussian story alongside GUE spacing statistics and champion record values; don't conflate the three.
- **[Bernhard Riemann, the Imprecise Probabilist](https://arxiv.org/abs/2612.15215)** (Caprio, Warwick CS, Dec 2026) — a new RH equivalence in imprecise-probability theory: uniform estimation guarantees across a credal set exist IFF RH holds; the equivalence and principal supporting results are Lean-verified per abstract (artifact not inspected). Vendored in `papers/riemann_imprecise_probabilist/`. Why read it: another lens on "what RH is equivalent to" — the biconditional is unconditional while RH itself remains open; a probability-theory paper (math.PR primary), not analytic number theory.
- **[Restricted Primorial Criteria and Second-Order Extremal Values of the Euler Totient Function Equivalent to the Riemann Hypothesis](https://arxiv.org/abs/2612.05104)** (Doukali, Dec 2026) — Nicolas's first-order primorial criterion generalized to integers avoiding a fixed finite set of primes F: RH ⟺ Q_j(F)/φ(Q_j(F)) > e^{γ_F} log log Q_j(F) for all j ≥ 1, via an exact finite-factor transfer identity; second-order limsup of the restricted totient discrepancy equals e^{γ_F}(4+γ−log 4π) under RH, +∞ otherwise. Vendored in `papers/riemann_primorial_criterion/`. Why read it: the criterion inequality is finitely checkable at small j — a mechanism demonstration; the biconditional itself is not numerically testable. Different axis from the Gaussian stories above (totient discrepancy, Nicolas criterion family).

## Diophantine Approximation & Additive Combinatorics

Scanner finds from the December 2026 arXiv batch — no station attachment yet. Abstracts verified against arXiv on 2026-12-24; full texts unread for the entries below, so treat claims as abstract-level until read.

- **[A complete disproof of the inhomogeneous Duffin–Schaeffer conjecture](https://arxiv.org/abs/2612.38673)** (Hauke-Treuer, Dec 2026) — for every nonzero inhomogeneous parameter, some approximation function violates the conjectured zero-full dichotomy (Ramírez's inhomogeneous analogue of the Koukoulopoulos–Maynard theorem). Why read it: a major metric-NT dichotomy dies in its strongest form; the homogeneous Duffin–Schaeffer (Koukoulopoulos–Maynard 2019) survives — the contrast is the story.
- **[The Strong Littlewood Conjecture for Every N and a Simpler Inverse Theorem](https://arxiv.org/abs/2612.39753)** (Alsalem, Warwick, Dec 2026) — settles the strong conjecture for every N via a computer-assisted proof plus a shorter inverse theorem; fully formalised in Lean ([Zenodo artifact](https://doi.org/10.5281/zenodo.25565337)). Why read it: this is harmonic-analysis Littlewood (MSC 42A05) — not the Diophantine-approximation Littlewood conjecture; a clean case study in computer-assisted formalization. Read the full paper before citing — 8 pages, and the statement's identity from the abstract alone is incomplete.
- **[A proof of Tao's conjecture on sum-difference exponents and rational complexity](https://arxiv.org/abs/2612.38451)** (Li, Dec 2026) — 2 − SD(R;s) ≍_k 1/D, where D measures the degree/coefficient complexity of expressing slope s as a quotient of integer polynomials in the reference slopes; formally verified in Lean. Why read it: sum-difference phenomena meet rational complexity; the interpolation-inequality encoding (many independent difference-set elements in one polynomial's coefficients) is reusable machinery.
- **[Proof of a conjecture on missing integers in overpartition k-tuples](https://arxiv.org/abs/2612.39719)** (Li, Dec 2026) — both parts of a Kalita–Saikia conjecture on parity biases mod powers of two for missing integers in ordered overpartition tuples, via generating-function expansions + an elementary divisor-series identity. Why read it: clean conjecture resolution in partition theory; the reduction to parity properties of divisor functions and sums of squares is the technique to steal.
- **[Proofs of Hardin's conjectures on pairs of nondecreasing sequences](https://arxiv.org/abs/2612.10191)** (Kamiyama, Dec 2026) — proves all of Hardin's 2011 OEIS conjectures (A203286–A203297) on T(n,k), counting pairs of nondecreasing sequences with equal zero-multiplicity and equal total sum, via Ehrhart theory. Why read it: empirical sequence conjectures falling to lattice-point machinery; same partition-adjacent family (MSC 05A17/11P81) as the overpartition entry above. Abstract-level verified 2026-12-24.

## Complexity Theory

P vs NP, ETH, and the formalization of complexity results.

- **[VP != VNP over every field](https://github.com/openai/math)** (Claude/Anthropic) — reference copy in `papers/vp_vnp/`. Proves VP ≠ VNP for all fields, settling a central question in algebraic complexity.
- **[ETH refutation](https://github.com/anthropics/formal-math/tree/main/eth)** (Claude, Anthropic) — deterministic TM counting k-CNF satisfying assignments in subexponential time. If correct, this refutes the Exponential Time Hypothesis our ETH station is built around. Read before trusting the station's framing.
- **[3SUM/APSP bounds](https://github.com/anthropics/formal-math/tree/main/3sum-apsp)** (Alman–Vassilevska Williams, arXiv:2610.06783) — 3SUM in O(n^1.9992), APSP in O(n^2.99942). Formalized item by item.
- **[Clay Mathematics Institute](https://www.claymath.org/millennium-problems)** — the official source for Millennium Prize problem statements and status.

## Navier-Stokes

Millennium Prize: existence and smoothness of 3D Navier-Stokes solutions.

- **[OpenAI Lean formalization](https://github.com/openai/math)** — NS-related formalizations in the 730-manuscript collection. Local reference data in `ns3d/`.
- **[arXiv:2609.17642](https://arxiv.org/abs/2609.17642)** — 2D Navier-Stokes blowup simulation (local copy in `ns3d/arxiv-2609.17642.pdf`).
- **Local solver** — `src/navier_stokes.rs` + `examples/ns3d.rs`: pseudo-spectral 3D solver with BKM blowup criterion tracking, ABC flow validation (rel err 3e-16), Taylor-Green vortex benchmark.

## Lean Ecosystem

Tools and libraries for working with formal math in Lean 4.

- **[Mathlib documentation](https://leanprover-community.github.io/mathlib4_docs/)** — the main community library. Search here before writing a lemma from scratch.
- **[Batteries](https://github.com/leanprover-community/batteries)** — extended library with `proof_wanted` tracking for missing lemmas.
- **[Lean 4 documentation](https://leanprover.github.io/lean4/doc/)** — language reference and tutorial.
- **[Palomar registry](https://palomar-registry.org/)** — submission template and registry used by `anthropics/formal-math` for formalization challenges.
- **[nanoda](https://github.com/SebastianElkabetz/nanoda)** — independent Lean proof checker used to verify Alpöge's RH proof (accepts the same axioms as Lean's kernel but with a different implementation).

## Key Papers Referenced by Stations

Classical results that stations are built around. Most are linked from their respective station pages; this is the quick reference.

| Station | Paper / Result | Year |
|---------|---------------|------|
| Grover Search | [Grover, "A fast quantum mechanical algorithm for database search"](https://arxiv.org/abs/quant-ph/9605043) | 1996 |
| Shor Factoring | [Shor, "Polynomial-time algorithms for prime factorization and discrete logarithms"](https://arxiv.org/abs/quant-ph/9508027) | 1994 |
| RSA Encryption | [Rivest, Shamir, Adleman, "A Method for Obtaining Digital Signatures and Public-Key Cryptosystems"](https://people.csail.mit.edu/rivest/PDFs/BIT1978_GettingDigitalSignatures.pdf) | 1977 |
| FFT | [Cooley & Tukey, "An algorithm for the machine calculation of complex Fourier series"](https://epubs.siam.org/doi/10.1137/0710001) | 1965 |
| Attention Mechanism | [Vaswani et al., "Attention Is All You Need"](https://arxiv.org/abs/1706.03762) | 2017 |
| Gödel Incompleteness | [Gödel, "Über formal unentscheidbare Sätze"](https://plato.stanford.edu/entries/goedel-incompleteness/) | 1931 |
| Bell's Theorem | [Bell, "On the Einstein Podolsky Rosen paradox"](https://link.springer.com/article/10.1007/BF00752184) | 1964 |
| Shannon Information Theory | [Shannon, "A Mathematical Theory of Communication"](https://arxiv.org/pdf/1804.03823.pdf) | 1948 |
| Einstein Relativity | [Einstein, "Zur Elektrodynamik bewegter Körper"](https://en.wikipedia.org/wiki/Special_relativity) | 1905 |
| Rovelli Relational QM | [Rovelli, "Relational quantum mechanics"](https://link.springer.com/article/10.1007/BF02171675) | 1996 |

## General References

- **[Clay Mathematics Institute](https://www.claymath.org/millennium-problems)** — Millennium Prize problem statements and status
- **[Wikipedia: Quantum computing](https://en.wikipedia.org/wiki/Quantum_computing)** — general reference
- **[Wikipedia: Riemann hypothesis](https://en.wikipedia.org/wiki/Riemann_hypothesis)** — the conjecture and its significance
- **[Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/)** — for the philosophy stations (Gödel, Everett, Wheeler)
- **[AFP: Nested Multisets, Hereditary Multisets, Syntactic Ordinals](https://isa-afp.org/entries/Nested_Multisets_Ordinals.html)** (Blanchette–Fleury–Traytel, Isabelle/HOL, 2016) — well-founded and linear Dershowitz–Manna nested-multiset order; hereditary multisets isomorphic to syntactic ordinals < ε₀ in Cantor normal form. Vendored in `papers/nested_multisets_ordinals/`, attached to the Turing Machines & Halting Problem station: the termination-proof side of the halting-problem story — Goodstein sequences and the Hydra battle terminate, but not provably in Peano arithmetic; ordinals below ε₀ are exactly the extra well-founded machinery.
- **[Primes Between Consecutive Cubes in Lean](https://arxiv.org/abs/2612.13952)** (Chen, Dec 2026) — Lean 4 formalization artifact: a prime lies in (n³, (n+1)³) for every n ≥ 1, via Schoenfeld's explicit Chebyshev bound for n ≥ 511 and kernel-checked Pratt certificates below; final declarations are RH-free (the Schoenfeld bound is imported from a pinned RH formalization — dependency chain stated precisely in the attribution note). Vendored in `papers/riemann_primes_between_cubes/`, attached to the Riemann station's prime-gaps section: a small, verifiable case study in what "formalized in Lean" means for a concrete assertion. The paper's own framing: the contribution is the formalization + verification artifacts, not a new prime-gap theorem.
- **[Proof of the Henderson–Matthews Conjecture for Dickson Polynomials of the Second Kind in the Relative Cubic Case](https://arxiv.org/abs/2612.10608)** (Fan–Wang, Dec 2026) — permutation-polynomial criterion for E_k(X,a) over F_q with q = r³, r = p^e: if k+1 ≡ ±r(r+1) (mod q−1) and k+1 ≡ ±r(r−1) (mod q+1) with independent signs, then E_k permutes F_q; proved by reducing to injectivity of a rational square map on two odd cosets. Why it's here: finite-field polynomial dynamics with no station fit yet; abstract-level verified 2026-12-24, full text unread.
- **[Rubin's conjecture at the prime 2](https://arxiv.org/abs/2612.05177)** (Kezuka, Dec 2026) — proves the signed decomposition of norm-compatible local units in the anticyclotomic ℤ₂-extension of the unramified quadratic extension of ℚ₂ holds integrally at p=2 — not a formal specialization of the odd-prime setting (the μ₆ torsion of the Lubin–Tate tower's Galois group has even order, breaking eigenspace arguments); integral freeness via an explicit elliptic unit + explicit Heegner point on the conductor-27 curve. Applications: every central L-value of a twist by an anticyclotomic ℤ₂-character with root number +1 is nonzero, and the minus signed Selmer group vanishes. Why it's here: Iwasawa theory with no station fit yet (no elliptic-curve/L-function/Iwasawa station among the 50); abstract-level verified 2026-12-24, full text unread.

---

**Maintenance note**: This page is a living document. When a station references a new paper or repo, it goes here. When a formalization effort completes or is superseded, update the entry rather than leaving stale links. The goal is "what should someone read next?" not "everything that has ever been published."
