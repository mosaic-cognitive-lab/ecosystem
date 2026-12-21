# D3 — Topology Alternatives

**Status:** Proposed / Discovery. Four materially different alternatives; none selected here. Trade-offs draw on D1/D6 and the existing TAR baseline (D2). Evidence labels distinguish implemented facts from inference, research guidance, and unverified hypotheses.

## Evidence-label convention

- `[FACT-IMPL]`: behavior directly supported by existing MOSAIC implementation and cited evidence; scope is limited to the exact tested path/target.
- `[HYP]`: proposed or expected behavior not yet implemented and/or not verified by MOSAIC evidence.
- `[INF]`: architectural inference from topology or constraints, not a measured MOSAIC result.
- `[RESEARCH]`: external research guidance; not evidence of MOSAIC implementation or runtime behavior.

## Alternative A — Centralized coordinator / kernel

- **Topology:** one primary coordinator owns scheduling, policy, and cognition dispatch; MCU nodes are thin sensors/actuators.
- **Ownership:** coordinator owns goals, routing, model selection, and reasoning; nodes own only local sampling.
- **Flow:** node → coordinator (event) → decision → node (action).
- **Offline/degraded:** node cannot act on anything outside its hard-coded reflex when coordinator is unreachable [INF]; this is a consequence of the proposed topology, not a measured MOSAIC behavior. SPOF risk is inherent in the centralized dependency [INF] (R17, R19 [RESEARCH]).
- **Failure containment:** centralized failure can affect all nodes that depend on it [INF].
- **Costs:** coordinator needs availability and capacity; lowest local autonomy [INF].
- **Portability:** simple nodes, but contradicts the brief's "smallest coherent architecture with bounded local autonomy" and ADR-012 profile A intent.
- **Assessment:** rejected as primary direction; retained as a comparison point.

## Alternative B — TAR-centered modular runtime

- **Topology:** TAR (`tar-core` + `tar-control`) provides lifecycle, scheduling, events, policy, goal management, and capability invocation; cognitive capabilities are modules or services invoked through `ControlPlane::route()`. This is closest to current code (M1).
- **Ownership:** TAR owns control state; each capability owns its own state; TCK remains control plane, TGM/TMR unchanged.
- **Flow:** event → control plane (policy + route) → module/capability → result → goal update.
- **Offline/degraded:** a bounded local control/reflex path without a gateway is [FACT-IMPL] for the evidenced ESP32-C3 TRS path and local deterministic `ControlPlane::route()` path only (D5a). This does **not** establish that every capability runs locally, that delegation is safely optional, or that a general gateway/broker failure degrades correctly. Those broader properties remain [HYP]. The optional-delegation model is a design proposal, not a verified behavior [HYP].
- **Failure containment:** bounded module boundaries are an architectural proposal [INF]. "No hidden state mutation" is a candidate principle; ADR-021's accepted lifecycle semantics apply to TGM specifically and are not generalized here. Broader mutation/terminality rules remain proposed in D7-C06 [HYP].
- **Costs:** requires clear capability boundaries to avoid TCK overlap (D9 Q3); no heavy cognition on MCU (D6).
- **Portability:** strongest for `no_std`/MCU (M1, S9); gateway can host heavier capabilities [REC].
- **Assessment:** viable; strongest fit with existing ADR-020/021 and zero-heap constraints. This is a topology-fit assessment, not proof of distributed degraded-mode behavior.

## Alternative C — Hierarchical edge/gateway cognition

- **Topology:** MCU nodes do bounded local behavior (TRS rules, event-driven sleep); gateway coordinates local devices, hosts broker/model registry, and delegates selected tasks upward (ADR-012 profiles A→C).
- **Ownership:** node owns reflex + local state; gateway owns coordination, TNR/TNM/TWM-style memory services, and routing; server owns heavy reasoning. These are proposed responsibility allocations [REC], not all existing implementation facts.
- **Flow:** node → ESP-NOW/MQTT → gateway → (optional) server → result → node. This is a conceptual flow [HYP]; end-to-end network integration is not evidenced by D5a.
- **Offline/degraded:** [FACT-IMPL] only the bounded local TRS reflex behavior on the evidenced ESP32-C3 board operates without a gateway (D5a). A general claim that a node continues a formally defined "safe bounded" set during gateway unavailability, or that gateway failure degrades the whole topology to local-only, is [HYP] (D5a H1). Broker buffering is not implemented or measured in MOSAIC; R18 is [RESEARCH], not implementation evidence. The gateway-SPOF avoidance claim is therefore conditional on future local fallback contracts and tests [HYP].
- **Failure containment:** local faults staying local is an intended property [REC], not yet established for multi-node operation. ESP-NOW has no built-in ACK/retransmit (S4).
- **Costs:** state synchronization and stale-result handling needed (D5); mechanisms remain candidates, not implemented [HYP].
- **Portability:** MCU keeps `no_std` core; gateway std; matches ADR-012.
- **Assessment:** viable as a proposed extension of B; its distributed offline/degraded guarantees remain unverified.

## Alternative D — Hybrid distributed reasoning

- **Topology:** local nodes autonomous for suitable tasks, optionally consult gateway or remote reasoning service (R12, R14 device/server split).
- **Ownership:** node owns safe-bounded set; gateway/server own heavier prediction and reasoning; authority follows delegation contract. The safe-bounded set and delegation authority contract are not yet defined or implemented [HYP].
- **Flow:** local decision → optional escalation with timeout → result handoff or local fallback. This is a target design [HYP], not a current MOSAIC end-to-end flow.
- **Offline/degraded:** explicit fallback when service unavailable and rejection of stale/duplicate results are proposed requirements [HYP]; D5a confirms these are not implemented or measured in MOSAIC (H2–H4).
- **Failure containment:** best isolation if delegation is bounded and optional; worst if node correctness depends on remote [INF], conditional on contracts not yet established.
- **Costs:** most complex: context transfer, idempotency, timeouts, authority conflicts (D9 Q5/Q7).
- **Portability:** feasible across all tiers; heaviest engineering [INF].
- **Assessment:** viable as a future extension of C once the safe-bounded set and delegation contract are specified and verified; not a starting point [REC].

## Comparison summary

| Property | A Centralized | B TAR-centered | C Hierarchical | D Hybrid |
|---|---|---|---|---|
| Local autonomy | none by design [INF] | bounded local control/reflex path evidenced; broader capability autonomy [HYP] | local TRS reflex evidenced on ESP32-C3; general safe-bounded set [HYP] | target autonomy/delegation model [HYP] |
| SPOF risk | high by design [INF] | depends on capability placement and gateway dependency [HYP] | gateway independence for general operation not verified [HYP] | depends on bounded delegation and fallback contracts [HYP] |
| Fit with ADR-020/021 | weak | strong | strong as an extension | strong only with future contracts |
| MCU feasibility | thin nodes only | strong | strong for bounded local functions | conditional |
| Complexity | low | medium | medium-high | high |
| Offline correctness | poor by design [INF] | local path only [FACT-IMPL]; general degraded mode [HYP] | local TRS path [FACT-IMPL]; topology-wide degraded mode [HYP] | proposed fallback [HYP] |

**Evidence boundary:** D5a is the source of truth for current offline-autonomy evidence. It supports a narrow local control/reflex path without a gateway, including the named ESP32-C3 physical evidence; it does not prove general multi-node degraded-mode behavior, broker buffering, safe-bounded operation during gateway failure, delegation timeout, stale/duplicate-result rejection, or authority resolution. External sources R17–R19 remain [RESEARCH], not MOSAIC implementation evidence.

**No selection is made in this document.** D4 gives a recommendation; owner decides at Gate 3.
