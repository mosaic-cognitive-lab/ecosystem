# MOSAIC — Phase 3C: Baseline and Gap Analysis

**Status:** Stage 0 deliverable — Gate 0 accepted; submitted for independent review
**Guidance:** [PHASE-3C-TGM-PRODUCTION.md](PHASE-3C-TGM-PRODUCTION.md) (commit `4718b984d7b12c8f2f6b2cc562be460970961ad5`)
**Analysis date:** 2026-12-21
**Implementation owner acceptance:** Gate 0 accepted 2026-12-21; submission: [ecosystem PR #1](https://github.com/mosaic-cognitive-lab/ecosystem/pull/1)

## Provenance (EBR)

| Item | Value |
|---|---|
| Repo | `mosaic-cognitive-lab/tar-runtime` |
| Branch | `main` |
| Commit analyzed | `161746610c0d098b3f56bc5e5f68e10896af80ff` |
| Working tree | clean (`git status --short` empty) |
| Toolchain | rustc/cargo 1.100.1; target `riscv32imc-unknown-none-elf` installed |
| Host | Windows (PowerShell) |
| ADR-021 | `mosaic-cognitive-lab/ecosystem`, branch `fase-3b-tgm-design`, commit `a18ba49d369d151365a7a55f9173f8d0304db1f1`, Status **Accepted** |
| Phase 3B spec | `tar-runtime` branch **`main`**, file `crates/tar-control/PHASE-3B-SPEC.md` |
| Phase 3B report | `tar-runtime` branch `fase-3b-tgm-design`, `PHASE-3B-EXPERIMENT-REPORT.md` at `3d374e9515574848f3c2cf9803e1167a8fe69147` |

## Commands run and actual results

| Command | Result |
|---|---|
| `cargo test --workspace` | exit 0; **61 passed, 0 failed** (19 suites), 0 doc tests |
| `cargo check --workspace` | exit 0; Finished |
| `cargo check -p tar-control --target riscv32imc-unknown-none-elf` | exit 0; Finished |
| `cargo fmt -p tar-control -- --check` | exit 0 |
| `cargo clippy -p tar-control --all-targets -- -D warnings` | **exit 101** — fails in `tar-core/src/in_memory.rs:199` (`clippy::unnecessary_map_or`, `map_or` can be simplified); `tar-core` is out of scope for Phase 3C and this is a pre-existing baseline finding, not a Phase 3C regression |
| `git status --short` (tar-runtime) | clean |

## Production TGM code inspection

File: `crates/tar-control/src/tgm.rs` (201 lines). API: `GoalId`, `GoalState {Pending, Active, Done, Failed}`, `GoalRecord`, `GoalManager<const MAX_GOALS>` with `new`, `create_goal`, `add_subgoal`, `get`, `set_priority`, `start`, `set_progress`, `complete`, `fail`, `next_ready`, plus private `insert`, `slot_mut`, `has_active_child`. `#![no_std]`, fixed-capacity array, no heap.

Callers: only `tar-control` crate source and tests reference `GoalManager` (no external consumer in the workspace). No retry/cancel/recovery API exists.

### Contract-by-contract gap table (ADR-021 A2+B1+C1+D1+E1)

| # | Required behavior | Current production code | Gap? |
|---|---|---|---|
| 1 | `fail(parent)` changes only parent, no descendant mutation | `fail()` at line 139 gets one `slot_mut(id)` and writes only that record | **None** |
| 2 | Child below `Failed` parent keeps state, continues lifecycle | `start()`/`complete()`/`set_progress()` check only the target record and `has_active_child()`; parent state is never read | **None** |
| 3 | `Failed` terminal and immutable | `is_terminal()` covers `Done|Failed`; all mutators reject terminal | **None** |
| 4 | Terminal mutation rejected via existing error convention | `TarError::InvalidInput` used consistently | **None** |
| 5 | No retry/cancel/recovery API added | No such methods exist | **None** |
| 6 | Parent state does not block child `start`/`complete`/`next_ready` | No parent-state check anywhere in those methods | **None** |
| 7 | `complete(parent)` requires all direct children terminal; Done and Failed both count | `has_active_child()` uses `!goal.state.is_terminal()`; both Done and Failed are terminal | **None** |
| 8 | `add_subgoal` requires existing non-terminal parent | `add_subgoal()` checks `get(parent)` and `is_terminal()` | **None** |
| 9 | `next_ready` deterministic: eligibility + priority desc + smallest GoalId | Implemented exactly at lines 150–168 | **None** |
| — | Progress `0..=100`; `Done ⇒ progress == 100` | `set_progress` rejects >100; `complete` sets 100 | **None** |
| — | Acyclic parent-child by construction | `next_id` monotonically increasing; `add_subgoal` attaches to existing lower id | **None** |
| — | Fixed capacity, bounded ops | `[Option<GoalRecord>; MAX_GOALS]`, `CapacityExceeded` | **None** |

**Baseline conclusion:** the production TGM implementation already conforms to the accepted ADR-021 contract. **No production code change is required in Stage 1.** The Phase 3B tests lived only in an isolated experiment branch; the gap is in *permanent production test coverage*, not in behavior.

## Gaps to address in later stages

1. **G-01 (Stage 2, required):** permanent conformance tests against production `tar-control` on `main` covering the 10 cases in guidance §5 Stage 2 — especially parent failure preserving Pending/Active/Done/Failed children, child lifecycle after failed parent, terminal immutability, parent completion with failed children, nested descendant independence, and `next_ready` tie-break after ancestor failure. No equivalent tests exist in `crates/tar-control/tests/tgm.rs` (7 tests) or `properties.rs` (3 tests).
2. **G-02 (documentation, ecosystem):** the Phase 3C guidance links the Phase 3B spec to branch `fase-3b-tgm-design`, but `PHASE-3B-SPEC.md` does not exist on that branch (`git cat-file -e` exit 128); the canonical file is on `tar-runtime/main`. The link should be corrected to `https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-control/PHASE-3B-SPEC.md`. Similarly the experiment report link should use the latest experiment-branch commit `3d374e9` rather than the earlier revision.
3. **G-03 (Stage 3, informational):** `cargo clippy -D warnings` fails on a pre-existing `tar-core` lint; out of scope for TGM. Record disposition; do not modify `tar-core` without separate approval.
4. **G-04 (Stage 4):** independent review is still required; no second model/judge is configured. Status must remain honest — self-review is not independent review.
5. **G-05 (Stage 5):** roadmap/status/closure records for Phase 3C must be added after acceptance; Phase 3B closure itself is not yet recorded in a milestone file.

## Gate 0 disposition

Gate 0 accepted by the implementation owner on 2026-12-21. Execution:

- Stage 1: skipped by owner decision — no production diff needed (no code change).
- Stage 2: add permanent production conformance tests (test-first).
- Stage 3: rerun validation on the resulting source revision.
- Stage 4: arrange independent review; do not label self-review as independent.
- Stage 5: EBR evidence + closure record + docs synchronization.

No production code has been edited in Stage 0.
