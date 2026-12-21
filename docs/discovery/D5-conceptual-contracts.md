# D5 — Conceptual Contracts and Invariants

**Status:** Proposed / Discovery. Conceptual only — no production API, wire format, or firmware protocol is defined here.

This document describes responsibility-level interactions and invariants that any future design would have to satisfy. It does not authorize implementation.

For verified MOSAIC evidence about bounded operation without a gateway, and the explicit boundary between proved local autonomy and unverified degraded-mode contracts, see [D5a-offline-autonomy-evidence.md](D5a-offline-autonomy-evidence.md).

## 1. Control boundary (existing, evidence-backed)

| Interaction | Conceptual contract | Evidence |
|---|---|---|
| Caller → control plane | A request carries agent identity, capability, and a processing hint. The plane returns a decision; it does not execute cognition. | `[FACT-IMPL]` `ControlPlane::route`, `RouteRequest`, `RouteDecision` |
| Policy gate | Authorization is immutable and default-deny; a request without an explicit allow rule is rejected before any routing. | `[FACT-IMPL]` `Policy` |
| Module lifecycle | A module must be in an active state before it can be routed to; registration and lifecycle transitions are explicit. | `[FACT-IMPL]` `ModuleRegistry` |
| Goal lifecycle | Goals are non-terminal or terminal. Failure is local: `fail(parent)` never mutates descendants; child state and eligibility do not depend on parent state. `Failed` is terminal; no retry/cancel/recovery. | `[ADR]` ADR-021 |
| Completion precondition | A parent can complete only when every direct child is terminal; `Done` and `Failed` both count as terminal. | `[FACT-IMPL]` `[ADR]` |
| Deterministic selection | Goal selection is priority-descending then smallest `GoalId`; specialist selection is deterministic under a resource budget. | `[FACT-IMPL]` |

## 2. Cognitive boundary (to be resolved in D4)

These are **questions**, not decisions. Each is stated as an invariant a design must either satisfy or explicitly reject.

| Boundary | Invariant candidate | Open question |
|---|---|---|
| Reflex vs control | Bounded local reaction must remain correct and timely when coordination is unavailable. | Does reflex need to consult any remote state? Current TRS does not. |
| Reflex vs prediction | A predictive capability must not change the local reflex state implicitly; any influence must be explicit. | Is prediction a capability invoked by control, or an input to reflex? |
| Prediction vs reasoning | Reasoning must not silently overwrite predictive state; handoffs must be explicit and bounded. | Are TWM and TRM separate owners or one capability at different tiers? |
| Local vs delegated | A node must be able to complete a safe bounded operation without a gateway; delegation is optional, not required for correctness. | What is the exact safe-bounded set per tier? (D6) |
| Authority vs cognition | The component that routes or schedules a task is not automatically the component that reasons about it. | Should coordination be a module or a property of topology? (D3) |
| State ownership | Each state mutation has exactly one owner; no two components may write the same state implicitly. | Where does shared context live in a hybrid topology? |

## 3. Failure and degraded-mode invariants (cross-cutting)

1. **No hidden mutation:** any change to a goal, module, or capability state must be attributable to an explicit operation. This extends the ADR-021 principle beyond TGM.
2. **Terminal immutability:** a terminal goal or completed module must not be silently revived by routing, prediction, or recovery logic.
3. **Timeout/staleness:** a delegated result that arrives after its deadline must be rejected, not applied. `[HYP]` — requires design decision.
4. **Duplicate requests:** repeated requests must not cause duplicate side effects; idempotency needs a defined key at the boundary. `[HYP]`
5. **Gateway unavailable:** local nodes must continue safe bounded operation; control decisions must degrade deterministically. `[HYP]`
6. **Evidence separation:** emulator results must never be labeled as physical-hardware evidence; tier feasibility claims must carry source/estimate labels. `[ADR]` ADR-019

## 4. Portability boundary

- Must remain portable to `no_std`/MCU: policy evaluation, module registry, goal management, bounded reflex, deterministic selection, event/timer primitives. `[FACT-IMPL]`
- May be gateway/host-only: long-horizon prediction, heavy reasoning, persistent vector/matrix memory, SQL/WAL, dashboard, external LLM/ provider adapters. `[ADR]` ADR-012 + `[HYP]`
- Unknown: whether a compact predictive model can fit at profile B with PSRAM. Evidence needed from D1/D6; do not assume.

## 5. Non-definitions (explicit)

This document intentionally does **not** define:
- Rust traits or structs;
- function signatures or error enums;
- message schemas, TCMP extension frames, or MQTT topics;
- deployment manifest formats;
- ADR text — those are D7 and remain **Proposed** until owner acceptance.
