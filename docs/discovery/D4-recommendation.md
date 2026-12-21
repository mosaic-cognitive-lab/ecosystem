# D4 — Recommendation (not an accepted decision)

**Status:** Proposed / Discovery. Confidence stated explicitly. Owner decision pending at Gate 3.

## 1. Recommendation

Adopt **Alternative B (TAR-centered modular runtime) as the foundation, extended by Alternative C (hierarchical edge/gateway cognition)** — as a *conceptual direction*, not an implementation authorization. Reject A as primary direction; keep D as a later optional extension once the safe-bounded action set exists.

**Confidence:** moderate-high for B+C as a fit with existing code and ADRs; low for any specific TWM/TRM placement until Q4/Q6/Q7 are resolved. This is a recommendation, not a decision. `[REC]`

## 2. Rationale

1. **Already built:** TCK/TGM/TMR/ControlPlane and rule-based TRS exist and are tested (D2/M1/M2, ADR-020/021). `[FACT-IMPL]` `[ADR]` Our recommendation is to preserve this validated work rather than discard it. R19 is an **external research source** (Azure Well-Architected reliability principles), not an accepted MOSAIC decision; it supports a *research-based* preference for a lean critical path and adding components only when they help. `[RESEARCH]` `[REC]` No MOSAIC ADR adopts R19 as a formal rule. See D9 Q8 for owner confirmation.
2. **Terminology follows responsibility:** TRS stays a bounded local reflex (rules at A, optional TinyML at B); TCK stays control plane; TWM and TRM are **capabilities/services** at gateway/server tiers until evidence supports otherwise. Four names need not become four subsystems.
3. **Resource reality:** C3 keeps deterministic control + event-driven sensing; local TinyML is conditional and vendor-benchmark-bound; no on-device training (D6/S1/S9/S10). Heavy prediction (JEPA-family) and reasoning (LLM-family) are large pretrained/offline-trained phenomena (D1/R1–R5/R13/R14) — place them where memory and power exist.
4. **Offline/degraded behavior:** the target design is for local nodes to retain a defined safe-bounded behavior when gateway services are unavailable `[REC]`, but this topology-wide guarantee is currently unverified `[HYP]`. Existing MOSAIC evidence supports only a bounded local TRS reflex path on the named ESP32-C3 physical board and a local deterministic `ControlPlane::route()` path without a gateway `[FACT-IMPL]` (D5a). It does **not** establish that a general gateway/broker failure degrades the distributed topology to local-only, nor that broker buffering works in MOSAIC. R17–R19 are external research guidance `[RESEARCH]`; D5a H1–H5 remain unverified hypotheses.
5. **Coordination ≠ cognition:** routing/brokering is plumbing (R17/R18/R19); keep it out of cognitive capability state.

## 3. Rejected alternatives and why

| Alternative | Reason not selected |
|---|---|
| A — centralized coordinator | Makes gateway a required critical path and SPOF; conflicts with ADR-012 profile A autonomy and the brief's guiding principle |
| D — hybrid as starting point | Needs timeout/idempotency/authority contracts and a defined safe-bounded set first (D9 Q5/Q7); adopt later as extension of C |
| "Four subsystems by name" | No source or implementation evidence that four separate owners are needed (D1/D2); would inflate architecture and duplicate control |
| "Tiny JEPA/TRM on C3" | Sources show large pretrained models; vendor TinyML is one small model with no training on device (D1/D6); no MOSAIC measurement supports this |

## 4. Assumptions the recommendation rests on

- ADR-012/016/017/020/021 remain accepted; no owner decision reopens them.
- `tar-control` remains `no_std`, zero-heap, fixed-capacity.
- "Capability" means an invoked responsibility with its own state, not necessarily a crate or service process.
- Vendor numbers in D6 are indicative of order of magnitude, not MOSAIC measurements.

## 5. What would change the recommendation

- Evidence that a compact predictive model fits profile B with acceptable latency (Q6) → may move TWM toward B.
- Owner decision that TCK should become a kernel (Q3) → would revise the B foundation.
- Measurement showing gateway is always available and authoritative (contradicting R17/R19) → could favor A/C-centralization.
- Any accepted ADR conflict with D7 candidates → revisit at Gate 3.

## 6. Explicit non-decisions

This recommendation does **not**:
- accept any ADR candidate in D7;
- declare a milestone or modify ROADMAP.md;
- authorize code, APIs, firmware, protocols, or implementation branches;
- claim hardware verification beyond Phase 3B's named ESP32-C3 evidence.
