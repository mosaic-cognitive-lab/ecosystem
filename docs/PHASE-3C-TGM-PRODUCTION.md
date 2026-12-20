# MOSAIC — Phase 3C: TGM Production Implementation

**Status:** Completed / Historical Guidance (closed 2026-12-21)  
**Predecessor:** Phase 3B — TGM Failure and Recovery Semantics  
**Primary implementation repository:** [`mosaic-cognitive-lab/tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime)  
**Documentation repository:** [`mosaic-cognitive-lab/ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem)  
**Implementation constraint:** Rust `#![no_std]`, fixed-capacity, zero-heap design

> This document records the guidance used to execute Phase 3C. The milestone is now accepted and closed; consult [PHASE-3C-CLOSURE.md](PHASE-3C-CLOSURE.md) for final outcomes and evidence.

## 1. Purpose

Phase 3B established and validated the accepted TGM failure semantics, but its six additional tests were an isolated experiment. Phase 3C transfers that accepted contract into the production TGM implementation and adds permanent tests that exercise production code.

The goal is not to add new TGM features. The goal is to make the existing contract real, testable, and trustworthy in production.

## 2. Normative design inputs

Use these as the source of truth:

- [ADR-021 — TGM failure and recovery semantics](https://github.com/mosaic-cognitive-lab/ecosystem/blob/fase-3b-tgm-design/docs/ADR-021-goal-failure-and-recovery.md) — Accepted decision.
- [Phase 3B implementation specification](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-control/PHASE-3B-SPEC.md).
- [Phase 3B experiment report](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/fase-3b-tgm-design/PHASE-3B-EXPERIMENT-REPORT.md).
- [Phase 3B physical ESP32-C3 evidence commit](https://github.com/mosaic-cognitive-lab/tar-runtime/commit/b647a32da111b1566c240de64a13ce6536d18929).

The selected ADR-021 decisions are mandatory:

| Decision | Required behavior |
|---|---|
| A2 | Parent failure does not cascade to descendants. |
| B1 | Each child retains its own lifecycle state. |
| C1 | `Failed` is terminal; no retry operation. |
| D1 | No cancellation operation. |
| E1 | No automatic recovery. |

For A2+B1, child `start`, `complete`, and `next_ready` behavior does not depend on the parent state. A failed parent does not silently block or mutate its descendants.

## 3. Scope

### In scope

1. Inspect the current production TGM implementation and compare it with ADR-021 and the Phase 3B specification.
2. Implement only the missing or incorrect production behavior.
3. Preserve the existing TGM public API unless a change is demonstrably necessary and separately justified.
4. Convert the relevant Phase 3B experiment assertions into permanent tests against production code.
5. Validate existing invariants, deterministic scheduling, target compatibility, and regression behavior.
6. Record implementation and validation evidence under the MOSAIC Evidence-Based Release (EBR) rules.

### Explicitly out of scope

- TRS, TWM, TRM, or TCK cognitive architecture redesign.
- Cognitive routing, reasoning, prediction, or orchestration features.
- TNR/TNM integration.
- Distributed agent coordination or edge-to-Mini-PC execution.
- Retry, cancellation, or automatic recovery.
- New persistence, WAL/flash, MQTT/ESP-NOW, or dashboard work.
- General TAR runtime redesign.
- Broad ESP32 family qualification. Phase 3B's physical hardware evidence is specific to ESP32-C3; other ESP32 variants require their own future target-specific validation when relevant.

Phase 3C is a TGM production-conformance milestone, not a cognitive architecture project.

## 4. Contract to implement

The production implementation must conform to the accepted contract:

1. `fail(parent)` changes only the parent's state; it does not mutate any descendant.
2. A child below a `Failed` parent keeps its own state and can continue its permitted lifecycle.
3. `Failed` is terminal and immutable.
4. Attempts to start, complete, or otherwise mutate a terminal goal are rejected according to the existing API error convention.
5. No retry, cancel, or automatic recovery API is added.
6. Parent state does not implicitly block a child's `start`, `complete`, or eligibility in `next_ready`.
7. `complete(parent)` still requires all direct children to be terminal; `Done` and `Failed` children both count as terminal.
8. `add_subgoal(parent, ...)` remains restricted to an existing non-terminal parent.
9. `next_ready` remains deterministic: eligible non-terminal goals without non-terminal children, priority descending, then smallest `GoalId`.

Preserve the existing invariants:

- Progress is within `0..=100`.
- `Done` implies progress is 100.
- `Done` and `Failed` are terminal.
- Parent-child structure is acyclic by construction.
- Fixed-capacity storage and bounded operations remain intact.

## 5. Execution stages and gates

### Stage 0 — Baseline and gap analysis (no production edits)

- Verify the exact accepted ADR-021 and Phase 3B specification revisions.
- Inspect the current production TGM code, API, tests, crate features, and callers.
- Identify which contract behaviors are already implemented and which are missing.
- Run the existing workspace baseline tests and required checks.
- Record repository, branch, exact commit SHA, toolchain, commands, results, and working-tree state.

**Gate 0:** implementation owner reviews and accepts the gap analysis before production edits begin.

**Deliverable:** baseline and gap-analysis report.

### Stage 1 — Minimal production implementation

- Implement only gaps identified in Stage 0.
- Keep changes within the smallest relevant TGM surface.
- Avoid unrelated formatting or refactoring.
- Do not change `tar-core`, `tar-edge-c3`, or other crates unless a dependency is proven necessary and approved.
- Document any proposed deviation from ADR-021; do not silently reinterpret the contract.

**Gate 1:** production diff is traceable to accepted requirements and contains no unapproved scope expansion.

**Deliverable:** production implementation commit.

### Stage 2 — Permanent production conformance tests

Tests must exercise the production implementation, not a copied model or isolated test-only implementation.

At minimum cover:

1. Parent failure preserves descendants in each relevant state: Pending, Active, Done, and Failed.
2. Pending child can start after parent failure.
3. Active child can complete after parent failure.
4. Failed parent rejects prohibited terminal-state mutations.
5. Done and Failed remain immutable.
6. Parent completion accepts terminal children, including Failed children.
7. Nested descendants remain independent after ancestor failure.
8. `next_ready` priority ordering and GoalId tie-break remain deterministic after ancestor failure.
9. Progress and goal-tree invariants remain valid.
10. Existing TGM behavior and workspace tests have no regression.

Use property-based tests where they add meaningful coverage. Do not inflate test counts by duplicating equivalent cases.

**Gate 2:** all permanent tests pass and demonstrably exercise production code.

**Deliverable:** production conformance test suite and test report.

### Stage 3 — Build, target, and resource validation

Run checks appropriate to the changed code:

- `cargo test --workspace`.
- Relevant crate-level tests and lint/format checks.
- `no_std` compilation.
- RISC-V target checks for affected crates.
- Firmware build only if the changed integration requires it.
- Review fixed-capacity behavior, bounded operations, and dependency changes.

Hardware testing is not automatically required merely because the workspace supports ESP32-C3. If Phase 3C changes only TGM logic with no hardware-specific integration change, document why existing target checks are sufficient. If hardware-relevant behavior changes, define and execute a specific hardware test.

Do not infer ESP32-S3, ESP32-C6, or other board verification from ESP32-C3 evidence.

**Gate 3:** validation results are reproducible and tied to the exact tested source revision.

**Deliverable:** target/build/resource validation report.

### Stage 4 — Independent review

Review the complete production change against:

- ADR-021 and the Phase 3B specification.
- Public API and compatibility.
- Lifecycle and parent-child invariants.
- Permanent test quality and regression risk.
- `no_std`, fixed-capacity, zero-heap constraints.
- EBR completeness and exact commit provenance.

Resolve all Blocker and Major findings. Record the disposition of Minor findings. A self-review must not be described as an independent review.

**Gate 4:** independent reviewer verdict is ready, with no unresolved Blocker or Major findings.

**Deliverable:** review report and readiness verdict.

### Stage 5 — Release and closure

- Freeze the exact production source revision.
- Record commit SHAs for code, tests, and documentation.
- Record toolchain, build configuration, commands, and actual results.
- Link evidence artifacts and review findings.
- Update `tar-runtime` documentation and this ecosystem's roadmap/status/index.
- Create a Phase 3C closure record.

**Gate 5:** all acceptance criteria are met and documentation is synchronized.

**Deliverable:** Phase 3C release evidence and closure record.

## 6. Acceptance criteria

| ID | Criterion |
|---|---|
| AC-01 | Production TGM conforms to accepted ADR-021 decisions A2+B1+C1+D1+E1. |
| AC-02 | Parent failure does not cascade or mutate descendants. |
| AC-03 | Child lifecycle remains independent of parent state as specified. |
| AC-04 | `Failed` is terminal and immutable. |
| AC-05 | No retry, cancellation, or automatic recovery API is introduced. |
| AC-06 | Parent completion and child-creation preconditions remain correct. |
| AC-07 | Deterministic `next_ready` behavior is preserved. |
| AC-08 | Existing progress, terminal-state, and acyclic-tree invariants hold. |
| AC-09 | Permanent tests exercise production TGM and cover the required conformance cases. |
| AC-10 | Workspace tests and relevant quality checks pass. |
| AC-11 | Required `no_std` and RISC-V checks pass for affected crates. |
| AC-12 | No unapproved API, dependency, or architecture changes are introduced. |
| AC-13 | Independent review has no unresolved Blocker or Major findings. |
| AC-14 | EBR evidence is complete and bound to the exact tested source revision. |
| AC-15 | Roadmap, status, and release documentation are synchronized. |

## 7. EBR evidence requirements

Every release claim must identify:

- Repository and exact source commit SHA.
- Branch/ref and working-tree state.
- Rust toolchain and target configuration.
- Exact commands executed.
- Actual pass/fail output, including relevant failures.
- Hardware/emulator identity only when those environments were actually used.
- Evidence artifact paths and reviewer identity/date.

Keep evidence levels distinct:

- **Host verified** — host tests/build passed.
- **Target build verified** — target compilation or firmware build passed.
- **Emulator verified** — behavior was exercised in an emulator.
- **Physical hardware verified** — behavior was exercised on the named physical board.

Evidence is revision-specific. Any source change after validation requires affected evidence to be rerun or explicitly invalidated.

## 8. Repository responsibilities

### `tar-runtime`

- Production TGM implementation.
- Permanent conformance tests.
- Crate/API documentation updates.
- Phase 3C implementation and validation report.
- Relevant evidence artifacts.

### `ecosystem`

- This Phase 3C guidance document.
- Roadmap and agent-entrypoint updates.
- Status and independent-review records.
- Final closure record.

Do not duplicate long specifications across repositories. Link to the normative ADR and Phase 3B artifacts.

## 9. Definition of Done

Phase 3C is complete only when production TGM conforms to ADR-021, permanent tests prove the production behavior, relevant host and target validation passes, independent review approves the result, and the EBR evidence is complete and synchronized.

The next milestone after Phase 3C is intentionally undecided. Cognitive architecture discovery for TRS/TWM/TRM/TCK requires a separate brief, requirements, and architecture decisions. It is not an implied continuation of this implementation milestone.
