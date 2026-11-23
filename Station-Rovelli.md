# Station: Rovelli & Relational Quantum Mechanics

Carlo Rovelli's relational interpretation of quantum mechanics (1996): physical properties are not intrinsic to systems but arise from interactions between them. There is no observer-independent description of reality.

## What It Does

```bash
cargo run --release       # runs Rovelli/RQM as part of the full session
cargo test -- rovelli     # 7 tests: quantum Zeno, wave-particle duality, entanglement correlations
```

## Key Concepts

- **No Observer-Independent State**: A system's state is always relative to another system. There is no God's-eye view — only descriptions relative to specific interactions. Mirrors relativity's "no preferred reference frame."
- **No Isolated Things**: What we call a "system" is an arbitrary boundary drawn around part of a larger interaction network. The same electron has different valid states relative to the detector, the lab environment, the Earth, and the galaxy.
- **Entangled Pair as Relationship**: In the singlet state |ψ⟩ = (|↑⟩ₐ|↓⟩ᵦ - |↓⟩ₐ|↑⟩ᵦ)/√2, particle A is B's observer and vice versa. The "spooky action at a distance" dissolves — there's just a relationship accessed from different angles.
- **Quantum Zeno Effect**: Repeated measurement suppresses quantum evolution. As measurement frequency → ∞, the system freezes (P(survive) → 1). Each measurement creates a fact relative to the apparatus.
- **Double-Slit Disturbance**: Interference loss when adding which-path detectors is not primarily mechanical momentum transfer but relational — the path information exists in the detector-particle relationship. Englert-Greenberger-Yasin duality: V² + D² ≤ 1.

## Why It Matters

RQM dissolves the measurement problem differently from every other interpretation:

| Interpretation | Measurement Problem | Ontology |
|---------------|-------------------|----------|
| Copenhagen | Collapse at observation (vague) | Wavefunction is tool, not real |
| Many Worlds | No collapse — branching | All outcomes exist in branches |
| Bohmian | Hidden variables guide particles | Particles + pilot wave (non-local) |
| **RQM** | **No collapse — relative facts** | **Properties exist only in relations** |

The von Neumann measurement chain doesn't need to "end" because there's no privileged observer outside the system. Each link has a definite state relative to its interaction partner. No global collapse needed — just consistent local facts.

## References

- [Carlo Rovelli (1996). "Relational Quantum Mechanics"](https://doi.org/10.1016/0375-9601(96)00018-X) — the original paper
- [Wikipedia: Relational quantum mechanics](https://en.wikipedia.org/wiki/Relational_quantum_mechanics) — overview and comparison with other interpretations
- [Rovelli's 2016 interview on RQM](https://www.quantamagazine.org/the-quantum-mechanics-of-carlo-rovelli-20160427/) — accessible explanation from the physicist himself
- [Wikipedia: Quantum Zeno effect](https://en.wikipedia.org/wiki/Quantum_Zeno_effect) — measurement-induced freezing of evolution
- [Wikipedia: Englert–Greenberger–Yasin relation](https://en.wikipedia.org/wiki/Englert%E2%80%93Greenberger%E2%80%93Yasin_relation) — wave-particle duality quantified
- [Science Advances (2019): Momentum disturbance in which-path measurements](https://www.science.org/journal/sciadv) — experimental evidence for relational vs mechanical disturbance
