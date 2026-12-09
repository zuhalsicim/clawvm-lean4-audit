# clawvm-lean4-audit

Constructive Lean 4.36.0 formalization of the three-phase writeback protocol (`clawvm_runtime/writeback.py`, `clawvm_runtime/engine.py`) and Phase-2 representation selector (`clawvm_runtime/selector.py`) from [`mpi-dsg/clawvm`](https://github.com/mpi-dsg/clawvm) (M. Rafique and L. Bindschaedler, *ClawVM*, EuroMLSys 2026).

All 10 theorems compile in core Lean 4.36.0 with zero external dependencies, zero `sorryAx`, and zero `Classical.choice`.

## Verified Findings and Soundness Theorems

| Finding | Target Module | Counterexample and Soundness Theorems | Differential Trials (`audit_results.json`) |
| :--- | :--- | :--- | ---: |
| 1. Paper Invariant 4 batch TOCTOU stale-version commit | `writeback.py:119-127, 227-260` | `clawvm_inv4_batch_toctou_counterexample`, `commitSafe_preserves_inv4`, `commitBatchSafe_preserves_inv4` | 1,000 / 1,000 fail -> 0 / 1,000 patched |
| 2. Paper Invariant 5 unpropagated hard-pinned pages in `ClawVMEngine` | `engine.py:48, 57-62` | `clawvm_inv5_dead_in_engine_counterexample`, `validateEntry_enforces_inv5_when_synced`, `commitSafe_enforces_inv5` | 200 / 200 fail -> 0 / 200 patched |
| 3. Unconditional dirty-bit clearing on rejected lifecycle writebacks | `engine.py:187-196, 217-226` | `clawvm_rejected_dirty_loss_counterexample`, `selective_clear_preserves_rejected_dirty` | 200 / 200 fail -> 0 / 200 patched |
| 4. Phase-2 single-pass sorting drops feasible upgrades on non-convex token profiles | `selector.py:198-235` | `clawvm_selector_drops_feasible_upgrade_counterexample`, `applyFrontierSteps_budget_safe` | 940 / 1,000 drop (1,031 tiers) -> 0 / 1,000 patched |

## Reproduce Locally

Requires Lean 4.36.0 (managed automatically via `elan` and `lean-toolchain`):

```bash
lake build
lake env lean ClawVMVerify/AxiomsCheck.lean
```

Every theorem printed by `ClawVMVerify/AxiomsCheck.lean` depends only on constructive core axioms (`propext`, `Quot.sound`) or no axioms at all.

## Repository Layout

- `ClawVMVerify/Writeback.lean`: Three-phase writeback journal, commit-time optimistic concurrency re-validation, hard-pin propagation, and selective dirty-bit clearing.
- `ClawVMVerify/Selector.lean`: Phase-2 one-pass pre-sorted transition loop vs. frontier-step greedy selector and budget-safety proof.
- `ClawVMVerify/AxiomsCheck.lean`: Axiom audit printing dependencies for all 10 theorems.
- `audit_results.json`: Summary counts from 2,400 differential stress trials against `mpi-dsg/clawvm` (commit head 19 November 2026).

## Author

Zuhal Karadavut ([zuhalsicimkaradavut.com](https://zuhalsicimkaradavut.com), ORCID [0009-0008-0228-3282](https://orcid.org/0009-0008-0228-3282)).
