# MOSAIC Architecture Discovery Package — TRS / TWM / TRM / TCK

**Status:** Proposed / Discovery. No implementation authorization, no accepted architecture decision, no new milestone.
**Brief:** [ARCHITECTURE-DISCOVERY-BRIEF-TRS-TWM-TRM-TCK.md](../ARCHITECTURE-DISCOVERY-BRIEF-TRS-TWM-TRM-TCK.md) (PR #4, branch `discovery/trs-twm-trm-tck-brief`).
**Primary researcher:** Hy4. Independent architecture review: Copilot (pending). Cross-check: ChatGPT (role not configured — see D9 Q2). Final decision: architecture owner.

## Index

| Deliverable | File | State |
|---|---|---|
| D1 — Architecture landscape & sources | [D1-landscape.md](D1-landscape.md) | written from external sources |
| D2 — Responsibility matrix | [D2-responsibility-matrix.md](D2-responsibility-matrix.md) | written from baseline audit |
| D3 — Topology alternatives | [D3-topology-alternatives.md](D3-topology-alternatives.md) | written (4 alternatives) |
| D4 — Recommendation | [D4-recommendation.md](D4-recommendation.md) | written (B+C, confidence stated) |
| D5 — Conceptual contracts | [D5-conceptual-contracts.md](D5-conceptual-contracts.md) | written from baseline audit |
| D6 — Deployment matrix | [D6-deployment-matrix.md](D6-deployment-matrix.md) | written from vendor sources |
| D7 — ADR candidates (all Proposed) | [D7-adr-candidates.md](D7-adr-candidates.md) | written (7 candidates) |
| D8 — Staged roadmap proposal | [D8-staged-roadmap-proposal.md](D8-staged-roadmap-proposal.md) | written (fills brief gap D7→D9) |
| D9 — Open questions & risks | [D9-open-questions-and-risk.md](D9-open-questions-and-risk.md) | written from baseline audit |
| Source register | [SOURCES.md](SOURCES.md) | written (S1–S12, R1–R20, M1–M5) |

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
- Gate 2 (independent review): pending Copilot.
- Gate 3 (owner decision): pending.

No milestone or implementation is authorized by this package.
