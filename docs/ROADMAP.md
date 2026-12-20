# Peta Jalan Implementasi (Roadmap)

Peta jalan ini menyelaraskan evolusi ekosistem [TCS × DCS × TAR](ARCHITECTURE.md) dengan gerbang milestone `M0–M7` dari spesifikasi TAR-0 historis, setelah pemilihan **Rust `#![no_std]`** (ADR-011) dan revisi **Profil MCU A–D** (ADR-012). Repositori: [`ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem) (dokumen), [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime) (Rust), [`experiments`](https://github.com/mosaic-cognitive-lab/experiments) (TNR/TNM) - lihat ADR-018.

> **Prinsip gerbang:** milestone selesai bila **kriteria penerimaannya lulus uji**, bukan berdasarkan estimasi tanggal.

```mermaid
flowchart LR
    F0["Fase 0: Docs & Review Gambar (SELESAI)"] --> F1["Fase 1: tar-core no_std (SELESAI)"]
    F1 --> F2["Fase 2: wire + WAL + tar-edge-c3 + TNR/TNM (2B SELESAI)"]
    F1 --> F3["Fase 3: Kontrol & 3 Jalur Kognisi"]
    F2 --> F4["Fase 4: Distribusi DCS (Gateway + ESP32)"]
    F3 --> F4
    F4 --> F5["Fase 5: TCL / RSI & Collective Learning"]
```

---

## Fase 0 — Fondasi Dokumentasi, Review Gambar & Keputusan Bahasa *(Selesai)*
- Dokumentasi inti terpecah di `AGENT.md` + `docs/*.md`.
- 6 gambar di `images/` telah ditinjau & direkonsiliasi ke [ARCHITECTURE.md](ARCHITECTURE.md).
- Baseline `TAR-0` historis (termasuk probe M0 Zero C#) telah dipetakan; arsipnya tidak diubah.
- Keputusan bahasa dikunci: **Rust `#![no_std]`** (`tar-core`), `C/C++` hanya untuk FFI SDK vendor bila perlu, `Python` opsional untuk eksperimen neural Fase 2.

## Fase 1 — `tar-core` Rust `#![no_std]` & Kontrak Dasar *(Selesai)*
- `crates/tar-core` zero-dep, `#![no_std]`, `#![forbid(unsafe_code)]`: 7/7 uji konformansi lulus & `cargo check --target riscv32imc-unknown-none-elf` lulus.

## Fase 2 — Store Persisten, Crash Recovery, Edge & Eksperimen Memori *(Fase 2B Selesai 2026-12-20 - selaras M2 & riset TNR/TNM)*
- **Sub-jalur A (Wire & Host Store - Selesai):**
  - `crates/tar-wire` (`#![no_std]`, zero-dep): codec biner `TCMP` v0.1 + CRC32 IEEE 802.3 bersama untuk Host & MCU (4 tes).
  - `crates/tar-store-host` (zero-dep): **append-only Binary WAL + CRC32** (ADR-015) dengan pemulihan *tail-truncation*, *crash-injection test*, dan kompaksi snapshot (3 tes).
- **Sub-jalur B1 (Edge C3 - Selesai untuk Fase 2B, ADR-016):**
  - `crates/tar-edge-c3`: library `#![no_std]` TRS threshold/hysteresis, alert TCMP `payload_type=0x0101` (frame 88 byte), runtime `SleepUntil` di atas `tar-core`, perencana deep sleep; firmware `esp-hal 1.2.3` di balik feature `firmware` (14 tes perilaku + 6 tes properti).
  - Bukti: 6 properti exhaustive Rust di `verify/ledger.tsv` + 2 properti sampled Python (8 `holds`, semua mutasi 1/1 tertangkap); ESP-EMU v1.5.0 (DSLEEP wake, `wake_at_utc_ms=1700000002000`); board COM3 cold-boot trace + re-enumerasi USB setelah deep sleep (lihat [tar-edge-c3 README](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-edge-c3/README.md)).
- **Sub-jalur B2 (Flash MCU & Riset Memori Kognitif):**
  - Adapter `tar-store-flash` (`embedded-storage` + **`sequential-storage`** + CRC32) untuk **ESP32-C3** - belum dibuat (stretch Fase 2B di-drop).
  - Eksperimen `TNR` & `TNM` di PC - **referensi kecil deterministik selesai** (`tnr_tnm/` di [repo experiments](https://github.com/mosaic-cognitive-lab/experiments), ADR-017): **30 tes `unittest`**, `results.json`/`results.md`; bukan arsitektur final.
  - Sisa riset: sensor ADC nyata, tulis flash dari firmware, dan eksperimen TNR/TNM dengan model terlatih/data eksternal.
- Ringkasan hasil & review: [STATUS-PHASE-2B.md](STATUS-PHASE-2B.md), [REVIEW-PHASE-2B.md](REVIEW-PHASE-2B.md). Total: **34 tes Rust + 30 tes Python** lulus, `python scripts/check_phase2b.py` 4/4.

## Fase 3 — Kontrol & Tiga Jalur Kognisi *(selaras M4–M6 di Profil C)*
- **Irisan 3A - Kontrol inti (selesai 2026-12-20):** crate `tar-control` di repo [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime) berisi `TCK` v1 (policy immutable default-deny, registry modul + lifecycle, routing tiga jalur), `TGM` v1 (goal/sub-goal, prioritas, progres), `TMR` v1 (katalog spesialis + seleksi resource deterministik), dan `ControlPlane` terintegrasi; 27 tes + 3 properti. Desain dan evidence: [PHASE-3A-CONTROL-CORE.md](PHASE-3A-CONTROL-CORE.md). Review: judge independen `nvidia/qwen/qwen4-35b-a3b` round 1 tidak siap, setelah perbaikan round 2 menyatakan siap (3 minor dokumentasi sudah dibereskan).
- Berikutnya: `TCK`/`TGM`/`TMR` diperluas, `TRS` (aturan cepat di A/B + TinyML di B), `TWM` (prediksi laten / JEPA di C), `TRM` (reasoning iteratif + `TNR`/`TNM` di C/D).
- Adapter provider eksternal/LLM di belakang batas *untrusted data* + outbox `InvocationId` idempoten (M6).

## Fase 4 — Distribusi DCS (`TAR-Server` Gateway + `TAR-Edge` ESP32) *(selaras M7)*
- **Profil A (`ESP32-C3`):** `tar-edge-c3` sudah ada (TRS + alert TCMP + `SleepUntil` + RTC Deep Sleep, UART, tanpa jaringan); sisa untuk Fase 4: `sequential-storage` (flash), `MQTT`/ESP-NOW, dan sensor nyata.
- **Profil B (`ESP32-S3`):** tambah toolchain `xtensa-esp32s3-none-elf` (`espup`), integrasi opsional TinyML (`TRS`) & `TNM-lite`.
- **Profil C (Gateway RPi 5 / PC):** broker `MQTT`, `TAR-Server` (Rust `std`), `TDE` delegasi & fallback lokal saat offline, dashboard HTTP lokal, *conformance test* lintas node (`PC ↔ ESP32`).

## Fase 5 — Adaptasi Terkontrol (`TCL` / RSI) & Visi 2030–2032
- Pipeline validasi pengalaman sebelum masuk `TCL`.
- *Versioning*, evaluasi regresi otomatis, dan *rollback* deterministik.
- *Collective learning* lintas node & arsip eksperimen yang *model-agnostic*.
- Opsional: sinkronisasi cloud (`MQTT/HTTPS`) dan evaluasi backend opsional (`LangGraph`/`MAF`) tanpa *lock-in*.

---

## Keputusan yang Sudah Dikunci & Inventaris Hardware

- **Protokol (ADR-010):** **`TCMP`** (*Tiny Cognitive Message Protocol*).
- **Store Host (ADR-015):** **Binary Append-Only WAL + CRC32** (zero-dep, tercepat & tanpa overhead C/SQLite).
- **Inventaris Board Fisik:** `ESP32-C3` *(prioritas uji pertama)*, `ESP32-DevKitC`, `ESP32-S3`.
- **Git:** tiga repo GitHub org `mosaic-cognitive-lab`: [`ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem), [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime), [`experiments`](https://github.com/mosaic-cognitive-lab/experiments) (ADR-018).
