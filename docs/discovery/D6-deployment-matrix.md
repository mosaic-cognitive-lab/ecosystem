# D6 — Deployment Matrix and Feasibility

**Status:** Proposed / Discovery. Numbers are vendor specifications or vendor-published measurements, clearly labeled; no MOSAIC hardware measurement was performed in this discovery.

See [SOURCES.md](SOURCES.md) for the numbered source register. Evidence labels: `[spec]` vendor datasheet/doc, `[vendor-meas]` benchmark published by the named vendor (single-author), `[est]` estimate with reasoning, `[inf]` inference from cited sources, `[hyp]` unverified hypothesis.

## 1. Resource envelope by tier

| Tier | RAM / flash | CPU / accelerator | Sleep floor | Always-on class | Source |
|---|---|---|---|---|---|
| ESP32-C3 | 400 KB SRAM (16 KB cache), 8 KB RTC FAST retained in deep sleep, 384 KB ROM; 4/8 MB in-package flash | Single-core RV32IMC @160 MHz, no SIMD/FPU/ULP listed | 5 µA deep / 130 µA light modem-sleep 23–28 mA | `[spec]` S1,S2,S12 |
| ESP32-S3 | 512 KB SRAM, 16 KB RTC (8 FAST+8 SLOW), PSRAM variants 2–16 MB | Dual LX7 @240 MHz, SIMD + single-precision FPU, ULP-RISC-V/FSM | 7–8 µA deep; ULP 18–190 µA | `[spec]` S6,S7,S8 |
| Gateway (RPi-class) | GB-scale `[est — class assumption, no source]` | GHz CPU, no NPU assumed `[est]` | no µA deep-sleep `[est]` | `[est]/[inf]` |
| PC / Mini-PC | GB–tens of GB `[est]` | multicore, optional GPU `[est]` | n/a | `[est]` |
| Optional server | elastic `[est]` | elastic `[est]` | n/a | `[est]` |

## 2. TinyML evidence (vendor-published, not MOSAIC measurement)

| MCU | Reference person-detection `invoke()` | With ESP-NN optimized kernels | Label |
|---|---|---|---|
| ESP32-C3 @160 MHz | 3355 ms | 426 ms | `[vendor-meas]` S10 |
| ESP32-S3 @240 MHz | 2300 ms | 54 ms | `[vendor-meas]` S10 |

- LiteRT Micro core "just fits in 16 KB" on Cortex-M3; no OS, no stdlib, no dynamic allocation; C++17 + 32-bit target required; **no on-device training** `[spec]` S9.
- `[inf]` Without optimized kernels, inference is multi-second and unsuitable for responsive cognition. With ESP-NN, C3 supports low-single-digit-Hz inference and S3 perhaps tens of Hz **for that specific small model only**. `[est]` 1000/54 ≈ 18 Hz is an upper bound from one benchmark, not a throughput guarantee.
- `[inf]` MOSAIC TNR/TNM are Python reference models (ADR-017), not trained networks; converting them to TFLM-supported ops with a fixed arena has no evidence in these sources.

## 3. Responsibility placement

All cells `[inf]` derived from cited RAM/power/latency numbers, not measured MOSAIC results.

| Responsibility | C3 | S3 | Gateway | PC/Mini-PC | Server |
|---|---|---|---|---|---|
| `tar-core` fixed-capacity loop + ADR-021 semantics | feasible | feasible | feasible but unnecessary | simulation only | unsuitable (latency/outage) |
| Event-driven sensing + deep-sleep duty | feasible (8 KB RTC state) | feasible + ULP | conditional (no µA sleep) | unsuitable | unsuitable |
| Low-rate TinyML | conditional (ESP-NN only) | feasible/conditional | feasible | feasible | feasible |
| Continuous vision/audio | unsuitable | conditional (PSRAM) | feasible | feasible | feasible |
| On-device training | unsuitable (no support `[spec]` S9) | unsuitable | conditional | feasible | feasible |
| Broker/model registry/aggregation | unsuitable | conditional | feasible | feasible | feasible |
| Hard real-time actuation | feasible | feasible | conditional (OS jitter) `[inf]` | unsuitable | unsuitable |
| Fleet/long-term storage/retraining | unsuitable | unsuitable | conditional | feasible | feasible |

## 4. Persistent state and stack constraints

- C3: only **8 KB RTC FAST** survives deep sleep; Wi-Fi/BT powered down and connections not maintained in deep sleep `[spec]` S2. `RTC_NOINIT_ATTR` on S3 retains RTC SLOW across deep sleep; `__NOINIT_ATTR` across software restart `[spec]` S8.
- Sleep entry disables cache; the requesting task stack must be in internal RAM, not PSRAM `[spec]` S2.
- ESP-IDF allocates RTOS task stacks from heap by default; `xTaskCreateStatic()` is the static alternative `[spec]` S3.
- `[inf]` MOSAIC's zero-heap `tar-core` is compatible with these constraints, but any TFLM arena and TCP/TLS buffers compete for the same SRAM; `[hyp]` whether TLS+MQTT+TFLM+Wi-Fi coexist on C3 requires measurement.

## 5. Communication

- Wi-Fi 802.11b/g/n up to 150 Mbps 1T1R; BLE 5 LE-only 125 kbps–2 Mbps; single RF time-division — when both connected, ~50% airtime each in >100 ms periods `[spec]` S1,S5.
- ESP-NOW: connectionless, 1 Mbps default, 250 B (v1.0)/1470 B (v2.0), CCMP, 20 peers / ≤17 encrypted, station-only sleep, callbacks in high-priority Wi-Fi task `[spec]` S4. `[inf]` suited to C3→gateway telemetry; app must add ACK/retransmit/sequence handling.
- MQTT v5.0 with TLS examples; component separate from ESP-IDF v6.0 `[spec]` S11. `[inf]` adds TCP/TLS + broker round trips; latency network-dependent, not measured here.

## 6. Evidence limitations and unknowns

This discovery performed **no** MOSAIC hardware or emulator measurement. The following require future validation (not authorized here):

1. Free heap and largest contiguous block on C3/S3 with Wi-Fi+BLE+MQTT/TLS+TFLM loaded together.
2. TFLM arena, peak stack, peak RAM for actual TNR/TNM-derived models.
3. Measured deep-sleep current on the production board (regulator, flash/PSRAM) and wake time.
4. End-to-end sensor→inference→actuation latency and degradation under concurrent radios.
5. MQTT-over-TLS handshake time, RAM, broker RTT on target network.
6. Whether 8 KB (C3)/16 KB (S3) RTC memory suffices for required persistent state.
7. OTA image vs flash budget with two slots on 4 MB C3.
8. ESP-NOW peer/encryption limits vs intended cluster size and ACK overhead.
9. Rust `no_std` sleep integration with stacks guaranteed in internal RAM.
10. Independent reproduction of Espressif's ESP-NN latency numbers — currently single-author vendor measurements.

No claim in this document establishes physical-hardware verification for MOSAIC beyond the Phase 3B ESP32-C3 evidence, which is not reused here.
