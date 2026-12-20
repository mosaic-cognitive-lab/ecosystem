# D2 — Responsibility Matrix (baseline-anchored)

**Status:** Proposed / Discovery. Not an accepted decision.
**Evidence labels used:** `[FACT-IMPL]` verified from current source; `[ADR]` accepted MOSAIC decision; `[RESEARCH]` from external source register (D1); `[HYP]` hypothesis; `[REC]` recommendation.

## 1. Existing TAR baseline (the system is not greenfield)

| Component | Location | What it actually is today | Evidence |
|---|---|---|---|
| `tar-core` | `tar-runtime/crates/tar-core` | `no_std`, zero-heap, zero-dependency core: agent/event/timer/turn types, `InMemoryStore`, `FakeClock`, scheduler primitives. | `[FACT-IMPL]` ADR-011/014 |
| `tar-control::tck` | `crates/tar-control/src/tck.rs` | Immutable default-deny policy (`Policy<MAX_RULES>`), module registry with explicit lifecycle (`ModuleState`), routing hints (`Routine→Fast`, `Anticipatable→Predictive`, `Complex→Deliberative`). It is a **policy/registry/router**, not a reasoner. | `[FACT-IMPL]` ADR-020 |
| `tar-control::tgm` | `crates/tar-control/src/tgm.rs` | Fixed-capacity goal tree: `GoalId`, `GoalState {Pending,Active,Done,Failed}`, priorities, progress, deterministic `next_ready`. ADR-021 fixed failure semantics: no cascade, child state retained, `Failed` terminal, no retry/cancel/auto-recovery. | `[FACT-IMPL]` ADR-020/021 |
| `tar-control::tmr` | `crates/tar-control/src/tmr.rs` | Static catalog of `Specialist {model, module, path, capability, needs, available}`; selection by resource budget (`memory_bytes`, `latency_ms`) and path/capability match. It is a **capability/resource directory**, not an inference engine. | `[FACT-IMPL]` ADR-020 |
| `tar-control::plane` | `crates/tar-control/src/plane.rs` | `ControlPlane::route()` validates goal non-terminal, checks policy allowlist, selects module by path, selects specialist by budget, returns `RouteDecision {path, model, module, node, goal}`. | `[FACT-IMPL]` ADR-020 |
| `tar-edge-c3::trs` | `crates/tar-edge-c3/src/trs.rs` | Deterministic threshold+hysteresis reflex (`ReflexEngine`, `ReflexConfig`, `ReflexState {Normal,Alerted}`, `AlertEvent`). Integer centi-degree state, zero-heap, restorable from durable state. It is a **rule-based reflex**, not TinyML. | `[FACT-IMPL]` ADR-016 |
| `tar-edge-c3` runtime | `crates/tar-edge-c3/src/{alert,sleep,runtime,trace}.rs` | TCMP alert encode/decode with CRC32, `SleepUntil` planning, RTC deep-sleep persistence, deterministic sample trace. | `[FACT-IMPL]` ADR-016 |
| `experiments/tnr_tnm` | `experiments` repo | TNR = gated matrix slots, cosine read, blend write; TNM = sparse temporal associative map with decay/pruning. Python reference models with synthetic seeded data — explicitly **not trained networks**. | `[FACT-IMPL]` ADR-017 |
| Deployment profiles A/B/C/D | `ecosystem/docs/ARCHITECTURE.md` | A: ESP32-C3, `tar-core` + TRS rules + TCMP + deep sleep. B: ESP32-S3, optional TinyML TRS + TNM-lite. C: gateway RPi5/PC, TCK/TGM/TMR/TDE/TNR/TNM/TWM/MQTT/SQL/dashboard. D: server, heavy TRM + specialist submodels. | `[ADR]` ADR-012 |

## 2. Proposed names vs existing implementation

| Name in brief | Intended problem (from brief/ARCHITECTURE) | Current implementation reality | Overlap / gap | Evidence |
|---|---|---|---|---|
| **TRS** (Tiny Reflex System) | Low-latency local reaction; fast path at A/B | Already implemented as rules+ hysteresis in `tar-edge-c3`; TinyML variant is **planned**, not present. | The "reflex" responsibility exists; what is missing is an optional on-device model inference capability, not a new reflex subsystem. | `[FACT-IMPL]` + `[HYP]` |
| **TCK** (Tiny Cognitive Kernel) | Lifecycle, registry, routing, policy | Already implemented in `tar-control::tck` + `plane`; routes to three cognitive paths but does **not** execute any path. | Naming suggests a "kernel" that owns cognition; implementation owns only control. TCK is a control-plane capability of TAR, not a separate cognitive subsystem. | `[FACT-IMPL]` |
| **TGM / TMR** | Goals / specialist catalog | Implemented in `tar-control`; ADR-021 fixed TGM semantics; TMR selects by resource. | TMR is adjacent to TRM (specialist selection vs reasoning) — boundary must be stated explicitly. | `[FACT-IMPL]` `[ADR]` |
| **TWM** (Tiny World Model) | Anticipation / latent prediction / JEPA-style | **No implementation.** TNR/TNM are reference memory models, not world models. ARCHITECTURE places TWM at gateway profile C. | Name implies a world model; evidence needed on whether prediction can be a memory/capability service rather than a module. | `[FACT-IMPL]` `[HYP]` |
| **TRM** (Tiny Recursive Model) | Iterative reasoning + self-correction; deliberation path | **No implementation.** Heavy reasoning placed at profile C/D in ARCHITECTURE; server submodels listed as planned. | Name implies recursive self-correction; may be a capability hosted by gateway/server rather than a TAR module. | `[FACT-IMPL]` `[HYP]` |

## 3. Responsibility ownership proposal (to be tested in D3/D4)

| Responsibility | Owner candidate | Must NOT own | Rationale / status |
|---|---|---|---|
| Event ingest, agent/timer/turn lifecycle, persistence primitives | `tar-core` | Cognitive policy or reasoning | Existing zero-dep layer `[FACT-IMPL]` |
| Authorization (allowlist), module registry, path routing | `tar-control::tck` + `plane` | Executing a cognitive path | Existing implementation `[FACT-IMPL]` |
| Goal lifecycle and failure semantics | `tar-control::tgm` | Cascading failure to children | ADR-021 `[ADR]` |
| Specialist/resource directory and selection | `tar-control::tmr` | Running the specialist | Existing implementation `[FACT-IMPL]` |
| Bounded local reflex (rules today; optional model later) | `tar-edge-c3::trs` at A/B | Global coordination or long-horizon planning | Existing implementation `[FACT-IMPL]` |
| Latent prediction / anticipation | TBD — capability or gateway service | Authority over local reflex | Unimplemented; needs research (D1) `[HYP]` |
| Iterative reasoning / self-correction | TBD — gateway/server capability | Safety-critical local timing | Unimplemented; needs research (D1) `[HYP]` |
| Cross-node coordination / delegation | TBD — may be property of deployment topology rather than a module | Cognitive content of delegated task | Needs topology analysis (D3) `[HYP]` |

## 4. Boundary questions left open

1. Is "TCK" a kernel (owns execution) or a control plane (routes and authorizes)? Current code says control plane.
2. Does "TRS" remain a rule engine at A, with TinyML only an optional capability at B, or is a new unified reflex abstraction needed?
3. Are TWM and TRM capabilities/services at C/D, or do they need to be modules inside TAR? Evidence from D1/D3 will decide.
4. Should coordination be a separate component at all, or an emergent property of `ControlPlane::route()` across nodes? D3 will compare topologies.
5. Does any proposed name imply a responsibility MOSAIC does not need? Explicitly evaluate in D4 recommendation.

No API, wire format, or firmware protocol is defined here by design. See D5 for conceptual contracts only.
