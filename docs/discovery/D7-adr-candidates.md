# D7 — ADR Candidates (ALL PROPOSED — none accepted)

**Status:** Proposed / Discovery. These are candidates for a future owner decision. Do not treat any as accepted. Do not copy into `DESIGN-DECISIONS.md` as accepted without explicit owner approval.

## ADR-C01 (Proposed) — TCK remains a control-plane capability, not a cognitive kernel

- **Context:** `tar-control::tck` + `plane` implement immutable policy, module registry, lifecycle, and routing to Fast/Predictive/Deliberative paths; they do not execute cognition. Existing name "Tiny Cognitive Kernel" suggests broader ownership.
- **Options:** (A) keep TCK as control plane inside TAR; (B) elevate TCK to a subsystem owning cognitive execution; (C) rename TCK to control plane and reserve "kernel" for `tar-core`.
- **Consequences:** A preserves ADR-020 and avoids duplicate control logic; B overlaps `ControlPlane::route`; C is clearer but needs doc migration.
- **Recommendation (not decision):** A, with terminology clarification.
- **Unresolved:** Q3 in D9; owner must decide whether terminology change is in scope.

## ADR-C02 (Proposed) — TRS stays a bounded local reflex; TinyML is an optional capability at profile B

- **Context:** `tar-edge-c3::trs` is deterministic rule+hysteresis at A; ARCHITECTURE lists TinyML TRS as planned at B.
- **Options:** (A) rules at A + optional model at B, same responsibility; (B) new unified reflex subsystem with model-first design; (C) remove TRS name and fold into generic runtime rules.
- **Consequences:** A matches ADR-016 evidence and keeps MCU safe-bounded behavior; B risks resource claims without measurement; C loses clear fast-path naming.
- **Recommendation (not decision):** A, with explicit "rules vs model" capability labeling.
- **Unresolved:** Q6; no target measurement for B in this discovery.

## ADR-C03 (Proposed) — TWM as capability/service, placement pending feasibility

- **Context:** No implementation exists. TNR/TNM are reference memory models (ADR-017), not world models. ARCHITECTURE places TWM at C.
- **Options:** (A) gateway-hosted predictive capability invoked through TAR; (B) module inside gateway TAR; (C) distributed across B and C.
- **Consequences:** A keeps MCU simple and avoids premature API; B couples prediction to TAR lifecycle; C needs state synchronization design not yet evidenced.
- **Recommendation (not decision):** A, subject to D1/D6 evidence.
- **Unresolved:** Q4/Q6; cannot accept without review.

## ADR-C04 (Proposed) — TRM as gateway/server reasoning capability, not an MCU module

- **Context:** No implementation. ARCHITECTURE places heavy TRM at C/D; local reflex must not depend on it.
- **Options:** (A) C/D-hosted capability reached by delegation; (B) TAR module at C; (C) local recursive model at B.
- **Consequences:** A preserves offline safe operation; B adds lifecycle coupling; C lacks resource evidence.
- **Recommendation (not decision):** A, with delegation timeout/idempotency contracts from D5.
- **Unresolved:** Q5 (safe-bounded set), Q7 (shared context ownership).

## ADR-C05 (Proposed) — Coordination is a topology property, not necessarily a fifth module

- **Context:** `ControlPlane::route` already chooses path/module/model/node; adding a separate coordinator risks duplicated authority.
- **Options:** (A) coordination emerges from routing + deployment topology; (B) dedicated coordinator service; (C) hierarchical gateway controller.
- **Consequences:** A minimal and matches existing code; B risks single point of failure (R2); C explicit but adds state ownership.
- **Recommendation (not decision):** A, unless D3 shows a concrete failure containment need.
- **Unresolved:** Q7; D3 comparison pending.

## ADR-C06 (Proposed) — Preserve ADR-021 terminal semantics across any future cognitive capability

- **Context:** ADR-021 fixed TGM failure semantics. Prediction, reasoning, or coordination must not silently mutate terminal goals or cascade failure.
- **Options:** (A) extend the explicit-mutation/no-hidden-state-change principle to all new capabilities; (B) limit it to TGM only.
- **Consequences:** A keeps invariants coherent and testable; B allows silent cross-capability mutation.
- **Recommendation (not decision):** A.
- **Unresolved:** none at principle level; enforcement mechanism not defined here.

## ADR-C07 (Proposed) — Evidence tiers remain binding for any future capability

- **Context:** ADR-019; discovery must not present emulator as hardware or estimates as measured.
- **Options:** (A) carry host/target/emulator/hardware labels into every future capability record; (B) relax labels for small features.
- **Consequences:** A preserves traceability; B risks overstated claims.
- **Recommendation (not decision):** A.
- **Unresolved:** none.

All candidates are **Proposed**. No owner decision, no acceptance, no implementation authorization.
