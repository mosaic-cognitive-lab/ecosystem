# D8 — Staged Roadmap Proposal (Filling the brief's missing deliverable)

**Status:** Proposed / Discovery. **Not an approved milestone.** No phase is declared by this document.

The discovery brief lists D1–D7 then jumps to D9; its Definition of Done also asks for "ADR candidates and a staged roadmap proposal". This document fills that gap as D8. It is a **proposal only** and must not be copied into `ecosystem/docs/ROADMAP.md` as an accepted milestone without an explicit owner decision.

## 1. Principle for staging

Sequence by evidence maturity, not by component names:

1. Separate responsibilities first (D2).
2. Choose a topology and state-ownership model (D3/D4).
3. Define conceptual contracts and invariants (D5).
4. Validate tier feasibility with sourced numbers (D6).
5. Only then consider ADR candidates (D7) and implementation work.

No implementation stage is authorized here. Every stage below is a **discovery/validation stage**, not a delivery phase.

## 2. Proposed stages

| Stage | Goal | Exit evidence | Owner gate |
|---|---|---|---|
| S0 — Scope lock | Confirm boundaries of this discovery and resolve open questions in D9 | Gate 0 acceptance (already recorded 2026-12-21) | Architecture owner |
| S1 — Responsibility audit | Complete D1/D2 with source traceability | D1/D2 reviewed; facts vs hypotheses labeled | Copilot review |
| S2 — Topology comparison | Complete D3/D4 with at least three materially different alternatives | D3/D4 reviewed; rejected alternatives documented | Copilot review + owner |
| S3 — Feasibility check | Complete D6 with sourced tier numbers and explicit unknowns | D6 reviewed; no invented benchmarks | Copilot review |
| S4 — Decision package | Complete D7 ADR candidates (all Proposed) and consolidated recommendation | Gate 3 presentation; owner accepts/rejects/defers | Architecture owner |
| S5 — Only if authorized | Separate brief, plan, and implementation milestone for any accepted design | New explicit authorization; not implied by this document | Architecture owner |

## 3. What this proposal explicitly does not do

- Does not declare Phase 5, 6, or any new phase.
- Does not modify `ecosystem/docs/ROADMAP.md`.
- Does not create implementation branches, crates, APIs, firmware, or protocols.
- Does not treat a review verdict as architecture acceptance.
- Does not assume TRS/TWM/TRM/TCK must become four subsystems.

## 4. Relationship to Phase 3C

Phase 3C (TGM production conformance) is closed. Its Definition of Done already states that cognitive architecture discovery requires a separate brief — this package is that separate discovery, not a continuation of 3C. No acceptance criterion of 3C is reopened here.
