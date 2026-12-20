# Source Register — Architecture Discovery Package

**Status:** Proposed / Discovery. This register backs D1 and D6. Sources were fetched 2026-12-21; publication dates are given where available. Web search returned HTTP 402 during this pass; all hard numbers came from directly fetched vendor documents via a text proxy for PDFs. No community posts were used for hard numbers.

| ID | Source | Date | Supports | Type |
|---|---|---|---|---|
| S1 | [ESP32-C3 Series Datasheet v2.5](https://www.espressif.com/documentation/esp32-c3_datasheet_en.pdf) (text proxy: `https://r.jina.ai/https://www.espressif.com/sites/default/files/documentation/esp32-c3_datasheet_en.pdf`) | 2026-11-11 | 400 KB SRAM / 16 KB cache / 8 KB RTC FAST / 384 KB ROM, 4–8 MB flash, 160 MHz RV32IMC, CoreMark 483.27, 5 µA deep / 130 µA light / 23–28 mA modem-sleep, Wi-Fi 150 Mbps, BLE 5 | Vendor datasheet |
| S2 | [ESP-IDF Sleep Modes — ESP32-C3](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/system/sleep_modes.html) | latest, accessed 2026-12-21 | Deep/light sleep semantics, radios powered down, connections not maintained, wake sources, stack-in-internal-RAM rule, flash DPD <1 µA / standby 10–30 µA | Vendor doc |
| S3 | [ESP-IDF Heap Memory Allocation — ESP32-C3](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/system/mem_alloc.html) | latest, accessed 2026-12-21 | Per-task stacks from heap, DRAM/IRAM/D-IRAM heaps, `xTaskCreateStatic()` alternative | Vendor doc |
| S4 | [ESP-IDF ESP-NOW — ESP32-C3](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/network/esp_now.html) | latest, accessed 2026-12-21 | 1 Mbps, 250/1470 B payloads, CCMP, 20 peers / ≤17 encrypted, STA-only sleep, high-priority callbacks | Vendor doc |
| S5 | [ESP-IDF RF Coexistence — ESP32-C3](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-guides/coexist.html) | latest, accessed 2026-12-21 | Shared RF TDM, ~50% airtime each when Wi-Fi+BLE connected, >100 ms period, unstable combinations | Vendor doc |
| S6 | [ESP32-S3 Series Datasheet v2.2](https://www.espressif.com/documentation/esp32-s3_datasheet_en.pdf) (text proxy) | 2026-03-05 | 512 KB SRAM, 16 KB RTC, 384 KB ROM, flash/PSRAM variants, 240 MHz dual LX7 + SIMD/FPU + ULP, 7/8 µA deep, 18–190 µA ULP, modem-sleep mA | Vendor datasheet |
| S7 | [Espressif ESP32-S3 product page](https://www.espressif.com/en/products/socs/esp32-s3) | ©2026, accessed 2026-12-21 | Vector-instruction AI acceleration via ESP-DSP/ESP-NN, octal SPI flash/PSRAM, BLE Coded PHY + 2 Mbps | Vendor page |
| S8 | [ESP-IDF Memory Types — ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/memory-types.html) | latest, accessed 2026-12-21 | DRAM/IRAM/IROM/DROM, RTC SLOW retention, `__NOINIT_ATTR`, DMA buffer guidance | Vendor doc |
| S9 | [LiteRT for Microcontrollers overview](https://www.tensorflow.org/lite/microcontrollers/overview) | accessed 2026-12-21 | ~16 KB core runtime, no OS/stdlib/dynamic allocation, C++17/32-bit, ESP32 port, op/device limits, no on-device training | Vendor doc |
| S10 | [Espressif esp-tflite-micro README — Performance Comparison](https://github.com/espressif/esp-tflite-micro#performance-comparison) | accessed 2026-12-21 | Person-detection `invoke()`: C3 3355→426 ms @160 MHz, S3 2300→54 ms @240 MHz (with ESP-NN) | Vendor-published measurement |
| S11 | [ESP-IDF ESP-MQTT — ESP32-C3](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/protocols/mqtt.html) | latest, accessed 2026-12-21 | MQTT v5.0, TLS/certificate bundle examples, separate component from v6.0 | Vendor doc |
| S12 | [Espressif ESP32-C3 product page](https://www.espressif.com/en/products/socs/esp32-c3) | ©2026, accessed 2026-12-21 | 400 KB RAM, 160 MHz, Wi-Fi + BLE 5 LE, secure boot / flash encryption | Vendor page |

## Research sources (architecture, R1–R20)

| ID | Source | Date / version | Supports | Type |
|---|---|---|---|---|
| R1 | [I-JEPA](https://arxiv.org/abs/2301.08243) | v1 2023-01-19; v3 2023-04-13; ICCV 2023 | Latent prediction objective; ViT-H/14, 16 A100 <72 h | Paper |
| R2 | [V-JEPA](https://arxiv.org/abs/2404.08471) | 2024-02-15 | Video feature prediction, frozen backbone, 2M videos | Paper |
| R3 | [V-JEPA 2](https://arxiv.org/abs/2506.09985) | 2025-06-11 | >1M h video, 8B scale, robot planning | Paper |
| R4 | [V-JEPA 2.1](https://arxiv.org/abs/2603.14482) | 2026-03-15; v3 2026-06-11 | Dense predictive loss, world-model framing | Paper |
| R5 | [V-JEPA Policy](https://arxiv.org/abs/2609.37250) | 2026-09-29; v2 2026-10-10 | Frozen predictor + action expert, 0.9B params | Paper |
| R6 | [World Models](https://arxiv.org/abs/1803.10122) | 2018-03-27; NeurIPS 2018 | Compressed state + compact policy, dream training | Paper |
| R7 | [Predictive coding in visual cortex (Rao & Ballard)](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=TITLE%3A%22Predictive%20coding%20in%20the%20visual%20cortex%22&resultType=core&format=json) | 1999-01; DOI 10.1038/4580 | Predictions in feedback, residuals in feedforward | Paper abstract (Europe PMC) |
| R8 | [Predictive coding under free-energy principle (Friston & Kiebel)](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:19528002&resultType=core&format=json) | 2009-05; DOI 10.1098/rstb.2008.0300 | Hierarchical dynamical models, trajectory prediction | Paper abstract |
| R9 | [H-JEPA / autonomous intelligence (Dawid & LeCun)](https://arxiv.org/abs/2306.02572) | 2023-06-05; J. Stat. Mech. 2024 104011 | Hierarchical JEPA proposal | Paper/notes |
| R10 | [LiteRT for Microcontrollers](https://www.tensorflow.org/lite/microcontrollers) | accessed 2026-12-20 | ~16 KB core, no OS/alloc, ESP32, no on-device training | Official docs |
| R11 | [MCUNet](https://arxiv.org/abs/2007.10319v2) | 2020-07-20; NeurIPS 2020 spotlight | MCU memory 2–3 orders below phones; co-design | Paper |
| R12 | [Edge Intelligence survey](https://arxiv.org/abs/1905.10083) | 2019-05-24; Proc. IEEE | Edge training/inference placement | Survey |
| R13 | [Chain-of-thought prompting](https://arxiv.org/abs/2201.11903) | 2022-01-28; v6 2023-01-10 | Reasoning emergence in large models; 540B example | Paper |
| R14 | [Apple on-device & server foundation models](https://machinelearning.apple.com/research/introducing-apple-foundation-models) | 2024-06-10; updated 2026-09-09 | ~3B on-device, phone-class, larger server model | Official research |
| R15 | [LLM in a flash](https://arxiv.org/abs/2312.11514) | 2023-12-12; ACL 2024 | Flash streaming up to 2× DRAM | Paper |
| R16 | [NIST Fog Computing Conceptual Model](https://www.nist.gov/publications/fog-computing-conceptual-model) | 2018-03-14; updated 2018-11-10 | Fog/mist decentralization | Official standard |
| R17 | [Gateway Routing Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/gateway-routing) | updated 2026-11-19 | Routing, SPOF/bottleneck warning | Official doc |
| R18 | [Publisher-Subscriber Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber) | updated 2026-11-16 | Broker decoupling, offline retention, caveats | Official doc |
| R19 | [Azure Well-Architected reliability principles](https://learn.microsoft.com/en-us/azure/well-architected/reliability/principles) | updated 2026-03-17 | Graceful degradation, SPOF, lean critical path | Official doc |
| R20 | [Contract Net Protocol (Smith)](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/TC.1980.1675516) | 1980-12 | Historical distributed task allocation | Metadata only |

## MOSAIC internal sources (not external research)

| ID | Source | What it supports |
|---|---|---|
| M1 | `tar-runtime/crates/tar-control/src/{tck,tgm,tmr,plane}.rs` @ `8887661` | Existing TCK/TGM/TMR/ControlPlane implementation (D2) |
| M2 | `tar-runtime/crates/tar-edge-c3/src/trs.rs` @ `8887661` | Existing rule-based TRS (D2) |
| M3 | `ecosystem/docs/DESIGN-DECISIONS.md` | ADR-011/012/014/016/017/020/021 (D2, D5, D7) |
| M4 | `ecosystem/docs/ARCHITECTURE.md` | Profiles A/B/C/D, module map, three cognitive paths (D2, D6) |
| M5 | `experiments/tnr_tnm` | TNR/TNM reference-model scope (D2, D6) |

## Evidence-level rule reminder

`[spec]`/`[vendor-meas]` describe what the vendor states or measured, not MOSAIC measurements. `[est]` and `[inf]` are our reasoning. Phase 3B physical evidence is not reused as Phase 3C/3C-discovery evidence. No emulator result appears here.
