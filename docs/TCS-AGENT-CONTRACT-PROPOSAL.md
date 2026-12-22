# TCS Agent Contract v0.1 & Lifecycle — Proposal

> **Status: PROPOSED / FOR OWNER EVALUATION**
>
> This document records a design direction for TCS multi-agent coordination. The immutable-contract choice is agreed in the current design discussion, but is not yet an accepted ADR or implementation specification. It does not authorize changes to TAR, TCK, TGM, APIs, firmware, or the roadmap.

## 1. Purpose

An Agent Contract is the formal, auditable boundary for a delegated interaction. It is more than a prompt: it states the objective, permitted scope, authority, resource budget, success criteria, evidence requirements, and stop/escalation conditions.

**Core principle: an agent may perform only work explicitly authorized by its active contract. Capability is not authorization.**

## 2. Contract dimensions

A contract should make three dimensions explicit and separately inspectable:

1. **Task Contract** — what objective is assigned, with what context, scope, assumptions, and success criteria?
2. **Authority Contract** — what may the agent observe, recommend, decide, or execute, and what is forbidden?
3. **Resource Contract** — what bounded time, tokens/inference, memory, energy, network, and delegation/iteration budget may be consumed?

The dimensions are related but not interchangeable. A valid task does not imply execution permission; permission does not imply unlimited resources.

## 3. Proposed contract record

A contract record should identify, as applicable:

| Field | Purpose |
|---|---|
| Contract ID and version | Unique identity and schema/version reference |
| Parent Contract | Delegation lineage, if this is a child contract |
| Issuer / Assignee | Who issued the contract and which agent receives it |
| Objective | Explicit intended outcome |
| Context and assumptions | Relevant inputs, provenance, and conditions |
| Scope | Permitted task boundaries |
| Authority | Allowed actions and decision rights |
| Constraints | Prohibited actions and safety boundaries |
| Resource budget | Time, compute/tokens, memory, energy, network, iterations, and delegation limits |
| Success criteria | Conditions for completion |
| Evidence requirements | Required observations, references, tests, or verification |
| Expiry / deadline | When the contract ceases to authorize new work |
| Escalation policy | Conditions requiring TCK or human review |
| Termination conditions | Conditions that require stopping |

Implementations may use compact representations on constrained nodes, but must preserve the meaning of the applicable authority and safety constraints.

### 3.1 Proposed v0.1 contract template

The following is a human-readable review template, not a wire format or implementation schema. Fields marked optional may be omitted only when they are genuinely inapplicable; required safety and authority fields must not be silently defaulted.

```yaml
contract:
  id: "<unique-contract-id>"
  version: "0.1"
  parent_contract: null
  issuer: "<authorized-issuer>"
  assignee: "<agent-identity>"

  objective: "<specific intended outcome>"
  context:
    inputs: []
    assumptions: []

  scope:
    permitted_tasks: []
    excluded_tasks: []

  authority:
    advisory: []
    decision: []
    execution: []
    policy: [] # normally empty for delegated agents

  constraints: []
  budget:
    deadline: null
    compute_or_tokens: null
    memory: null
    energy: null
    network: null
    max_iterations: null
    max_delegations: 0

  success_criteria: []
  evidence_requirements: []
  expiry: null
  escalation_policy: []
  termination_conditions: []
```

The template deliberately separates authority categories from the task objective. A field being present does not grant permission by itself: the issuer must be authorized to delegate it, and the receiving execution environment must validate it.

### 3.2 Proposed result envelope

The agent's response should be a separate result record associated with the immutable contract, rather than an edit to the contract:

| Result field | Meaning |
|---|---|
| Contract ID | Identifies the contract being answered |
| Status | `completed`, `partial`, `failed`, `rejected`, or `escalated` |
| Result | Findings, output, or proposed outcome |
| Evidence | Supporting observations, references, tests, or verification |
| Assumptions | Conditions on which the result depends |
| Uncertainty | Unresolved questions and confidence limitations |
| Resource usage | Actual consumption compared with the budget |
| Recommended next step | Optional follow-up recommendation |

A result status is not itself proof of success. Completion is accepted only when the stated success criteria and required evidence have been evaluated by the appropriate authority.

## 4. Immutable contract rule — selected direction A

**Once issued, a contract is immutable for its lifetime.**

- The issuer, assignee, or executing agent must not edit the issued contract in place.
- An agent cannot modify its own objective, authority, constraints, budget, or expiry.
- If requirements change, the authorized issuer evaluates the change and issues a new contract.
- The replacement contract receives a new identity and explicitly references the prior contract using a relation such as `supersedes`.
- The prior contract and its execution history remain available for audit; replacement does not rewrite history.
- A replacement contract does not automatically inherit or expand permissions. Its authority must be independently valid under the issuer's own authority and governing policy.

Immutability applies to the issued contract content, not to its lifecycle status or separately recorded execution events. Status transitions and audit events are append-only records associated with the contract; they do not rewrite its terms.

## 5. Authority model

Expertise, confidence, voting weight, or successful past behavior does not grant additional authority.

For discussion, distinguish:

1. **Advisory authority** — analyze and recommend.
2. **Decision authority** — choose among options within explicitly delegated scope.
3. **Execution authority** — perform explicitly authorized actions.
4. **Policy authority** — define or change governing policy; reserved to designated human governance or a separately authorized governance process.

An agent cannot promote itself between these levels. A delegator cannot grant authority it does not possess. Child contracts must remain within the effective scope of their parent contract and applicable policy.

## 6. Contract lifecycle — proposed states

The following lifecycle is a proposal for evaluation, not an adopted state machine.

| State | Meaning |
|---|---|
| Draft | Being prepared; not yet an authorization |
| Issued | Immutable contract created and made available to its assignee |
| Active | Execution has begun within its terms |
| Completed | Success criteria satisfied and result returned |
| Partial | Some useful result returned, but success criteria not fully met |
| Failed | Execution could not complete as required |
| Escalated | Review or authorization is required from an appropriate authority |
| Expired | Deadline/expiry reached; no new work may begin under it |
| Revoked | Authorization withdrawn by an authorized issuer/policy mechanism |
| Superseded | Replaced by a newer contract; no new work may begin under the old contract |

Terminal-state semantics, permitted transitions, and whether an already-running action can be safely interrupted on expiry/revocation require explicit design. A status label alone is not an enforcement mechanism.

## 7. Delegation and parent-child contracts

- Delegation creates a distinct child contract with its own identity and bounded scope.
- The child references its parent; the parent records the delegation relationship.
- The child objective, authority, and resource budget must be no broader than the parent permits.
- The child cannot delegate further unless its contract explicitly allows bounded sub-delegation.
- Parent completion, expiry, revocation, or supersession must have explicitly defined effects on child contracts; no implicit cascade should be assumed.
- The lifecycle must preserve provenance across nodes and gateways.

## 8. Completion, evidence, and conflicts

A result should return a status, outcome, evidence/provenance, assumptions, uncertainty, actual resource use, and any recommended next step.

When agents disagree, TCK should preserve the competing claims and determine whether the conflict is factual, reasoning-related, predictive, policy-related, or about authority. Domain credibility can inform which evidence to examine, but voting cannot override policy or authority limits. TRM may perform bounded contradiction analysis; TWM may compare modeled consequences under stated assumptions. Neither becomes an infallible arbiter. Unresolved policy or authority conflicts follow the applicable human governance path.

A simulation is evidence about a model under stated assumptions, not proof that the real world will behave identically.

## 9. Stop, expiry, revocation, and offline behavior

Contracts must define expiry, budget exhaustion, interruption, and escalation behavior. An expired, revoked, or superseded contract must not authorize new work. Handling of in-flight actions requires explicit interruption and safe-state semantics.

A disconnected node must not infer new permissions or extend an expired contract. What it may safely finish, buffer, or report while offline must be specified by the applicable contract and offline policy. Revocation propagation and stale-contract handling are open design issues, not assumed capabilities.

## 10. Audit record

The system should preserve enough attributable information to reconstruct the interaction:

- Contract ID/version, issuer, assignee, parent and replacement links.
- Immutable contract content or a verifiable content digest.
- Issue, activation, completion, expiry, revocation, and supersession events.
- Delegation lineage and authority exercised.
- Relevant inputs/references, assumptions, outputs, and evidence.
- Resource budget and actual consumption.
- Conflict analysis, escalation, and termination reason.

Audit storage and integrity mechanisms must account for privacy, data minimization, and constrained-device resources.

## 11. Relationship to existing architecture

This proposal does not amend accepted decisions or assert new capabilities:

- **TCK:** may coordinate, route, track contracts, and invoke authorized enforcement mechanisms within its accepted control-plane scope. This proposal does not turn TCK into a cognitive execution kernel.
- **TGM:** existing state mutation and failure semantics under ADR-021 remain unchanged. Parent-child contract behavior must not silently introduce cascading state mutation.
- **TAR:** remains the execution substrate. Contract issuance and policy authority are not automatically TAR responsibilities.
- **TRM / TWM / Security:** may contribute analysis, simulation, or security assessment only within their separately authorized scope.
- **Human governance:** retains policy ownership and decisions requiring human authority.

Relevant accepted decisions: [ADR-021](ADR-021-goal-failure-and-recovery.md), [ADR-022](ADR-022-tck-control-plane.md), and [ADR-023](ADR-023-coordination-topology.md). This proposal does not modify them.

## 12. Open design questions

1. Which component validates contract authenticity and authority before execution?
2. What exact state transitions are permitted, and which are terminal?
3. What happens to in-flight child work when a parent expires, is revoked, or is superseded?
4. Which actions must be interrupted immediately, and which require safe completion/compensation?
5. How are revocation and supersession propagated to offline nodes?
6. What is the minimum contract representation for ESP32-C3-class devices?
7. Which audit data stays on an MCU, and which may be retained by a gateway or server?
8. How are clocks, expiry, replay protection, and stale contracts handled when nodes are disconnected?
9. Which contract fields are mandatory for every delegation, including fast reflex paths?

## 13. Non-goals

This proposal does not define a wire format, cryptographic protocol, production state machine, enforcement implementation, MCU memory layout, or new runtime API. It does not authorize implementation, change roadmap/milestones, or alter any accepted ADR or EBR verdict.

---

**Review posture:** evaluate the contract model, immutable replacement rule, authority inheritance, lifecycle, and offline behavior before considering a protocol or implementation design.
