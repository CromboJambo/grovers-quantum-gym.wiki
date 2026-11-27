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
