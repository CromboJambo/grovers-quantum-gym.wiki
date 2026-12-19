# Formalization: SimpleTMToFinTM2

`lean/SimpleTMToFinTM2.lean` — 81 declarations, zero sorries, dependencies within {propext, Classical.choice, Quot.sound} only. Classic-import library on Lean 4 + pinned Mathlib; built via explicit target (`lake build SimpleTMToFinTM2`). The Turing-machine simulation library underneath the P vs NP work: it proves the windowed-tape `SimpleTM` model simulates inside the stack-based `FinTM2` model — TM2 being the machine class the Cook–Levin verifier speaks. No station metadata is attached (the Turing machines station predates the `StationMeta` convention and cites no Lean artifact), so the discharge updated the proof inventory and spec status without a version bump.

## What It Proves

The simulation theorem family `SimpleTMSim`, three spec-target theorems:

- **`simOneStep`** — one non-accepting SimpleTM step (head in window) is simulated by a bounded FinTM2 execution on the encoded configuration: the TM2 run lands back on the main label carrying the post-step machine state, matching `Config.step`'s output.
- **`simAccepts`** — acceptance transfers forward: if the SimpleTM accepts within n steps, the encoded initial configuration reaches a corresponding FinTM2 configuration through a chain of `TM2.step` transitions (`Relation.ReflTransGen`).
- **`simSoundness`** — the iff: the SimpleTM accepts in some number of steps ↔ there is a halting FinTM2 run from the encoded initial configuration (ReflTransGen chain ending with the head label cleared and the accepting stack marker in place).

The proofs needed two design decisions the spec anticipated:

1. **Generalized head invariant.** The position invariant is disjunctive — `HeadInv c : (windowStart ≤ head ≤ windowStart + len) ∨ (head = windowStart − 1)` — because `Config.step` writes at the old head and then moves, so a post-step head can lie one cell outside the new window. Initialization and preservation are proved; the invariant drives the induction rather than being bypassed with extra assumptions.
2. **Broken configurations handled, not assumed away.** A mirror lemma family (`simOneStep_broken` + geometry/stack lemmas) covers boundary ("broken") configurations instead of excluding them.

## Statement Fidelity

Nothing in the statements or semantics changed at discharge: the three target theorem statements are byte-identical (modulo whitespace) to the spec-era baseline `5b0fc37`, verified by extraction + normalized diff, and the audit's line-level review confirms every removed line was a tactic or `sorry` inside a proof body. Audit record: `docs/lean/simpletm-to-fintm2-discharge-2026-12-17.md`; spec: `docs/lean/simpletm-to-fintm2-proof-spec.md` (status flipped to discharged with the audit).

## Follow-on: two SimpleTM copies diverge at window boundaries

Two `SimpleTM` definitions now live in the repo and they are not the same machine. `lean/PvsNP.lean`'s `Config.step` eagerly expands the tape window to include the new head position after moving (mirroring `src/simple_tm.rs`, the Rust reference model); `lean/SimpleTMToFinTM2.lean`'s resolves out-of-window positions lazily via `tapeAt` and never expands. Observed symbols agree — out-of-window reads blank either way — but window materialization, and thus window-derived quantities like stack encodings at boundary steps, differs. The reconciliation landed as the G4 bridge: definitions namespaced `BridgeTM`, `BridgeInterop.run_equiv` proves the two step semantics observationally equivalent (same state, head, and pointwise tape reads at every step), and acceptance transports across worlds via `G5Plumbing.acceptsInSteps_bridge`. Machines and lemmas do not port between the two files directly — they go through the transport theorem.

## Build

```bash
cd lean && lake build SimpleTMToFinTM2   # explicit target; bare `lake build` has no default target
python3 scripts/lean-audit/axiom-sweep.py  # import method (classic-import library)
```

## Status

✅ Complete (81 declarations, 0 sorries — discharged Dec 2026). Axiom sweep: 81/81 declarations resolved, rc=0, zero unknown identifiers; dependencies within {propext, Classical.choice, Quot.sound}; zero sorryAx, zero native_decide.