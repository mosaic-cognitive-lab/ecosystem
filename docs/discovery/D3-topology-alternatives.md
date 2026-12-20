# D3 — Topology Alternatives

**Status:** Proposed / Discovery. Four materially different alternatives; none selected here. Trade-offs draw on D1/D6 and the existing TAR baseline (D2).

## Alternative A — Centralized coordinator / kernel

- **Topology:** one primary coordinator owns scheduling, policy, and cognition dispatch; MCU nodes are thin sensors/actuators.
- **Ownership:** coordinator owns goals, routing, model selection, and reasoning; nodes own only local sampling.
- **Flow:** node → coordinator (event) → decision → node (action).
- **Offline/degraded:** node cannot act on anything outside its hard-coded reflex when coordinator unreachable `[inf]`; SPOF by construction (R17, R19).
- **Failure containment:** centralized failure affects all nodes.
- **Costs:** coordinator needs availability and capacity; lowest local autonomy.
- **Portability:** simple nodes, but contradicts the brief's "smallest coherent architecture with bounded local autonomy" and ADR-012 profile A intent.
- **Assessment:** rejected as primary direction; retained as a comparison point.

## Alternative B — TAR-centered modular runtime

- **Topology:** TAR (`tar-core` + `tar-control`) provides lifecycle, scheduling, events, policy, goal management, and capability invocation; cognitive capabilities are modules or services invoked through `ControlPlane::route()`. This is closest to current code (M1).
- **Ownership:** TAR owns control state; each capability owns its own state; TCK remains control plane, TGM/TMR unchanged.
- **Flow:** event → control plane (policy + route) → module/capability → result → goal update.
- **Offline/degraded:** local capability runs without gateway; delegation is optional `[inf]` — consistent with R19 graceful degradation.
- **Failure containment:** bounded modules; no hidden state mutation (ADR-021 extended by D7-C06).
- **Costs:** requires clear capability boundaries to avoid TCK overlap (D9 Q3); no heavy cognition on MCU (D6).
- **Portability:** strongest for `no_std`/MCU (M1, S9); gateway can host heavier capabilities.
- **Assessment:** viable; strongest fit with existing ADR-020/021 and zero-heap constraints.

## Alternative C — Hierarchical edge/gateway cognition

- **Topology:** MCU nodes do bounded local behavior (TRS rules, event-driven sleep); gateway coordinates local devices, hosts broker/model registry, and delegates selected tasks upward (ADR-012 profiles A→C).
- **Ownership:** node owns reflex + local state; gateway owns coordination, TNR/TNM/TWM-style memory services, and routing; server owns heavy reasoning.
- **Flow:** node → ESP-NOW/MQTT → gateway → (optional) server → result → node.
- **Offline/degraded:** node continues safe bounded operation offline (R18 broker buffering, R19); gateway failure degrades to local-only.
- **Failure containment:** local faults stay local; gateway SPOF avoided for critical local behavior (R17 caveat addressed).
- **Costs:** state synchronization and stale-result handling needed (D5); ESP-NOW has no built-in ACK/retransmit (S4).
- **Portability:** MCU keeps `no_std` core; gateway std; matches ADR-012.
- **Assessment:** viable; complements B rather than replacing it.

## Alternative D — Hybrid distributed reasoning

- **Topology:** local nodes autonomous for suitable tasks, optionally consult gateway or remote reasoning service (R12, R14 device/server split).
- **Ownership:** node owns safe-bounded set; gateway/server own heavier prediction and reasoning; authority follows delegation contract.
- **Flow:** local decision → optional escalation with timeout → result handoff or local fallback.
- **Offline/degraded:** explicit fallback when service unavailable; must reject stale/duplicate results (D5 invariants).
- **Failure containment:** best isolation if delegation is bounded and optional; worst if node correctness depends on remote.
- **Costs:** most complex: context transfer, idempotency, timeouts, authority conflicts (D9 Q5/Q7).
- **Portability:** feasible across all tiers; heaviest engineering.
- **Assessment:** viable as an extension of C once safe-bounded set is defined; not a starting point.

## Comparison summary

| Property | A Centralized | B TAR-centered | C Hierarchical | D Hybrid |
|---|---|---|---|---|
| Local autonomy | none | module-level | strong | strongest |
| SPOF risk | high | low | low if local fallback | low if bounded |
| Fit with ADR-020/021 | weak | strong | strong | strong with contracts |
| MCU feasibility | thin nodes only | strong | strong | conditional |
| Complexity | low | medium | medium-high | high |
| Offline correctness | poor | good | good | best if specified |

**No selection is made in this document.** D4 gives a recommendation; owner decides at Gate 3.
