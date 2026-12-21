# D1 — Architecture Landscape and Prior Art

**Status:** Proposed / Discovery. Every claim carries a source tag and evidence label. Source facts and our interpretation are separated.

Source registers: [SOURCES.md](SOURCES.md) (R = research, S = deployment specs, M = MOSAIC internal).

## 1. Executive summary

The external literature does not define TRS, TWM, TRM, or TCK as four necessary subsystems. It describes a spectrum: authorable rules, small fixed-capacity models, large pretrained latent predictors, and large-model reasoning — plus control-plane plumbing (routing, brokering, reliability) that is conceptually distinct from cognition. `[RESEARCH]` R1–R20. Offline-trained learned representations dominate "world model" and "prediction" work; MCU ML is possible but bounded; documented on-device LLM reasoning is phone-class or larger. `[RESEARCH]` R1,R3,R10,R11,R13,R14.

**Interpretation (not a decision):** names should be assigned after responsibilities and placement are settled, not before. `[REC]`

## 2. Feature prediction / latent "world model" mechanisms

| Claim | Source | Label | Applicability / limit |
|---|---|---|---|
| I-JEPA predicts representations of target blocks from context, without reconstruction; trained ViT-H/14 on 16 A100 <72 h | R1 (2023-01-19) | verified fact + research finding | Training-scale objective; no MCU runtime design; no inference memory/latency published |
| V-JEPA learns video feature prediction; frozen backbone 81.9% Kinetics-400; 2M videos | R2 (2024-02-15) | verified fact + research finding | Temporal latent prediction needs video-scale pretraining; gateway/offline role, not a threshold loop |
| V-JEPA 2: >1M h video, 8B scale aligned with LLM; action-conditioned variant on <62 h robot video, zero-shot on Franka | R3 (2025-06-11) | verified fact | "World model + planning" here is large pretrained; robot hardware ≠ MCU; no footprint in abstract |
| V-JEPA 2.1: dense predictive loss, deep self-supervision | R4 (2026-03-15) | verified fact | No tiny version evidenced |
| V-JEPA Policy: frozen V-JEPA 2.1 encoder with a small action expert | R5 (2026-09-29) | verified fact (abstract); parameter count intentionally omitted because the source abstract does not state unambiguously whether the figure is total combined or trainable-only | Tier-splitting pattern (freeze large predictor, train small head), not MCU implementation; no specific parameter count used as evidence here |
| Predictive coding: feedback carries predictions, feedforward carries residuals; hierarchy | R7 (1999), R8 (2009) | verified fact (abstracts) | General idea of prediction + residual correction; no engineering spec |
| World Models: compressed state → compact policy; train in "dream" | R6 (2018, NeurIPS) | research finding | Compressed state + simple policy conceptually fits tiering; RL environments, no MCU numbers |
| H-JEPA framed as building block for autonomous intelligence | R9 (2023/2024) | verified fact (proposal) | Research proposal; no small-device path |

**Interpretation:** state owned by these mechanisms is a learned latent representation trained offline. MOSAIC's TRS threshold state and TNR/TNM slot state (M2, M5) are not the same kind of state; importing "world model" expectations into a tiny associative memory is a terminology risk (D9 R3). `[HYP]` `[REC]`

## 3. Fast reaction: rules vs TinyML

| Claim | Source | Label | Applicability / limit |
|---|---|---|---|
| LiteRT Micro core fits ~16 KB on Cortex-M3; no OS, stdlib, or dynamic allocation; ESP32 port; no on-device training | R10 / S9 | verified fact | Compatible with `no_std`/no-heap style; 16 KB is runtime core, not app footprint |
| MCUNet: MCU memory 2–3 orders below phones; >70% ImageNet top-1 via co-design; v2 4.8× memory reduction | R11 (2020) | verified fact + author-reported result | Adding a model is a memory/latency/energy co-design project; not reproduced here |
| Vendor benchmark: person-detection `invoke()` C3 3355→426 ms, S3 2300→54 ms with ESP-NN | S10 | vendor-published measurement | One small model; no MOSAIC hardware measurement |
| Edge Intelligence survey: placement across tiers is a recognized axis, field immature | R12 (2019) | verified fact | No rule-vs-model cutoff criterion |

**Hypothesis (not sourced as a universal rule):** a rule engine suffices when the signal is low-dimensional, semantics authorable, and false positives cheap; a model is warranted for raw high-dimensional inputs or hand-unspecifiable boundaries. MOSAIC's centi-degree samples (M2) fit the former. `[HYP]` Must be validated per signal.

## 4. Deliberation on constrained devices vs delegation

| Claim | Source | Label | Applicability / limit |
|---|---|---|---|
| Chain-of-thought elicits intermediate reasoning; emergent in sufficiently large models; 540B example | R13 (2022/2023) | research finding | LLM-style deliberation is a large-model phenomenon; no MCU claim |
| Apple ~3B on-device model, 2/4-bit mix, ~30 tok/s iPhone 15 Pro, larger server model behind Private Cloud Compute | R14 (2024) | verified fact | Smallest documented production on-device LLM is phone-class; harder work delegated to server |
| LLM-in-a-flash streams parameters from flash, up to 2× DRAM | R15 (2023/2024) | research finding | Addresses GB-class DRAM/flash, not kilobyte-scale MCU runtime |

**Interpretation:** delegation of hard reasoning to a more capable node is an established pattern; MCU-side fallback remains deterministic local behavior. `[REC]` Sources do not prescribe fallback semantics or protocol.

## 5. Coordination, brokering, degraded mode, SPOF

| Claim | Source | Label | Applicability / limit |
|---|---|---|---|
| NIST fog/mist conceptual model: decentralize apps/management/analytics into network | R16 (2018) | verified fact | Tiered hierarchy is a standard conceptual model; not a control algorithm |
| Gateway routing: single endpoint, L7 routing; explicit SPOF/bottleneck warning | R17 (updated 2026-11) | verified fact | Routing ≠ cognition; SPOF applies if all cognition requires gateway |
| Pub/sub broker decouples parties, retains messages when receivers offline, isolates faults; ordering/size caveats; may not suit few consumers | R18 (updated 2026-11) | verified fact | TCMP alert frames map to events; "few consumers" caveat relevant |
| Reliability principles: graceful degradation, isolate faults, critical path lean, redundancy, add components only if they help | R19 (updated 2026-03) | verified fact | Supports local degraded operation; warns against over- and under-engineering |
| Contract Net Protocol — historical peer task allocation | R20 (1980) | verified fact (metadata only) | Historical primary source; abstract gated, no performance verified |

**Interpretation:** routing/scheduling/brokering is plumbing without reasoning semantics; keeping control plane separate from specialist computation is supported, but TCK's boundary must be decided inside MOSAIC. `[REC]`

## 6. Terminology risk

Acronyms are labels, not specifications. The sources use distinct terms (reflex/rule, feature prediction, world model, latent memory, gateway, broker, control plane) with different state ownership, compute, and failure semantics. `[RESEARCH]` R1–R20 + `[interpretation]`. MOSAIC should assess each proposed name by **what state it owns, where it runs, and how it fails**, not by the name (D9 R1). No external source mentions TRS/TWM/TRM/TCK; no source confirms or refutes the MOSAIC-specific meanings.

## 7. Evidence boundaries

- No source was validated on MOSAIC hardware; no emulator result is treated as hardware evidence (ADR-019).
- Web search returned HTTP 402 in this pass; sources were fetched directly by URL. PDF datasheets were read through a text proxy. This limits source discovery breadth and is recorded as a limitation.
- Vendor measurements (S10, R14) are single-author and not independently reproduced.
