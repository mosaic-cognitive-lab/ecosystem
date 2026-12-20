# MOSAIC Architecture Discovery Brief — TRS / TWM / TRM / TCK

**Document type:** Architecture discovery brief  
**Audience:** Hy4 (primary researcher)  
**Project:** MOSAIC AI — Modular Intelligence, Distributed by Design  
**Status:** Discovery only; no implementation authorization  
**Owner:** MOSAIC architecture owner  
**Review roles:** Copilot (independent architecture review); ChatGPT (technical/TAR/EBR cross-check)

---

## 1. Purpose

Conduct a source-backed architecture discovery for the proposed TRS, TWM, TRM, and TCK capabilities. The goal is to determine what responsibilities the system actually needs, where those responsibilities belong, and how they should cooperate across constrained edge devices, gateways, and more capable compute nodes.

This is **not** a decision that four separate modules, crates, services, or agents must exist. Explicitly investigate whether any proposed component should be:
- a distinct subsystem;
- a capability within TAR;
- a shared service hosted by a gateway or Mini-PC;
- a responsibility split across multiple tiers; or
- unnecessary, duplicative, or better represented by another concept.

Optimize for a coherent, portable system spanning MCU-class devices through Mini-PC/server-class nodes. Do not optimize for component count.

## 2. Discovery questions

Answer these questions with evidence and explicit uncertainty.

### 2.1 Responsibilities and boundaries
For each of TRS, TWM, TRM, and TCK:
- What problem is it intended to solve?
- What are its inputs, outputs, state, and externally visible responsibilities?
- What must it own, and what should it explicitly not own?
- What overlaps with the other proposed components or with existing TAR responsibilities?
- Is it a runtime mechanism, a cognitive capability, a memory abstraction, a coordination/control plane, or a deployment role?
- Does the name imply a responsibility that the architecture does not actually need?

Provide a responsibility matrix and identify ownership boundaries. Avoid defining APIs prematurely.

### 2.2 System topology alternatives
Evaluate at least these alternatives, and add others if evidence suggests they matter:

1. **Centralized coordinator/kernel:** one primary coordinator owns orchestration and delegates work to nodes.
2. **TAR-centered modular runtime:** TAR provides lifecycle, scheduling, event handling, and capability invocation; cognitive capabilities are hosted as modules or services.
3. **Hierarchical edge/gateway cognition:** MCU nodes perform bounded local behavior; a gateway coordinates local devices and delegates selected tasks upward.
4. **Hybrid distributed reasoning:** local nodes remain autonomous for suitable tasks while optionally consulting a gateway or remote reasoning service.

For each alternative, document:
- component topology and responsibility ownership;
- message/control flow at a conceptual level;
- state ownership and synchronization assumptions;
- offline and degraded-mode behavior;
- failure containment and recovery assumptions;
- latency, resource, and operational trade-offs;
- portability and implementation complexity.

Do not select an alternative solely because it resembles a familiar framework.

### 2.3 Distributed autonomy and cooperation
Investigate:
- local autonomy versus delegated reasoning;
- task decomposition and delegation boundaries;
- context/state transfer and result handoff;
- timeouts, stale results, duplicate requests, and partial failures;
- behavior when the gateway, Mini-PC, network, or remote service is unavailable;
- whether nodes can continue safe bounded operation offline;
- how authority, ownership, and coordination avoid conflicting actions;
- how the system prevents a central node from becoming an unnecessary single point of failure.

Distinguish coordination from cognition: a component that schedules or routes work is not automatically the component that reasons about the task.

### 2.4 Deployment feasibility
Assess plausible deployment tiers, at minimum:
- ESP32-C3-class MCU;
- ESP32-S3-class MCU;
- gateway-class device;
- PC / Mini-PC;
- optional remote server.

For each tier, estimate or source:
- RAM and flash constraints;
- stack and persistent-state implications;
- CPU/accelerator assumptions;
- energy and duty-cycle considerations where relevant;
- communication and latency assumptions;
- which responsibilities are feasible locally, conditional, or unsuitable.

Do not invent benchmark results. Label values as measured, sourced specifications, estimates, or hypotheses. State the hardware and software configuration behind any measurement.

### 2.5 Relationship to existing TAR
Use the current MOSAIC TAR design and implementation as the baseline, not an assumed greenfield runtime.

Explain:
- what TAR already provides and what it deliberately does not provide;
- whether TCK overlaps with TAR scheduling, lifecycle, event, capability, or coordination responsibilities;
- whether TRM should be invoked through TAR, hosted beside it, or remain independent—and why;
- whether TWM is a memory capability, a shared memory service, or a distinct ownership layer;
- whether TRS is a runtime/service boundary, a system-level coordination responsibility, or another concept;
- what must remain portable to no_std/MCU targets and what may be gateway/host-only;
- what changes, if any, would be required to TAR, and what should remain untouched.

Do not propose TAR refactoring merely to fit the four names. Preserve existing accepted design decisions unless evidence identifies a concrete conflict and the owner later authorizes reconsideration.

## 3. Research and evidence requirements

Use primary sources where possible: official documentation, papers, specifications, source repositories, and reproducible experiments. Community discussions may supplement but must not silently override primary evidence.

For every important claim:
- provide a source link and publication/version date where available;
- identify whether it is a verified fact, an existing MOSAIC decision, a research finding, an estimate, a hypothesis, or a recommendation;
- explain applicability to MOSAIC and any limitations;
- distinguish source facts from your interpretation.

For implementation or hardware claims, record exact target, hardware, toolchain, configuration, command, and output when available. Do not present emulator results as physical-hardware evidence.

Follow MOSAIC's Evidence-Based Release (EBR) discipline:
1. **Design evidence:** accepted ADR/specification.
2. **Software evidence:** tests, properties, integration, and benchmarks.
3. **Target evidence:** cross-compilation or target build.
4. **Physical evidence:** tests on named physical hardware with traceable logs/measurements.

This is discovery work, so do not manufacture evidence at any layer. Mark unknowns and propose how they could be validated later.

## 4. Required deliverables

Produce the following as a coherent discovery package:

- **D1 — Architecture landscape:** concepts, relevant prior art, source-backed findings, and terminology.
- **D2 — Responsibility matrix:** purpose, ownership, inputs/outputs, state, boundaries, and overlap for TRS/TWM/TRM/TCK and TAR.
- **D3 — Topology alternatives:** at least three viable alternatives, preferably covering the four patterns in §2.2, with trade-offs and failure behavior.
- **D4 — Recommendation:** preferred direction, rationale, rejected alternatives, assumptions, and confidence level. A recommendation is not an accepted MOSAIC decision.
- **D5 — Conceptual contracts:** responsibility-level interactions and invariants. Keep these conceptual; do not define production APIs, wire formats, or firmware protocols.
- **D6 — Deployment matrix:** responsibilities by MCU, gateway, Mini-PC, and optional server, including feasibility and resource assumptions.
- **D7 — ADR candidates:** proposed decision records with context, options, consequences, and unresolved questions. Mark every candidate **Proposed**, never Accepted.
- **D8 — Staged roadmap proposal:** dependency-aware discovery/design/validation stages. This is a proposal only; do not create or declare a new MOSAIC milestone.
- **D9 — Open questions and risk register:** unresolved architecture questions, failure modes, operational risks, and validation needs.

Include an executive summary and a concise glossary. Keep source references close to the claims they support.

## 5. Non-goals and hard boundaries

This brief authorizes research and architecture proposals only.

Do **not**:
- write production code, crates, APIs, firmware, protocols, or configuration;
- change TAR runtime behavior or existing accepted ADRs;
- create implementation branches or implementation PRs;
- modify the roadmap as an approved milestone;
- declare a new phase or milestone;
- merge discovery documents into main;
- claim a design is accepted without an explicit owner decision.

Documentation drafts may be prepared on a dedicated discovery branch or submitted as a review artifact. Keep them separate from implementation work and clearly label them **Proposed / Discovery**.

## 6. Review gates

- **Gate 0 — Scope:** confirm the discovery boundaries and identify any ambiguity before broad research.
- **Gate 1 — Research completeness:** deliver D1–D9 with source traceability, explicit assumptions, and unresolved questions.
- **Gate 2 — Independent architecture review:** Copilot reviews completeness, consistency, trade-offs, TAR fit, edge feasibility, and unsupported claims. Record findings and dispositions.
- **Gate 3 — Owner decision:** present the reviewed package to the MOSAIC architecture owner. Only the owner may accept, reject, defer, or request another discovery iteration.

Passing a review gate does not itself authorize implementation.

## 7. Definition of done

Discovery is complete only when:
- the responsibilities and boundaries of TRS/TWM/TRM/TCK are clear, including any justified merge or removal;
- at least three materially different topologies are compared;
- the relationship to existing TAR is explicit and justified;
- deployment feasibility from MCU to Mini-PC is addressed without overstated claims;
- distributed failure and offline behavior are analyzed;
- conceptual contracts and state ownership are described;
- ADR candidates and a staged roadmap proposal are provided without treating them as accepted;
- sources, assumptions, estimates, and evidence levels are traceable;
- independent review findings are recorded and addressed or explicitly left open;
- the owner has enough information to make an informed architecture decision.

## 8. Role split

| Role | Responsibility |
|---|---|
| Hy4 | Primary research, architecture alternatives, evidence gathering, recommendation, and discovery package |
| Copilot | Independent architecture review; challenge gaps, contradictions, feasibility, and unsupported claims |
| ChatGPT | Cross-check technical claims, TAR boundaries, EBR discipline, and consistency with existing MOSAIC decisions |
| MOSAIC architecture owner | Scope authority and final accept/reject/defer decision |

## 9. Guiding principle

**Design the smallest coherent architecture that supports distributed intelligence from MCU to Mini-PC.** Each node may have bounded local intelligence and autonomy, while cooperating with a more capable gateway or Mini-PC when needed. The architecture must explain when that cooperation is useful, how it is invoked, and how the system behaves when it is unavailable.

Do not assume that TRS, TWM, TRM, and TCK must be four separate modules. Discover the right boundaries from responsibilities, constraints, evidence, and the existing TAR foundation.
