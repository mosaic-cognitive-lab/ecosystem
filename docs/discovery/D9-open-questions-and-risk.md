# D9 — Open Questions and Risk Register

**Status:** Proposed / Discovery. Items below are unresolved by design; they are not decisions.

## 1. Open questions (owner/reviewer input needed)

| ID | Question | Why it matters | Blocking? |
|---|---|---|---|
| Q1 | Is D8 (staged roadmap proposal) correctly interpreted as the missing deliverable? | Brief jumps D7→D9; D8 filled in this package as Proposed only. | No — documented assumption |
| Q2 | Is "ChatGPT" cross-check role required, and by whom? Brief §4 lists it; no such agent is configured in this session. | Gate 2 independent review completeness. | Yes for Gate 2 closure |
| Q3 | Should TCK remain a control-plane capability of TAR, or be redefined as a cognitive kernel? | Determines whether TCK stays inside `tar-control` or becomes a subsystem. | Yes for D4 |
| Q4 | Do TWM and TRM need to exist as distinct owners, or are they capabilities at C/D? | Prevents four names forcing four subsystems. | Yes for D4 |
| Q5 | What is the exact safe-bounded action set a node can complete offline? | Required for degraded-mode correctness. | Yes for D5/D6 |
| Q6 | Is any predictive model feasible at profile B (ESP32-S3 + PSRAM)? | Determines local vs gateway placement. | No — needs measurement |
| Q7 | Where does shared context live in a hybrid topology, and who owns writes? | State ownership invariant. | Yes for D3 |
| Q8 | Do existing ADR-012/016/017/020/021 constraints conflict with any topology? | Preserve accepted decisions unless owner reopens them. | Yes for D7 |

## 2. Risk register

| ID | Risk | Evidence level | Mitigation / validation need |
|---|---|---|---|
| R1 | Four component names drive four subsystems without responsibility evidence | `[HYP]` | D2/D4 must justify merges or removals from responsibilities |
| R2 | Coordination node becomes a single point of failure | `[HYP]` | D3 must show offline/degraded behavior per topology |
| R3 | Emulator or reference model results presented as hardware capability | `[ADR]` ADR-019 | Label evidence tiers; do not reuse Phase 3B hardware claim |
| R4 | Resource estimates on MCU based on assumptions | `[HYP]` | D6 must use sourced numbers or label estimates; list unknowns |
| R5 | TCK overlap with `ControlPlane::route` leads to duplicate control logic | `[FACT-IMPL]` + `[HYP]` | D2 boundary table; D4 must state single owner |
| R6 | TRS name expanded beyond rules into model inference without evidence | `[FACT-IMPL]` | Distinguish current rule engine from planned TinyML capability |
| R7 | ADR candidates mistaken for accepted decisions | `[ADR]` | All D7 entries marked Proposed; no roadmap change |
| R8 | Stale or unsourced terminology from legacy `.docx`/images overrides primary evidence | `[HYP]` | ARCHITECTURE.md reconciliations cited; primary sources preferred |

## 3. Validation needs for later (not performed here)

- Target build evidence for any future capability that touches `no_std` code — **not** performed in this discovery.
- Physical measurement of latency/RAM for prediction or reasoning on named hardware — **not** performed.
- Independent review of this package (Copilot) and owner decision — pending.

## 4. Hard boundary reminder

Discovery does not authorize production code, APIs, firmware, protocols, milestone declaration, or roadmap edits. Any such work requires a new explicit owner authorization after Gate 3.
