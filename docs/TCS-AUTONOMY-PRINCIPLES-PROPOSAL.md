# TCS Autonomy & Accountability Principles — Proposal

> **Status: PROPOSED / FOR OWNER EVALUATION**
>
> This document is a discussion draft. It does not establish an accepted ADR, change the roadmap, grant implementation authority, or supersede existing contracts. Any adoption requires explicit owner review and, if appropriate, a separately accepted ADR.

## 1. Purpose

MOSAIC is intended to support increasingly capable, collaborative intelligence across constrained edge devices, gateways, and compute nodes. As capability grows, autonomy must grow only within explicit boundaries.

The goal is not to maximize autonomous action. The goal is to let the system act independently where that is safe and useful, while preserving human accountability, system interruptibility, and evidence for consequential decisions.

**Proposed tagline**

> **Intelligence may become autonomous, but responsibility must remain accountable.**

This is a statement of design intent, not a claim that current MOSAIC components already provide these guarantees.

## 2. Proposed principles

### 2.1 Bounded Autonomy

Every agent and subsystem operates within an explicitly defined authority boundary.

- Permissions are scoped by capability, resource, context, and risk.
- Autonomy is granted for a defined class of actions, not as a blanket property of an agent.
- Uncertainty, missing evidence, or conditions outside the approved envelope trigger a safe fallback or escalation.
- A subsystem's authority must be inspectable and testable.

### 2.2 Human Accountability

Automation may execute delegated actions, but accountability for system objectives, policy, and high-impact outcomes must remain assigned to an identifiable human owner or operator.

- Human involvement should be proportional to risk; low-risk routine actions need not require approval at every step.
- High-impact, irreversible, or rights-affecting actions require an explicit approval or oversight path defined by policy.
- The system must make clear who authorized a policy, who delegated the capability, and which agent executed the action.

### 2.3 Verifiable Safety

Safety claims must be expressed as properties that can be checked against explicit assumptions, models, and operating limits.

- Prefer concrete invariants and testable constraints over broad claims such as “provably safe.”
- Verification applies only to the stated properties and assumptions; it is not a guarantee against every possible failure.
- Critical actions should have preconditions, postconditions, and defined failure behavior.
- Evidence must identify the tested revision, configuration, and environment, consistent with Evidence-Based Release (EBR).

### 2.4 Interruptibility and Human Override

The system must retain practical mechanisms to pause, constrain, isolate, or stop autonomous activity.

- Stop and override paths must not depend solely on the component being stopped.
- Loss of coordination, corrupted state, or violated safety conditions should lead to a defined degraded or safe mode.
- Recovery after interruption must preserve state integrity and leave an auditable record.

### 2.5 Auditable Decisions

Consequential decisions and actions should leave enough trace information to reconstruct what happened.

- Record relevant inputs or references, policy/rule version, agent identity, authority used, decision outcome, and evidence references.
- Distinguish observed facts, model-generated assessments, and actions actually executed.
- Preserve provenance across delegation between edge nodes, gateway, and compute services.
- Logging must respect privacy, data minimization, and resource constraints.

### 2.6 No Self-Expansion of Authority

**No agent may expand its own authority.**

- An agent cannot grant itself new permissions, widen its own operating envelope, or bypass an approval boundary because of confidence, urgency, performance, or a self-assessed improvement.
- Changes to authority must come from an authorized policy owner or an explicitly governed mechanism outside the agent's unilateral control.
- Learning, adaptation, or successful past behavior does not automatically confer additional authority.

### 2.7 Governed Learning and Change

Continual learning and adaptation must not silently rewrite safety boundaries or erase accountability.

- Separate learning from authorization: a learned capability is not automatically an approved capability.
- Changes to models, memory, policies, or routing that affect consequential behavior need versioning, evaluation, rollback, and traceable approval appropriate to their risk.
- Retain the ability to identify which learned state and policy versions influenced an action.

## 3. Illustrative autonomy ladder

The following is a discussion aid, not an adopted classification or implementation requirement.

| Level | Behavior | Human relationship |
| :--- | :--- | :--- |
| L0 — Observe | Detect, summarize, and report | Human decides and acts |
| L1 — Recommend | Analyze and propose actions | Human authorizes execution |
| L2 — Bounded execution | Execute pre-authorized, reversible, low-risk actions | Human defines limits and can intervene |
| L3 — Coordinated autonomy | Coordinate multiple agents within a defined operating envelope | Human supervises exceptions and consequential decisions |
| L4 — Adaptive operation | Adjust strategies within explicitly governed limits | Human retains policy authority, audit, and override |

No level is implied to be available in the current implementation. A level should be claimed only when its authority model, safety properties, operational controls, and evidence have been demonstrated.

## 4. Example: financial-security incident

Consider a TCS receiving an anomaly signal related to a financial service.

1. The system correlates signals and assembles relevant specialist agents.
2. Specialists assess the event and return findings with confidence, provenance, and uncertainty.
3. The coordinator selects actions only from the authority already granted to it.
4. Pre-authorized reversible containment may be executed within a defined envelope.
5. High-impact actions—such as permanently disabling an account, moving funds, or making an irreversible customer-impacting decision—are routed through the required human approval path.
6. The system records the decision chain, actions, policy versions, and evidence.
7. Validated lessons may be proposed to the learning system, but learning does not itself expand authority or change policy.

This example illustrates the principles; it does not define a financial-security product requirement.

## 5. Relationship to existing MOSAIC architecture

This proposal is intended to be cross-cutting rather than a new runtime component.

- **TAR / `tar-core`:** provides bounded, cooperative execution primitives; it does not by itself define organizational authority or human accountability.
- **TCK:** is the control plane for policy, registry, and routing. Any future authority model would need explicit contracts and review; this proposal does not change TCK's current scope.
- **TDE and distributed coordination:** delegation must preserve identity, capability scope, and decision provenance across nodes.
- **TCL:** learning and versioning must remain distinct from policy authorization and permission changes.
- **Security assurance:** safety properties should be stated with assumptions and evidence, not absolute guarantees.
- **EBR:** claims about implementation maturity must be tied to revision-specific evidence and must distinguish host, target, emulator, and physical-hardware verification.

## 6. Questions for owner evaluation

1. Should these principles be a short constitutional document, or should they become a section in the architecture document?
2. Is the proposed autonomy ladder useful, or does it introduce unnecessary terminology before the control model is designed?
3. Should “Human Accountability” explicitly distinguish policy ownership, operational oversight, and incident responsibility?
4. Which classes of action should always require human approval, regardless of autonomy level?
5. What minimum audit record is realistic on MCU nodes versus gateway/server nodes?
6. Should “No Self-Expansion of Authority” be elevated as a non-negotiable invariant in a future ADR?

## 7. Non-goals

This proposal does not:

- accept or amend any ADR;
- change TCK, TAR, TDE, TCL, Security, or hardware-specialist implementation scope;
- define a production authorization protocol or risk taxonomy;
- claim current autonomous operation or formal safety verification;
- modify roadmap phases, milestones, release status, or EBR verdicts.

---

**Review posture:** discuss wording, boundaries, and architectural placement first. If accepted in principle, convert only the agreed parts into a separately reviewed ADR or architecture update.
