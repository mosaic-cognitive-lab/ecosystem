# D5a — Offline Autonomy Evidence (cross-check CC-H01)

**Status:** Proposed / Discovery. No new claim beyond existing MOSAIC evidence; no new hardware/emulator run performed here.
**Purpose:** show what MOSAIC has *actually verified* about bounded local autonomy without a gateway, and mark clearly what remains a hypothesis.

## 1. Verified facts from Phase 3B/3C

| Fact | Source (exact) | Evidence level | What it supports |
|---|---|---|---|
| TRS reflex runs entirely from local synthetic samples with no network dependency; produced 2 TCMP alert frames and `final_state=Alerted` on the physical ESP32-C3 board (COM3), with no gateway in the loop | `tar-runtime/crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-com3.txt` @ `b647a32` | **Physical hardware verified** (named board, commit-bound, UART trace) | Bounded local reaction works without gateway |
| `SleepUntil` → `DeepSleep` arming with RTC marker `0x54415245` and `wake_at_utc_ms=1700000002000`; RTC-wake branch directly verified by post-wake UART heartbeats 1/25–25/25 on the same board | `tar-runtime/crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-wake-uart.txt` @ `1617466` | **Physical hardware verified** | Local state survives and resumes across deep sleep without a coordinator |
| TGM `fail(parent)` does not mutate descendants; child lifecycle independent of parent state; `Failed` terminal; no retry/cancel/recovery (ADR-021 A2+B1+C1+D1+E1) | ADR-021 @ `a18ba49` (Accepted); `tar-control/tests/tgm_conformance.rs` 9 tests @ `82cf62a` | **Host verified** + **Accepted ADR** | Local goal-state decisions remain correct when no external coordinator exists |
| `ControlPlane::route` is a local, deterministic function over policy + module registry + goals + model catalog; no network call in the routing path | `tar-control/src/plane.rs` @ `8887661`, D2/M1 | **Host verified** (`[FACT-IMPL]`) | Local control decisions do not require gateway availability |
| Workspace: 70 tests passing (61 baseline + 9 Phase 3C conformance), RISC-V target check exit 0 | `ecosystem/docs/PHASE-3C-CLOSURE.md`, `PHASE-3C-CONFORMANCE-EVIDENCE.md` | **Host verified** + **Target build verified** | No regression in the local control/reflex core |

## 2. What this does and does not prove

**Supports (fact):** a bounded local control-and-reflex loop in MOSAIC operates without any gateway. The physical-board evidence is ESP32-C3-specific; no other board is claimed. `[FACT-IMPL]` + physical hardware verified.

**Does not prove:** a *general* degraded-mode contract for a distributed topology — e.g. what happens when a gateway drops mid-delegation, how stale/duplicate results are rejected, or how authority is resolved across nodes. Those mechanisms are not implemented and not measured in MOSAIC. `[HYP]`

## 3. Hypothesis status (explicitly unverified)

| H | Statement | Why it is a hypothesis |
|---|---|---|
| H1 | A node continues safe bounded operation when a gateway is unavailable | No multi-node disconnect test exists; local-only reflex is proven, but "safe bounded set" is not formally defined or measured across tiers |
| H2 | Delegation timeout + stale-result rejection | Protocol/contract not defined; D5 invariants are candidates, not implemented |
| H3 | Duplicate requests do not cause duplicate effects | No idempotency key or end-to-end test exists |
| H4 | Authority/ownership conflicts are avoided in hybrid topology | Not implemented; D9 Q7 open |
| H5 | Broker buffering preserves messages during offline periods | R18 is external guidance; MOSAIC has no broker integration or measurement |

External sources R17/R18/R19 discuss gateway SPOF, broker buffering, and graceful degradation as **research guidance**, not MOSAIC behavior. `[RESEARCH]`

## 4. Decision need for Gate 3

Owner must decide whether H1–H5 should become acceptance criteria for a future, separately authorized end-to-end milestone. This document does not declare such a milestone and does not authorize implementation.

Evidence discipline (ADR-019): host / target build / emulator / physical hardware labels stay distinct. Phase 3B hardware evidence is not reused as new Phase 3C or discovery measurement.
