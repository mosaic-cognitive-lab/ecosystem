# MOSAIC Architecture Discovery Package — TRS / TWM / TRM / TCK

**Status:** Proposed / Discovery. No implementation authorization, no accepted architecture decision, no new milestone.
**Brief:** [ARCHITECTURE-DISCOVERY-BRIEF-TRS-TWM-TRM-TCK.md](../ARCHITECTURE-DISCOVERY-BRIEF-TRS-TWM-TRM-TCK.md) (PR #4, branch `discovery/trs-twm-trm-tck-brief`).
**Primary researcher:** Hy4. Independent architecture review: Copilot (pending). Cross-check: ChatGPT (role not configured — see D9 Q2). Final decision: architecture owner.

## Executive Summary (30-second read)

- **Context:** Hy4 researched whether TRS/TWM/TRM/TCK need to become four subsystems. Baseline audit found TCK/TGM/TMR/ControlPlane and rule-based TRS already exist; TWM/TRM do not. This is discovery only — no code, ADR, roadmap, or milestone changed.
- **Four key findings:** (1) responsibilities, not names, should drive boundaries — four names need not mean four subsystems; (2) recommendation is TAR-centered runtime + hierarchical gateway, with heavy prediction/reasoning placed at gateway/server, confidence moderate-high for the direction and low for specific TWM/TRM placement; (3) bounded local autonomy is **verified** on ESP32-C3 (Phase 3B hardware + Phase 3C host/target tests), while general degraded-mode contracts remain **hypotheses** (D5a); (4) all D7 ADR candidates and D8 roadmap proposal are **Proposed**, never accepted.
- **Unresolved risks for Gate 3:** Q2 ChatGPT cross-check role unconfigured; Q3 TCK kernel-vs-control-plane; Q4/Q6 TWM/TRM placement and profile-B predictive feasibility; Q5/Q7 safe-bounded set and shared-context ownership; Q8 ADR conflict check. Web-search 402 during research limited source discovery breadth; vendor benchmarks are single-author (D1/D6/SOURCES).
- **Decision needed from owner at Gate 3:** accept, reject, or defer the B+C direction; decide whether TCK stays control plane; decide whether TWM/TRM are capabilities/services rather than subsystems; authorize (or not) a separate brief before any implementation milestone.
- **Cross-check CC-01→CC-04 (2026-12-21):** offline-autonomy evidence added as D5a; R19 attribution corrected to research-based recommendation; V-JEPA Policy parameter ambiguity removed; this summary added. All remain Proposed/Discovery. See `CROSSCHECK-DISPOSITION.md`.

## Index

| Deliverable | File | State |
|---|---|---|
| D1 — Architecture landscape & sources | [D1-landscape.md](D1-landscape.md) | written from external sources |
| D2 — Responsibility matrix | [D2-responsibility-matrix.md](D2-responsibility-matrix.md) | written from baseline audit |
| D3 — Topology alternatives | [D3-topology-alternatives.md](D3-topology-alternatives.md) | written (4 alternatives) |
| D4 — Recommendation | [D4-recommendation.md](D4-recommendation.md) | written (B+C, confidence stated) |
| D5 — Conceptual contracts | [D5-conceptual-contracts.md](D5-conceptual-contracts.md) | written from baseline audit |
| D5a — Offline autonomy evidence | [D5a-offline-autonomy-evidence.md](D5a-offline-autonomy-evidence.md) | added per CC-H01: verified local autonomy vs HYP degraded-mode contracts |
| D6 — Deployment matrix | [D6-deployment-matrix.md](D6-deployment-matrix.md) | written from vendor sources |
| D7 — ADR candidates (all Proposed) | [D7-adr-candidates.md](D7-adr-candidates.md) | written (7 candidates) |
| D8 — Staged roadmap proposal | [D8-staged-roadmap-proposal.md](D8-staged-roadmap-proposal.md) | written (fills brief gap D7→D9) |
| D9 — Open questions & risks | [D9-open-questions-and-risk.md](D9-open-questions-and-risk.md) | written from baseline audit |
| Source register | [SOURCES.md](SOURCES.md) | written (S1–S12, R1–R20, M1–M5) |
| Cross-check disposition | [CROSSCHECK-DISPOSITION.md](CROSSCHECK-DISPOSITION.md) | CC-H01/M02/M03/M04 closed |
| Gate 3 decision | [GATE-3-DECISION.md](GATE-3-DECISION.md) | recorded 2026-12-21; no implementation authorization |

## Evidence labels used across the package

- `[FACT-IMPL]` — verified from current MOSAIC source at a stated commit.
- `[ADR]` — accepted MOSAIC decision (ADR id given).
- `[RESEARCH]` — claim from a cited external primary source.
- `[EST]` — estimate with stated reasoning.
- `[HYP]` — hypothesis, explicitly unverified.
- `[REC]` — recommendation; not a decision.

Source facts and our interpretation are separated in every section. Emulator results are never labeled as physical-hardware evidence (ADR-019).

## Gate status

- Gate 0 (scope): accepted 2026-12-21 with three scope decisions — fill D8 as Proposed, audit TCK/TRS as existing baseline, note ChatGPT role as unconfigured.
- Gate 1 (research completeness): package D1–D9 + source register written; pending Copilot review. Web search returned HTTP 402 during research; sources fetched directly by URL — recorded as a limitation in D1/SOURCES.
- Gate 2 (independent review): owner reported READY FOR GATE 3 on 2026-12-21; visible GitHub review artifact was the earlier BLOCKED review. Recorded honestly in [GATE-3-DECISION.md](GATE-3-DECISION.md) §1.
- Gate 3 (owner decision): **recorded 2026-12-21** — B accepted as foundation; C accepted as development direction; TWM/TRM remain capabilities/services; ADR-C01..C07 proceed to separate ADR processing. See [GATE-3-DECISION.md](GATE-3-DECISION.md). No roadmap/milestone/code change authorized.

No milestone or implementation is authorized by this package.
