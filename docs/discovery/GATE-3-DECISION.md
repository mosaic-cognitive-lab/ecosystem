# Gate 3 — Owner Architecture Decision (2026-12-21)

**Status:** Recorded. Owner decisions below. No roadmap change, no milestone, no implementation authorization.
**Package:** [README.md](README.md) — PR #5, branch `discovery/trs-twm-trm-tck-package`, head at decision `8744352f78c200891491c646459aa4bc3e1f2a71`.

## 1. Gate 2 status as recorded

Owner reported Gate 2 as **READY FOR GATE 3** on 2026-12-21. Evidence discipline note: the visible GitHub review artifact on PR #5 at the time of recording was the 05:08Z **BLOCKED** review (on an earlier head); no newer "READY" review artifact was found via the PR review API. This record stores the owner's stated status and does not claim an independent artifact that was not observed.

## 2. The four decisions

| ID | Question | Owner decision | Consequence |
|---|---|---|---|
| G3-01 | TAR-centered modular runtime (Alternative B) as foundation? | **Accepted** | B is the conceptual foundation. TCK/TGM/TMR/ControlPlane remain in TAR; no code or ADR change is authorized by this decision alone. |
| G3-02 | Hierarchical edge/gateway cognition (Alternative C) as development direction? | **Accepted as direction** | C is the development direction. Offline/degraded behavior remains `[HYP]` (D5a H1–H5) until measured; no claim of verified distributed degradation. |
| G3-03 | TWM and TRM remain capability/service until stronger placement evidence? | **Accepted** | TWM/TRM are not subsystems and no new crate/module is approved. Revisit only with new evidence and a separate decision. |
| G3-04 | Seven ADR candidates (D7) eligible for the next decision stage? | **Accepted — separate process** | ADR-C01..C07 proceed to separate ADR processing (one at a time). None is Accepted until its own owner decision. |

## 3. What this does NOT authorize

- No change to `ROADMAP.md`, no new phase/milestone declaration.
- No production code, API, dependency, firmware, or protocol change.
- No edit to accepted ADRs (ADR-011…ADR-021) or `DESIGN-DECISIONS.md` accepted entries.
- No claim that `[HYP]` items in D5a are facts; they remain hypotheses until validated with EBR evidence.
- No merge of PR #5 into `main` (brief §5 hard boundary).

## 4. Recommended ADR processing order (proposal, not a decision)

| Order | Candidate | Why first / why later |
|---|---|---|
| 1 | ADR-C01 (TCK = control plane) | Settles Q3; directly constrains whether TCK stays in `tar-control` |
| 2 | ADR-C05 (coordination = topology property, not fifth module) | Settles Q7 and prevents a duplicate coordinator |
| 3 | ADR-C03 / C04 (TWM / TRM as capabilities) | Follows G3-03; placement still `[HYP]` pending Q4/Q6 evidence |
| 4 | ADR-C02 (TRS rules + optional TinyML at B) | Depends on Q6 measurement; low urgency now |
| 5 | ADR-C06 (extend ADR-021 explicit-mutation principle) | Cross-cutting; should follow capability-boundary decisions |
| 6 | ADR-C07 (evidence tiers remain binding) | Confirms existing ADR-019 discipline; low risk |

Owner may reorder. Each ADR still requires its own context/options/consequences review and explicit acceptance.

## 5. Remaining open questions after Gate 3

Q2 (ChatGPT cross-check role), Q5 (safe-bounded set), Q6 (profile-B predictive feasibility), Q8 (ADR conflict check) remain open per D9. Gate 3 acceptance of B+C does not close them; they are inputs to the separate ADR process and any future, separately authorized validation.
