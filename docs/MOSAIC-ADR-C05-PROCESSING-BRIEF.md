# MOSAIC — ADR-C05 Processing Brief

**Task:** Process ADR-C05 into a separate proposed ADR.  
**Candidate:** ADR-C05 — Coordination is a topology property, not necessarily a fifth module.  
**Repository:** `mosaic-cognitive-lab/ecosystem`  
**Target:** New ADR document and Pull Request targeting `main`.  
**Status:** Proposed only. No acceptance or implementation authorization.

## 1. Binding decisions and constraints
Respect these accepted decisions:
- ADR-001/002/003.
- ADR-012 deployment profiles A/B/C/D.
- ADR-020: `tar-control` contains TCK/TGM/TMR/ControlPlane.
- ADR-021: accepted TGM lifecycle/failure semantics.
- ADR-022: TCK remains a control-plane capability; terminology is TCK = control plane, `tar-core` = kernel. Owner accepted Option A+C.

Do not revise, reinterpret, or weaken accepted ADRs.
Gate 3 selected:
- Alternative B — TAR-centered modular runtime as architectural foundation.
- Alternative C — hierarchical edge/gateway cognition as development direction.
- TWM/TRM remain capabilities/services pending stronger placement evidence.

## 2. Central question
Where should coordination authority live in MOSAIC?
Determine whether coordination should:
- emerge from existing routing and deployment topology;
- become a dedicated coordinator service;
- be represented by a hierarchical gateway controller;
- or use a carefully bounded combination.
Do not assume that routing a cognitive path/module/model is equivalent to coordinating multiple physical nodes.

## 3. Options to analyze
**A — Coordination as a topology property**
Coordination emerges from existing control-plane routing, component boundaries, and deployment topology. No separate fifth module is introduced.
**B — Dedicated coordinator service**
A distinct service owns cross-module or cross-node coordination. Define its authority, state ownership, lifecycle, failure behavior, and relationship with `ControlPlane`.
**C — Hierarchical gateway controller**
Gateway owns coordination among edge nodes and optional upstream services. Define exactly what remains local, what moves to gateway, and what happens when gateway is unavailable.
You may identify a hybrid alternative if evidence demonstrates that the three options are insufficient. Do not force a predetermined winner.

## 4. Required baseline audit
Inspect actual source and accepted documents, including:
- `tar-control::tck`
- `ControlPlane::route()`
- TGM and TMR responsibilities
- ADR-001/002/003/012/020/021/022
- D2 responsibility matrix
- D3 topology alternatives
- D4 recommendation
- D5 conceptual contracts
- D5a offline autonomy evidence
- D9 open questions, especially Q7

For every claimed capability, identify:
- exact source file and symbol;
- current implementation behavior;
- state owner;
- input/output;
- whether it is local, gateway, or server behavior;
- evidence level.
In particular, verify whether existing routing actually selects a physical node. Do not infer node coordination from `CognitivePath`, module routing, or `ModelCatalog`.

## 5. Required technical analysis
Compare options across:
1. Authority and responsibility boundaries.
2. Goal ownership and state mutation.
3. Node identity and location (`NodeId` / `Location`).
4. Internal routing versus external node-to-node routing.
5. Event/message flow and transport independence.
6. Gateway availability and single-point-of-failure risk.
7. Offline and degraded behavior.
8. Timeouts, retries, duplicate delivery, stale results, and idempotency.
9. Resource cost across ESP32-C3, ESP32-S3, gateway PC/RPi, and optional server.
10. Testability and EBR evidence requirements.
11. Compatibility with accepted ADRs.
12. Complexity and future extensibility.

Explicitly distinguish:
- coordination decision;
- routing decision;
- cognitive execution;
- goal lifecycle;
- state mutation;
- transport delivery.
Do not combine these responsibilities merely because they may be implemented by one process.

## 6. Evidence rules
Use the EBR labels:
- `[FACT-IMPL]`
- `[FACT-ADR]`
- `[RESEARCH]`
- `[INF]`
- `[HYP]`
- `[REC]`
Do not claim topology-wide offline autonomy from the existing ESP32-C3 TRS evidence.
Do not claim broker buffering, multi-node coordination, gateway failover, or distributed state consistency unless directly supported by MOSAIC evidence.
Separate vendor specifications, external research, estimates, and actual MOSAIC measurements.

## 7. Deliverables
Prepare:
- ADR-023 (Proposed): context, problem, options, decision criteria, consequences, recommendation, unresolved questions.
- Responsibility/authority matrix.
- Topology comparison diagram or textual flow.
- Accepted ADR compatibility matrix.
- Evidence and assumption register.
- Explicit non-goals and implementation boundaries.
The ADR should be independently understandable without requiring the reader to reconstruct the entire discovery package.

## 8. Governance boundaries
- Do not mark ADR-023 Accepted.
- Do not edit accepted ADRs.
- Do not update the roadmap or create a milestone.
- Do not change production code, APIs, dependencies, firmware, or protocols.
- Do not merge the PR.
- Keep PR #5 discovery history and Gate 3 record unchanged.
- Record all source revisions and exact commit SHAs.
Submit a new PR for review. The owner will review the proposed decision separately.

**Expected outcome:** a decision-ready ADR that determines the proper ownership and scope of coordination without prematurely creating a fifth module or duplicating TCK authority.