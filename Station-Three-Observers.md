# Station: Three Observers

One number line, three metrics — the archimedean absolute value against 2-adic and 3-adic divisibility. Ostrowski's theorem (1916, Acta Math. 41:271–284) makes the observer list exhaustive: every nontrivial absolute value on ℚ is |·|∞ or some |·|ₚ — there is no fourth observer. The station makes that exhaustiveness concrete with exact integer arithmetic (valuations, no floats): ruler tables, order inversions between metrics, ultrametric certificates, the product formula, ball geometry, and convergence divergence. It grew out of a thinking-out-loud thread on projective geometry, shadows, and "numbers speeding up and slowing down where we're not looking," and out of the theta-lift station's size-versus-divisibility mechanism.

## What It Does

```bash
cargo run --release --bin shor-grover-exploration -- --station three_observers
cargo test --lib three_observers  # 10 tests: valuations, Frac normalization/sign handling, hand-counted inversion counts (14 inversions + 7 ties for 1..8 at p=2), ultrametric zero-violation assertions, product-formula sweep, ball membership, convergence exponents
```

Six exact-arithmetic experiments:

- **Observer table.** d₂(n) = 2^(−v₂(n)) and d₃(n) = 3^(−v₃(n)) against the archimedean ruler for n ∈ 0..64 — divisibility read as magnitude. Powers of 2 collapse toward 0 under |·|₂ while growing without bound archimedeanly; the same numbers run the other way under |·|∞.
- **Order inversions.** Pairwise order-inversion counts between the archimedean and p-adic rulers over all pairs in 1..64 — the metrics genuinely disagree about what "bigger" means (hand-counted cross-check: 14 inversions + 7 ties for 1..8 at p=2).
- **Ultrametric certificates.** The strong triangle inequality d(x,z) ≤ max(d(x,y), d(y,z)) verified on EVERY triple for both p-adic observers (zero violations); the archimedean observer obeys only the weak inequality |x−z| ≤ |x−y| + |y−z| — its strong-form violations are counted and displayed, and that contrast is the experiment's content.
- **Product formula.** |x|∞ · ∏ₚ|x|ₚ = 1 verified exactly for all 4096 fractions a/b with 1 ≤ a,b ≤ 64 — the local-global compatibility that Ostrowski's proof rides on.
- **Ball geometry.** p-adic balls are arithmetic progressions (sublattices): the radius-1/2 2-adic ball around 0 is every even number — 33 of 65; the archimedean radius-1/2 ball contains no positive integer at all. Balls in ultrametric spaces are clopen and every point of a ball is its center — geometry with no "edge."
- **Convergence divergence.** 1+2^k collapses to 1 under |·|₂ (the series Σ2^k converges) while escaping to infinity under |·|∞ — the same sequence, opposite fates.

The display carries a compact historical lineage: Plato's cave → Alberti's window → Klein's Erlangen program → Poincaré/Einstein conventionality of simultaneity → Hensel/Ostrowski p-adics → Hasse–Minkowski local-global → Riemann/Berry–Keating primes-as-waves (with Montgomery–Dyson GUE) → Leibniz/Berkeley/Robinson transfer → Berkovich/Arakelov observers-as-points.

## Key Concepts

- **Ostrowski is exhaustive**: the three metrics on display are not a selection — they are all there is. Any "other" notion of size on ℚ decomposes into these.
- **Ultrametric geometry has no edges**: balls are sublattices, every point can serve as center, and the strong triangle inequality makes isosceles-triangle geometry universal. Archimedean metrics violate it constantly — that violation IS the archimedean signature.
- **The product formula is local-global in one line**: the archimedean observation exactly compensates the product of all p-adic ones. It is the compatibility condition behind Hasse–Minkowski and behind Ostrowski's classification itself.

## Verification Status

No in-repo Lean: ships at version 0.0.1, `formalized: false` per the refined policy. All six experiments are exact integer arithmetic (valuations of factorials and fractions over i64/i128 — no floats in any claim); 10 tests green, including hand-counted inversion counts as an independent check. A future 0.1.0 would need audited in-repo Lean for the station's own finite claims (theta-lift precedent).

## Why It Matters

- **Makes a classification theorem tangible**: Ostrowski's exhaustiveness stops being a name and becomes three rulers you can watch disagree, plus the product formula that reconciles them.
- **Bridges two gym threads**: the divisibility-as-magnitude mechanism is the theta-lift station's size-versus-divisibility idea run directly; the metric-side lineage (what distances determine vs what determines distances) cross-references the multidimensional-scaling and distance-sets stations.
- **The lineage is the lesson**: the same structural idea — observers, shadows, conventions — recurs from Plato through Berkovich. The station displays it because the recurrence is informative, not decorative.

## References

- `src/three_observers.rs` in the code repository — station source with the full display narrative
- Ostrowski, "Über die Eindeutigkeit der p-adischen Absolutwerte" / Acta Math. 41 (1916) 271–284 — the exhaustive observer list (attributed input)
- [Station: Theta-Lift Mechanism](Station-Theta-Lift-Mechanism) — the size-versus-divisibility sibling
- [Station: Multidimensional Scaling](Station-Multidimensional-Scaling) — the metric-side lineage
- [Station: Distance Sets](Station-Distance-Sets) — what distances determine (third of the geometry cluster sequence)