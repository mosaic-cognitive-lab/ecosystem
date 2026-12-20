# MOSAIC — Phase 3C Closure Record

**Status:** ACCEPTED / CLOSED (2026-12-21)
**Milestone:** Phase 3C — TGM Production Implementation
**Owner acceptance:** formal, 2026-12-21
**Independent review verdict:** READY WITH MINOR FINDINGS; MF-01 and MF-02 verified closed at tar-runtime `82cf62a91139459b83f98090b057dde3e35c5b38`
**Predecessor:** Phase 3B — TGM failure and recovery semantics (ADR-021 Accepted)

## 1. Outcome

Phase 3C transferred the accepted ADR-021 contract (A2+B1+C1+D1+E1) into permanent production conformance tests. The production implementation was already conformant at baseline, so Stage 1 was skipped by owner decision: **no production diff, no `tar-core` changes, no refactor**. The deliverable is the permanent test suite and its EBR evidence.

Scope limits honored: no TRS/TWM/TRM/TCK redesign, no retry/cancel/recovery, no new persistence or networking work, no broad ESP32 qualification.

## 2. Final merge provenance (EBR)

| Repo | PR | Squash-merge commit | Branch merged | Head at review |
|---|---|---|---|---|
| `mosaic-cognitive-lab/tar-runtime` | [#1](https://github.com/mosaic-cognitive-lab/tar-runtime/pull/1) | `88876611ea7212e21bcbdaf71c5f0459f37f05e5` | `phase-3c-tgm-conformance` → `main` | `82cf62a91139459b83f98090b057dde3e35c5b38` |
| `mosaic-cognitive-lab/ecosystem` | [#1](https://github.com/mosaic-cognitive-lab/ecosystem/pull/1) | `caa6daf3127c847e5676ec6b7c382b3595bc7540` | `phase-3c-local` → `main` | `16ca16ef4b69e8e23f212333a8c1d361522fdc12` |

Both PRs state MERGED. `main` on each remote equals the squash-merge SHA above.

Key commits inside tar-runtime PR: `a377b4e` (8 conformance tests), `2299049` (evidence), `d6856e5` (branch provenance fix), `82cf62a` (MF-01 + MF-02 closure).
Key commits inside ecosystem PR: `96f3360` (Stage 0 gap analysis), `daf7c7d` (spec link fix), `16ca16e` (Gate 0 status).

Toolchain: rustc/cargo 1.100.1; target `riscv32imc-unknown-none-elf`; Windows host.

## 3. Deliverables

- `tar-runtime/crates/tar-control/tests/tgm_conformance.rs` — 9 permanent tests calling production `tar_control::tgm` API only.
- `tar-runtime/crates/tar-control/PHASE-3C-CONFORMANCE-EVIDENCE.md` — EBR provenance, commands, results, limitations, minor-finding disposition.
- `ecosystem/docs/PHASE-3C-BASELINE-GAP.md` — Stage 0 baseline and gap analysis.
- `ecosystem/docs/PHASE-3C-TGM-PRODUCTION.md` — guidance; Phase 3B spec link corrected to `tar-runtime/main`.
- This closure record; ROADMAP and README synchronized.

## 4. Validation evidence (final revision `82cf62a`)

| Command | Actual result |
|---|---|
| `cargo test -p tar-control --test tgm_conformance add_subgoal_rejects_done_parent` | exit 0; 1 passed, 0 failed (8 filtered) |
| `cargo test -p tar-control --test tgm_conformance` | exit 0; **9 passed, 0 failed** |
| `cargo test --workspace` | exit 0; **70 passed, 0 failed** (61 baseline + 9 conformance), 20 suites, 0 doc tests |
| `cargo check --workspace` | exit 0 |
| `cargo check -p tar-control --target riscv32imc-unknown-none-elf` | exit 0 |
| `rustfmt --edition 2021 --check crates/tar-control/tests/tgm_conformance.rs` | exit 0 |

Baseline at `1617466`: 61 tests, check workspace and RISC-V target exit 0.
Out-of-scope pre-existing finding: `cargo clippy -p tar-control --all-targets -- -D warnings` exit 101 on `tar-core/src/in_memory.rs:199` (`unnecessary_map_or`); `tar-core` unchanged.

**Evidence levels:** host verified and target build verified. Emulator and physical hardware were **not re-run** in Phase 3C; Phase 3B hardware evidence remains valid only for the named ESP32-C3 board and is not reused as new Phase 3C evidence. Owner accepted this as a documented evidence limitation with no expanded hardware claim.

## 5. Independent review disposition

Verdict **READY WITH MINOR FINDINGS**, no Blocker or Major finding:

1. **MF-01** — add permanent test for `add_subgoal()` rejecting a `Done` parent with `TarError::InvalidInput`. **Closed** by `add_subgoal_rejects_done_parent`; targeted test PASS. Production code unchanged.
2. **MF-02** — evidence must reference the published ecosystem gap-analysis PR/commit, not claim it is local/unpushed. **Closed** by updating the Gap analysis provenance row to ecosystem PR #1 / head `16ca16e` (introduced `96f3360`).

Hy4 was the implementer and did not act as independent reviewer. Owner asked Copilot to verify closure of MF-01 and MF-02 only; owner confirmed both verified closed at `82cf62a`.

## 6. Acceptance criteria audit

AC-01–AC-09: met by the unchanged conformant production code and 9 permanent tests.
AC-10–AC-11: met (70 workspace tests, check workspace, RISC-V target).
AC-12: met (no API, dependency, or architecture change; `tar-core` untouched).
AC-13: met (verdict ready; no Blocker/Major; Minor findings closed).
AC-14: met (EBR record bound to exact SHAs and commands).
AC-15: met by this closure record plus ROADMAP/README synchronization.

## 7. Next milestone

Intentionally undecided. Cognitive architecture discovery for TRS/TWM/TRM/TCK requires a separate brief, requirements, and architecture decisions; it is not an implied continuation of Phase 3C.
