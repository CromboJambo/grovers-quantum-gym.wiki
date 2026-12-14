# Station: The ABC Conjecture — Effective abc

OpenAI's claimed proof of the abc conjecture (Math Release Family 383, preprint dated December 11, 2026): for coprime a + b = c, the size of c is controlled by the *primes* dividing abc, not their multiplicities. The headline result makes the conjecture **effective** — an explicit, computable constant K_ε replaces the existential quantifier.

## What It Does

```bash
cargo run --release --bin shor-grover-exploration -- --station abc_conjecture
cargo test --release abc_conjecture   # 9 tests: radical table, scan invariants, sharpness families, thresholds
```

## The Conjecture (Masser–Oesterlé, 1985)

For every ε > 0 there is K_ε with `c ≤ K_ε · rad(abc)^(1+ε)` for all coprime positive a + b = c, where rad(m) is the product of distinct primes of m. Equivalently: limsup log c / log rad(abc) ≤ 1.

Origin: Szpiro's conjecture on elliptic curves via the Frey–Hellegouarch equation y² = x(x−a)(x+b), discriminant 16(abc)². The polynomial model is Mason–Stothers: for f + g = h coprime in ℂ[t], max(deg f, deg g, deg h) ≤ #{roots of fgh} − 1 — coefficient one.

## What the Preprint Claims

| Theorem | Content |
|---------|---------|
| **A — Effective abc** | `c ≤ max{ tow₆(10¹⁵·N), rad(abc)^(1+ε) }`, N = 1 + ⌈1/ε⌉, tow_{j+1}(t) = 2^tow_j(t). For rational ε the least K_ε is computable. |
| **B — Moving binary forms** | Height inequality for points off a binary form's zero divisor; F = XY(X+Y) gives abc over every fixed number field. |
| **C — Uniform heights on curves** | The Vojta/Faltings direction: g ≥ 2, empty boundary ⇒ height bounds. |
| **D — Exceptional ranges** | At most exp(exp(exp(10¹²/η))) dyadic intervals of log c / log 2 contain a triple with rad(abc) ≤ c^(1−η). |

Context: Alpöge announced abc proofs over number fields using Claude on December 7, 2026 (that archive's Lean files state results *without proofs*). This paper makes no priority claims and is independent of that announcement and of Mochizuki's IUT (disputed — Scholze–Stix 2018).

## Experiments in the Station

- **Quality scan** — every coprime triple a + b = c with c ≤ 10⁴, via an SPF radical table. 15,198,742 triples; 121 with rad(abc) < c (the finite exceptions the conjecture permits). Top: (1, 4374, 4375) with 4375 = 5⁴·7, rad = 210, q ≈ 1.568 — power-rich triples are the extremal regime; the canonical (1, 8, 9) doesn't even make the top eight. Dyadic-interval sparsity is the empirical shadow of Theorem D; an empirical K_ε table shows small bounded multipliers (≤ 20 here) versus the paper's tower.
- **Sharpness families** (constructed for the station, verified exactly):
  - (1, 2^m−1, 2^m): rad(abc) ≤ 2c always, family unbounded ⇒ any exponent below 1 fails. Verified m = 2..30; Mersenne-prime exponents give q → 1⁻, squarefull ones push q just above 1.
  - (1, 3^(2ʲ)−1, 3^(2ʲ)): LTE gives v₂(3^(2ʲ)−1) = j+2 exactly (checked by modular exponentiation for j ≤ 16), so c/rad > 2^(j+1)/3 → ∞ ⇒ ε = 0 fails. Exact ratios for j ≤ 5 meet the bound tightly (10.667 = 32/3 at j = 4).
  - Sandwich: exponent 1 fails, every 1−δ fails, 1+ε holds with explicit K_ε. The ε > 0 is exactly the slack these families consume.
- **Tower threshold in log space** — K_ε = tow₆(10¹⁵·N) made concrete: the first exponential alone has ~10¹⁶ decimal digits. "Effective" means computable in principle, not usable in practice; the working content is the rad^(1+ε) branch plus Theorem D's finiteness.
- **Consequences** — the Frey/Fermat chain upgraded: a hypothetical coprime aⁿ + bⁿ = cⁿ gives c^(n−3−3ε) ≤ K_ε, an explicit bound for n ≥ 4 where classical abc gives only "finitely many". Squarefree counting (Granville 1998): 607,926 of 10⁶ squarefree, density within 1.1×10⁻⁶ of 6/π².

## Verification Status

Andrew Sutherland (MIT) independently rebuilt the Family 383 Lean files on December 12, 2026: 1,189 modules / 248,201 lines (Lean v4.34.1, Mathlib d13f23b7). ClassicalABC, EffectiveABC, SharpHigherABC pass every check; MinimalFourTermException fails only `lake comparator`'s proof-term identity check (auto-generated typeclass instance differs in size; statements identical; passes all eight other kernels). All theorems depend only on propext, Classical.choice, Quot.sound.

Sutherland's framing: **"machine-checked, not yet accepted"** — kernel checking does not settle whether the formal statements capture every claim of the manuscript. The gym tracks the two layers apart; this station keeps `formalized: false` because no Lean proof lives in *this* repo (same policy as the schanuel station).

## References

- [The abc conjecture — OpenAI Math Release, Family 383](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-abc-conjecture-December-11-2026/paper.pdf) — the preprint (local copy: `papers/abc_conjecture/`)
- [A. Sutherland: Outside checks of OpenAI's abc Lean proofs](https://math.mit.edu/~drew/abc/) — independent rebuild, December 12, 2026
- [Wikipedia: ABC conjecture](https://en.wikipedia.org/wiki/Abc_conjecture) — overview and history
- [Scholze–Stix (2018): "Why abc is still a conjecture"](https://www.math.uni-bonn.de/~scholze/abc.pdf) — the IUT dispute
- Elkies (1991): ABC implies Mordell; Granville (1998): ABC allows counting squarefrees; Stewart–Yu (1991): log c ≪ r^(1/3)(log r)³; Zhang (Nov 2026): log c ≪_ε r^ε — the bound ladder the preprint's §1.4 reconstructs