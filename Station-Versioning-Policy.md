# Station Versioning Policy — how the gym grades formal verification

Each station declares a `STATION` constant (name, version, `formalized` flag, notes) in its Rust module; the gym session prints a registry of every station and its status at the end of a run. Versions grade how far a station's core claims are backed by machine-checked proofs — not how much code exists.

## Versions

| Version | Meaning |
|---------|---------|
| `0.0.x` | Simulation runs correctly; no formal verification in this repo |
| `0.1.0` | Key claims have **audited** Lean 4 formalization (see below) |
| `1.0.0` | Full theorem coverage for the station's core claims |

Stations that gain new formalized sections beyond the 0.1.0 release bump the minor (`0.1.x → 0.2.x`). The authoritative status is each module's `STATION` constant — never a count copied from docs or tables, including this one.

## What "audited" means

A compiling Lean file is not enough. A station earns 0.1.0 only when its core claims survive three checks:

1. **Explicit build** — `lake build <Target>` succeeds for the cited library. The package declares no default target; a bare `lake build` silently builds almost nothing.
2. **Axiom closure** — `#print axioms` output for every declaration contains only the standard set `[propext, Classical.choice, Quot.sound]`. Non-standard flags are classified, not lumped: `sorryAx` means admitted (unproven); `<name>._native.native_decide.ax_*` means proven but kernel-checking delegates to native compilation — a weaker trust level than pure kernel reduction.
3. **Statement fidelity** — the theorem statements match what the station claims to prove, cross-checked against the README inventory, spec documents, and station metadata.

The `formalized: true` flag prints as "formally verified in Lean" — it must cite an actual Lean artifact under `lean/`. Rust-side verification does not qualify.

## Current status (December 2026 full-repo audit)

The first complete audit swept 538 declarations across all 14 declared libraries plus 2 orphan work files, cross-validating the `#print axioms` results against build-log sorry warnings. Full record with per-library tables: `docs/lean/audit-2026-12-15.md` in the code repository.

| Station | Version | Audit verdict |
|---------|---------|---------------|
| `multidimensional_scaling` | 0.2.0 | **verified** — MagnitudeGeometry, 44/44 declarations axiom-clean (32 theorems + 12 definitions) |
| `positional_tracing` | 0.1.0 | **corrected, then re-earned** — was partial at audit time (KvCacheCompress axiom-clean 15/15; PositionalCompress main roundtrip theorem admits one inductive case via `compress_reconstruct_aux_lossless`); flag and version reset per policy the same day. Re-earned 0.1.0 on Dec 2026 discharge: sortedness dropped, explicit bounded-width domain hypotheses mirroring Rust i64/i128 arithmetic; import-method sweep 41/41 declarations axiom-clean; fidelity note `docs/lean/positional-compress-discharge-2026-12-16.md` |
| `grover_coset_search` | 0.0.1 | **corrected** — was flagged at audit time (`formalized: true` at 0.2.0 with no Lean artifact); flag reset to false and version to 0.0.x per policy the same day. Its verification is Rust-side orbit-stabilizer checks |

All other stations are simulations at `0.0.x`. Nine libraries in the repo are fully axiom-clean (MagnitudeGeometry, KvCacheCompress, HSPSkeleton, AlphaRenaming, ExprLocallyNameless, PrimeSpectrum, ConcreteGroups, NumberTheoryRSA, ShorSkeleton); PvsNP's five admits are tracked under a repair plan (`docs/state/g3-evaluator-design.md`).

**Post-audit updates (December 2026):** `theta_lift_mechanism` added at 0.1.0 (`formalized: true`) — `lean/ThetaLiftMechanism.lean`, 35 declarations, concat-method axiom sweep clean, statement-fidelity note `docs/lean/theta-lift-audit-2026-12-15.md`; see [Station: Theta-Lift Mechanism](Station-Theta-Lift-Mechanism). `positional_tracing` re-earned 0.1.0 on the PositionalCompress discharge (row above) — with it, ten libraries are fully axiom-clean. `lattice_energies` added at 0.0.1 (`formalized: false`) — first station operationalized from the vendored OpenAI geometry clusters (family 090); see [Station: Lattice Energies](Station-Lattice-Energies). `three_observers` and `projection_convex` added at 0.0.1 (`formalized: false`) — second and third stations operationalized from the vendored OpenAI geometry clusters (Ostrowski observers; Mahler/Petty/cone-lifts), Rust-side only with external Lean scope cited per family. `distance_sets` added at **0.1.0** (`formalized: true`) — `lean/DistanceSetCertificates.lean`, 31 declarations, concat-method axiom sweep clean (zero sorryAx, zero native_decide; every instance pure kernel `decide`), statement-fidelity note `docs/lean/distance-set-certificates-audit-2026-12-16.md`; with it, eleven libraries are fully axiom-clean. See [Station: Distance Sets](Station-Distance-Sets) and [Formalization: DistanceSetCertificates](Formalization-DistanceSetCertificates).

Two structural findings worth knowing before consuming these libraries: four of them (RiemannHypothesis, VPvsVNP, NumberTheoryRSA, ConcreteGroups) use the `module` keyword, and their constants are not visible via classic `import` from outside — importing them currently exposes nothing usable. And the audit's repair queue (PvsNP G3, SimpleTMToFinTM2 spec completion — the PositionalCompress aux-lemma item discharged Dec 2026) is where the next formalization work lands.

## References

- `docs/lean/audit-2026-12-15.md` — the audit record: methodology, per-library axiom tables, fidelity findings
- Formalization pages linked from [Home](Home) for the four Lean-backed libraries
- Lean 4 documentation on `#print axioms` and the standard axiom set