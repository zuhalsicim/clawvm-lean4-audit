# clawvm-lean4-audit

<p>
  <a href="https://github.com/zuhalsicim/clawvm-lean4-audit/actions/workflows/ci.yml"><img src="https://github.com/zuhalsicim/clawvm-lean4-audit/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/mpi-dsg/clawvm/pull/1"><img src="https://img.shields.io/badge/Upstream%20PR-mpi--dsg%2Fclawvm%231-0f766e.svg?logo=github" alt="mpi-dsg/clawvm#1"></a>
  <a href="lean-toolchain"><img src="https://img.shields.io/badge/Lean-4.36.0-1B6B73.svg" alt="Lean 4.36.0"></a>
  <a href="ClawVMVerify/AxiomsCheck.lean"><img src="https://img.shields.io/badge/sorry-0-1B6B73.svg" alt="0 sorry"></a>
  <a href="https://zuhalsicimkaradavut.com"><img src="https://img.shields.io/badge/Author-zuhalsicimkaradavut.com-2C3E50.svg" alt="zuhalsicimkaradavut.com"></a>
</p>

<p align="center">
  <img src="assets/overview.svg" alt="clawvm-lean4-audit overview diagram" width="100%">
</p>

> **Quick Run:** `lake build && lake env lean ClawVMVerify/AxiomsCheck.lean` (10 constructive Lean 4 theorems backing [`mpi-dsg/clawvm#1`](https://github.com/mpi-dsg/clawvm/pull/1) + 2,400 differential stress trials in `audit_results.json`)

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

## Related Verification & Scientific Computing Suites

- **Formal Verification (Lean 4 & Safe Rust):** [prob-consistency-guard](https://github.com/zuhalsicim/prob-consistency-guard) · [sql-rewrite-scorecard](https://github.com/zuhalsicim/sql-rewrite-scorecard) ([Interactive SQL 3VL Lab](https://zuhalsicimkaradavut.com/sql-null/)) · [clawvm-lean4-audit](https://github.com/zuhalsicim/clawvm-lean4-audit) · [when-tests-pass](https://github.com/zuhalsicim/when-tests-pass) ([Interactive WASM Mysteries](https://zuhalsicimkaradavut.com/when-tests-pass/)) · [Scientia Finita](https://scientia-finita.github.io)
- **Numerical Reliability & Physics Simulation:** [tunnel-taught](https://github.com/zuhalsicim/tunnel-taught) ([WebGPU Wind Tunnel](https://zuhalsicimkaradavut.com/tunnel-taught/)) · [sciml-precision-audit](https://github.com/zuhalsicim/sciml-precision-audit) · [mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils) ([Float32 Microscope](https://zuhalsicimkaradavut.com/float32/)) · [cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate) · [dynamics-release-gate](https://github.com/zuhalsicim/dynamics-release-gate)
- **Inverse Problems, CompBio & Scientific Imaging:** [differentiable-optics](https://github.com/zuhalsicim/differentiable-optics) · [sparse-tomography-lab](https://github.com/zuhalsicim/sparse-tomography-lab) · [inverse-uq-bench](https://github.com/zuhalsicim/inverse-uq-bench) · [geo-med-vision](https://github.com/zuhalsicim/geo-med-vision) · [esm2-precision-audit](https://github.com/zuhalsicim/esm2-precision-audit)
- **Database Security & Production Verification Gates:** [tenant-guard](https://github.com/zuhalsicim/tenant-guard) · [sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp) · [release-gate](https://github.com/zuhalsicim/release-gate) · [resumable-eval](https://github.com/zuhalsicim/resumable-eval) · [how-many-questions](https://github.com/zuhalsicim/how-many-questions)
