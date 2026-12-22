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

## 4. Immutable contract and issuer authorization — selected direction A

**An issued contract is immutable for its lifetime.** Immutability protects the terms that were authorized; it does not prove that the issuer was entitled to authorize them.

- Before issuance is accepted, the issuer must be authenticated and its authority checked against the governing policy and the scope it received.
- The issuer may grant only authority it currently holds and is explicitly permitted to delegate. Possession of a credential or ability to reach a node is not, by itself, proof of delegation authority.
- The issued record binds the issuer, assignee, intended audience/target, contract identity and version, scope, authority, constraints, budget, validity window, and parent/replacement relationships. The exact integrity and authentication mechanism is intentionally unspecified here.
- The execution side must reject a contract when issuer identity or authority cannot be validated, required fields are absent, the target does not match, the contract is outside its validity window, or its authority exceeds the issuer's permitted scope.
- The issuer, assignee, or executing agent must not edit issued terms in place. In particular, an agent cannot modify its own objective, authority, constraints, budget, expiry, or delegation allowance.
- A change requires a newly issued contract with a new identity and an explicit relation such as `supersedes`. The replacement must pass issuer-authorization checks independently; it does not inherit permissions merely because it references an earlier contract.
- A replacement may narrow authority. Any expansion requires a separately valid authorization from an issuer whose own authority covers that expansion. No agent may authorize its own elevation.
- The prior contract and its execution history remain auditable. Supersession does not rewrite history or retroactively legitimize actions taken under the old contract.

Immutability applies to issued contract content, not lifecycle status or separately recorded execution events. Lifecycle transitions and audit events are append-only records associated with the immutable contract. A content digest or equivalent integrity reference is a possible design aid, not a defined cryptographic protocol in this proposal.

**Issuer authorization is a chain, not a self-asserted field.** A validator needs to establish who issued the contract, what policy/parent authorization permits that issuer to delegate, which assignee and target the authorization covers, and whether the contract remains valid. If any required link cannot be established, the contract must not authorize new work. The credential format, trust-root model, key rotation, and cryptographic protocol remain open design work.

## 5. Authority model

Expertise, confidence, voting weight, successful past behavior, or possession of a credential does not grant additional authority.

For discussion, distinguish:

1. **Advisory authority** — analyze and recommend.
2. **Decision authority** — choose among options within explicitly delegated scope.
3. **Execution authority** — perform explicitly authorized actions.
4. **Policy authority** — define or change governing policy; reserved to designated human governance or a separately authorized governance process.

An agent cannot promote itself between these levels. A delegator cannot grant authority it does not possess. The effective authority of a child is the intersection of: (a) the parent authority explicitly marked as delegable, (b) the issuer's own current authority, and (c) applicable governing policy and local safety constraints. A more permissive child field cannot override a narrower parent or policy boundary.

A validator must check authority at issuance/acceptance and again at the point where freshness matters for an action. A previously valid contract is not an unconditional guarantee that every later action remains authorized, especially after expiry, revocation, policy change, or loss of required coordination.

## 6. Contract lifecycle — proposed states and transitions

The following is a proposed lifecycle model for review, not an adopted state machine. Contract lifecycle state is distinct from TGM goal state; this proposal does not change ADR-021.

| State | Meaning | Proposed transition rule |
|---|---|---|
| Draft | Being prepared; grants no authority | May be edited or discarded; may move to Issued only after issuer authorization and integrity checks |
| Issued | Immutable authorization created for its assignee | May move to Active, Rejected, Expired, Revoked, or Superseded |
| Active | Work has begun within the contract | May move to Completed, Partial, Failed, Escalated, Expired, Revoked, or Superseded |
| Escalated | Work is paused pending a decision or additional authority | May return to Active only if the same contract remains valid and no terms change; otherwise terminate and issue a replacement |
| Completed | Success criteria and required evidence have been evaluated as satisfied | Terminal |
| Partial | A partial result is recorded; the contract does not authorize additional work | Terminal; further work requires a new contract |
| Failed | Work ended without satisfying the success criteria | Terminal |
| Rejected | Assignee/validator declined the contract before execution | Terminal |
| Expired | Validity window ended; no new work is authorized | Terminal |
| Revoked | An authorized issuer/policy mechanism withdrew authorization | Terminal |
| Superseded | A replacement contract was validly issued and this contract is no longer current | Terminal |

Additional transition invariants:

- No transition may change the immutable contract terms.
- Terminal states do not reopen. A new attempt or changed requirement needs a new contract linked to the prior one.
- Expiry, revocation, and supersession block starting new work. They also trigger the applicable in-flight action policy; they do not imply that an unsafe abrupt interruption is always correct.
- Escalated is a paused state, not permission to continue beyond the existing authority. A human response that changes scope or authority requires a new contract.
- A result label such as `completed` is not proof by itself. The required success criteria and evidence must be evaluated by the designated authority.
- Conflicting terminal events must be resolved by a deterministic, auditable rule. Revocation must not be overwritten by a later-arriving completion message; the event history and actual action timeline must both be retained.

The state machine must define event ordering, duplicate/replayed events, clock uncertainty, and concurrent updates before implementation. Those mechanics are not specified here.

## 7. Delegation and parent-child contracts

- Delegation creates a distinct child contract with its own identity, issuer, assignee, scope, authority, resource budget, validity window, and audit lineage.
- The child references its parent; the parent records the delegation relationship where the system architecture supports it.
- A child may receive only the intersection of the parent's explicitly delegable authority, the issuer's authority, and governing policy. The child cannot broaden any of these boundaries.
- Delegation must be explicitly enabled. The child cannot delegate further by default; if allowed, maximum depth, child count, aggregate resource budget, and permitted authority must be bounded.
- Child resource use counts against the parent's delegation/resource budget. A child cannot create unbounded work by recursively delegating.
- Parent completion does not automatically fail or mutate child TGM state. Consistent with ADR-021, no implicit cascading state mutation is introduced here. However, a child must not start new work merely because its own local state says Active if its authorization depends on a parent that is no longer valid.
- On parent expiry, revocation, or supersession, dependent child authorization becomes **stale pending revalidation**. The child must stop starting new work and enter a locally safe paused/blocked condition until an authorized validator determines whether it remains valid, must terminate, or requires a newly issued contract. No automatic child-state cascade is implied.
- If the child is disconnected and cannot establish current parent/issuer authorization, it must apply the offline rules in Section 9; it must not infer that the parent remains valid.
- In-flight physical or external actions require action-specific stop/compensation rules. The contract model alone cannot guarantee that an already-issued command can be recalled.

This separates two concerns: authorization validity determines whether work may proceed; TGM lifecycle semantics determine goal-state mutation. The former must not silently rewrite the latter.

## 8. Completion, evidence, and conflicts

A result should return a status, outcome, evidence/provenance, assumptions, uncertainty, actual resource use, and any recommended next step.

When agents disagree, TCK should preserve the competing claims and determine whether the conflict is factual, reasoning-related, predictive, policy-related, or about authority. Domain credibility can inform which evidence to examine, but voting cannot override policy or authority limits. TRM may perform bounded contradiction analysis; TWM may compare modeled consequences under stated assumptions. Neither becomes an infallible arbiter. Unresolved policy or authority conflicts follow the applicable human governance path.

A simulation is evidence about a model under stated assumptions, not proof that the real world will behave identically.

## 9. Stop, expiry, revocation, and offline behavior

**A disconnected MCU cannot know that a revocation occurred after it went offline.** The design must state this limitation honestly; revocation cannot be described as instantaneous on an unreachable node.

Proposed conservative rules for evaluation:

1. **No validity extension while offline.** A node must never extend a contract's expiry, renew a lease, or infer new permissions from cached state.
2. **Freshness-bound authorization.** Any action requiring current issuer, parent, or policy status must be withheld unless the node can establish that status within a defined freshness window.
3. **Short bounded offline lease, if allowed.** Offline operation may be permitted only when a separately authorized policy explicitly allows a limited lease, with a finite validity bound, narrowly scoped actions, and a defined maximum stale-revocation exposure. The lease does not mean revocation is known; it defines an accepted risk window.
4. **Risk-based fail-closed behavior.** High-impact, irreversible, security-sensitive, or rights-affecting actions require current authorization and must fail closed when freshness cannot be established. Offline work, if permitted, should be limited to pre-authorized, low-risk, bounded and preferably reversible actions.
5. **Expiry and clock uncertainty.** If the node cannot reliably determine whether the contract/lease is still valid (including clock rollback, missing trusted time, or excessive drift), it must not start actions whose authorization depends on that time. A monotonic-time strategy, trusted-time source, or conservative local expiry policy is an open design choice.
6. **Reconnect and reconciliation.** Before resuming new work after reconnect, the node must reconcile contract status, revocation/supersession information, parent validity, and relevant policy version. Buffered events must retain their original event time/order where available and must not be replayed as fresh authorization.
7. **In-flight actions.** Expiry or revocation prevents new actions. For an action already in progress, the applicable contract/policy must define whether to stop immediately, reach a safe checkpoint, compensate, or isolate. This behavior must be action-specific and auditable; no universal safe interruption can be assumed.
8. **Local safe behavior.** If authorization freshness is unavailable, the node may perform only a separately pre-authorized safe-state action that does not itself require the missing authorization. It must not invent a fallback permission.

The owner must choose an acceptable maximum offline authorization window by action-risk class. If no bounded stale-authorization risk is acceptable for a class of action, that class requires online/fresh validation and is unavailable while disconnected.

Possible future mechanisms include signed revocation records, policy/issuer epochs, bounded leases, and gateway-assisted status checks. These are design options only: this proposal does not select a cryptographic protocol, guarantee delivery, or claim that TAR/TCK currently implements revocation propagation.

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

1. Which component validates issuer identity, delegation authority, target binding, and contract integrity before execution?
2. What trust-root, credential lifecycle, key rotation, and policy-version model should be used? Which parts must be verifiable offline?
3. What maximum offline lease, if any, is acceptable for each action-risk class, and which actions must always require fresh online authorization?
4. What trusted-time or monotonic-time assumptions can be made on ESP32-C3-class devices, and what is the safe behavior when time is uncertain?
5. How are revocation, supersession, issuer disablement, and policy changes represented and reconciled after reconnect?
6. What happens to each class of in-flight child action when a parent expires, is revoked, or is superseded?
7. Which child contracts may remain valid independently after parent completion, and how is that independence explicitly authorized?
8. What are the exact permitted transitions, event ordering rules, duplicate/replay handling, and conflict precedence for lifecycle events?
9. What is the minimum contract representation and validation footprint for ESP32-C3-class devices?
10. Which audit data stays on an MCU, and which may be retained by a gateway or server without losing attribution?
11. Which fields and freshness checks are mandatory for every delegation, including fast reflex paths?
12. How should aggregate parent/child resource budgets and delegation depth/count be represented and enforced?

These questions must be answered before treating the proposal as a protocol or implementation specification.

## 13. Non-goals

This proposal does not define a wire format, cryptographic protocol, production state machine, enforcement implementation, MCU memory layout, or new runtime API. It does not authorize implementation, change roadmap/milestones, or alter any accepted ADR or EBR verdict.

---

**Review posture:** evaluate the contract model, immutable replacement rule, authority inheritance, lifecycle, and offline behavior before considering a protocol or implementation design.
