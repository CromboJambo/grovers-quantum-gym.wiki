# Station: Einstein Relativity

Special and general relativity: time dilation, proper time, relativistic Doppler shift, gravitational redshift, and the twin paradox. Demonstrates why spacetime is not absolute and how this connects to quantum mechanics.

## What It Does

```bash
cargo run --release       # runs Relativity as part of the full session
cargo test -- relativity  # 9 tests: time dilation, Hafele-Keating, Doppler, redshift
```

## Key Concepts

- **Special Relativity (1905)**: Two postulates — physics is the same in all inertial frames, and the speed of light is constant for all observers. From these follow time dilation (γ = 1/√(1-v²/c²)), length contraction, and relativistic Doppler shift.
- **General Relativity (1915)**: Gravity is not a force but the curvature of spacetime caused by mass-energy. Objects follow geodesics (straightest possible paths) through curved geometry.
- **Proper Time**: The time measured by a clock following its own worldline. Different paths through spacetime accumulate different proper times — this is why the traveling twin ages less.
- **Hafele-Keating Experiment (1971)**: Atomic clocks flown around the world on commercial airliners confirmed both special relativistic (velocity) and general relativistic (altitude/gravity) time dilation to within experimental uncertainty.

## Why It Matters

Relativity shows that "simultaneous" is frame-dependent, time is not universal, and space is not a fixed stage. These insights are prerequisites for understanding why quantum mechanics and relativity resist unification — QM assumes a universal time parameter while GR says time is local and dynamic.

The station also covers the **relativistic Doppler effect** (why moving objects change color) and **gravitational redshift** (why light climbing out of a gravity well loses energy), both directly relevant to cosmological observations like the CMB and galaxy redshift surveys.

## References

- [Albert Einstein (1905). "On the Electrodynamics of Moving Bodies"](https://en.wikisource.org/wiki/On_the_Electrodynamics_of_Moving_Bodies) — the original special relativity paper
- [Einstein (1916). "The Foundation of the General Theory of Relativity"](https://arxiv.org/abs/gr-qc/0703054) — the general relativity formulation
- [Hafele & Keating (1972). "Around-the-World Atomic Clocks: Observed Relativistic Time Gains"](https://doi.org/10.1103/PhysRevLett.30.441) — the airplane atomic clock experiment
- [Wikipedia: Special relativity](https://en.wikipedia.org/wiki/Special_relativity) — overview with derivations
- [Wikipedia: General relativity](https://en.wikipedia.org/wiki/General_relativity) — Einstein field equations and consequences
- [Wikipedia: Hafele–Keating experiment](https://en.wikipedia.org/wiki/Hafele%E2%80%93Keating_experiment) — details of the 1971 flight
- [Stanford Encyclopedia of Philosophy: Relativity](https://plato.stanford.edu/entries/sr/) — philosophical and technical depth
