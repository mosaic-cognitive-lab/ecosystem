# Status & Hasil Fase 2B (2026-12-20)

Ringkasan milestone, tes, verifikasi properti, bukti hardware/emulator, dan review untuk Fase 2B: **`tar-edge-c3` (ESP32-C3)** dan eksperimen memori **`TNR`/`TNM`**.

## Repositori

| Repo | Isi | Path penting |
| :--- | :--- | :--- |
| [ecosystem](https://github.com/mosaic-cognitive-lab/ecosystem) | Dokumen, diagram, roadmap, status & review | `AGENT.md`, `docs/`, `images/` |
| [tar-runtime](https://github.com/mosaic-cognitive-lab/tar-runtime) | Workspace Rust: `tar-core`, `tar-wire`, `tar-store-host`, `tar-edge-c3` | `crates/`, `verify/`, `scripts/`, `demo.html` |
| [experiments](https://github.com/mosaic-cognitive-lab/experiments) | Model referensi PC `TNR`/`TNM` | `tnr_tnm/` |

## Milestone

| Fase | Status | Kriteria lulus |
| :--- | :--- | :--- |
| Fase 0 - Dokumentasi & review 6 gambar | Selesai | `AGENT.md`, `docs/*.md`, `images/` |
| Fase 1 - `tar-core` `#![no_std]` zero-heap | Selesai | 7 tes konformansi; `cargo check --target riscv32imc-unknown-none-elf` |
| Fase 2A - `tar-wire` + `tar-store-host` | Selesai | 4 + 3 tes; WAL tail-truncation, restart, kompaksi |
| Fase 2B - `tar-edge-c3` + `TNR`/`TNM` | **Selesai** | Lihat hasil tes, properti, dan bukti di bawah |
| Fase 3 - Fondasi kontrol & TGM produksi | **Selesai** (3A/3B/3C) | 3A: `tar-control` (`TCK`, `TGM`, `TMR`, `ControlPlane`); 3B: kontrak ADR-021, ditutup oleh pemilik proyek; 3C: 9 tes konformansi permanen, 70 tes workspace. Jalur kognisi nyata `TRS`/`TWM`/`TRM` tidak termasuk penutupan ini. |
| Fase 4 - Distribusi DCS | Belum mulai | `tar-store-flash`, MQTT/ESP-NOW, sensor ADC, `TAR-Server` |
| Fase 5 - `TCL` / RSI | Belum mulai | Validasi pengalaman, versioning, rollback |

Rincian gerbang per fase ada di [ROADMAP.md](ROADMAP.md); keputusan ada di [DESIGN-DECISIONS.md](DESIGN-DECISIONS.md) (ADR-016, ADR-017, ADR-018).

## Hasil Tes

### Rust (`tar-runtime`)

| Suite | Jumlah | Hasil |
| :--- | ---: | :--- |
| `tar-core` konformansi (`tar0_conformance`) | 7 | lulus |
| `tar-wire` (TCMP v0.1 + CRC32) | 4 | lulus |
| `tar-store-host` (`wal_recovery`) | 3 | lulus |
| `tar-edge-c3` perilaku (`edge_behaviour`) | 14 | lulus |
| `tar-edge-c3` properti (`properties`) | 6 | lulus |
| **Total** | **34** | **lulus** |

- `cargo test --workspace`: 34 lulus, 0 gagal.
- `cargo check -p tar-edge-c3 --target riscv32imc-unknown-none-elf`: lulus.
- `python scripts/check_phase2b.py` (dari root repo `tar-runtime`): 3 dari 3 cek lulus (Rust workspace, properti edge, cek RISC-V); langkah tes Python ditandai `[skip]` karena repo `experiments` terpisah. Di workspace integrasi historis/monorepo (dengan `experiments/tnr_tnm/tests` tersedia): 4 dari 4 lulus.
- `cargo run -q -p tar-edge-c3 --example edge_demo`: 10 sampel, 2 alert, 2 frame TCMP 88 byte ter-decode, `SleepUntil` pulih lintas restart.

> Rekonsiliasi angka 61 / 67 / 70 tes (baseline, eksperimen Fase 3B, konformansi Phase 3C) ada di [TEST-COUNT-PROVENANCE.md](TEST-COUNT-PROVENANCE.md). Ketiganya berasal dari revisi berbeda dan tidak dijumlahkan.

### Python (`experiments`)

- `python -m unittest discover -s tnr_tnm/tests`: **30 tes lulus**.
- `python tnr_tnm/run_experiments.py`: deterministik untuk seed `0..4`; `results.json` identik dengan yang di-commit.
- Hasil utama:
  - TNR kapasitas recall 1.000 untuk 2/4/8/16 slot; overload 2x = 0.500; footprint 532 byte (4x32).
  - TNR gating 1.000 (gate 0.1) vs 0.000 (gate 1.0).
  - TNM prediksi akurasi 0.995 (min 0.992, max 1.000) vs baseline 0.0417; 21.6 entri jarang, 173 byte logis vs 2.304 byte dense (vocab 24).
  - TNM lupa: decay 0.75 habis di langkah 20; decay 0.95 bertahan (16 entri, akurasi 1.000, retained mass 0.2146 di langkah 30).

Detail: [`tnr_tnm/results.md`](https://github.com/mosaic-cognitive-lab/experiments/blob/main/tnr_tnm/results.md) dan [`results.json`](https://github.com/mosaic-cognitive-lab/experiments/blob/main/tnr_tnm/results.json).

## Verifikasi Properti (`tar-runtime/verify/ledger.tsv`)

- **8 aturan `holds`**: 6 properti exhaustive Rust (`state`, `transition`, `precondition`, `postcondition`, `invariant`, `liveness`) + 2 properti sampled Python (`tnr-gate-invariant`, `tnm-decay-transition`).
- Setiap aturan membunuh **1 dari 1** cacat tertanam (100%); output mutasi di `verify/mutation/`, run gagal di `verify/red/`, edit cacat di `verify/edits/`.
- **8 file waived** (glue/presentasi, bukan logika state): `examples/edge_demo.rs`, `src/bin/firmware.rs`, `src/lib.rs`, `src/trace.rs`, `experiments/tnr_tnm/__init__.py`, `run_experiments.py`, `scripts/check_phase2b.py`, `scripts/render_demo.py`.

> Catatan: ledger berasal dari workspace integrasi historis (monorepo); dua baris Python menunjuk path `experiments/tnr_tnm/...` yang di repo `experiments` menjadi `tnr_tnm/...`.

## Bukti Hardware & Emulator

| Bukti | Lokasi | Isi |
| :--- | :--- | :--- |
| Trace emulator lengkap | [`crates/tar-edge-c3/evidence/edge-trace-full.txt`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-edge-c3/evidence/edge-trace-full.txt) | ESP-EMU v1.5.0 chip `esp32c3`: banner, 10 sampel, 2 alert TCMP 88 byte + decode, `SleepUntil`, `rst:0x5 (DSLEEP)`, `rtc_ms=1535`, `wake_cause_timer=true`, marker RTC `0x54415245`, `wake_at_utc_ms=1700000002000` |
| Screenshot emulator | `crates/tar-edge-c3/evidence/edge-trace-wake.png`, `edge-cold-boot-top.png`, `edge-wake-bottom.png` | Tampilan emulator saat cold boot dan wake |
| Serial board COM3 | `crates/tar-edge-c3/evidence/com3-serial.txt`, `com3-reopen.txt` | Cold-boot trace lengkap + 2 alert + `SLEEP_UNTIL` pada board fisik |
| Re-enumerasi USB board | `crates/tar-edge-c3/evidence/com3-pnp-wake.txt` | COM3 hilang ~500 ms lalu muncul lagi ~2283 ms setelah deep sleep |
| Wake UART langsung di board | [`crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-wake-uart.txt`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/161746610c0d098b3f56bc5e5f68e10896af80ff/crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-wake-uart.txt) (commit `161746610c0d098b3f56bc5e5f68e10896af80ff`) | Post-baseline: `Result: PASS`; heartbeat wake `2/25`–`25/25` dan `idle after wake` tertangkap via Win32 `CreateFile` dengan DTR/RTS disabled (tanpa reset saat buka), setelah USB drop/re-enum. Raw trace tidak memuat `1/25`. Terikat pada commit `1617466`, bukan `blob/main` yang bisa bergerak |

Batas jujur: wake UART kini **tertangkap** pada commit `161746610c0d098b3f56bc5e5f68e10896af80ff` (lihat baris di atas). Catatan lama "belum tertangkap" berlaku hanya untuk revisi Fase 2B (2026-12-20), sebelum pembaca no-reset dibuat; membuka COM3 dengan cara lama tetap mengirim `USB_UART_CHIP_RESET` (rst 0x15). Urutan wake di revisi Fase 2B dibuktikan di emulator dan transisi USB PnP. Tidak ada Wi-Fi/MQTT, tidak ada `tar-store-flash`, sensor masih feed sintetis.

## Review

- Status: **UNREVIEWED** - tidak ada model/judge kedua yang dapat dihubungi (`100x review-call` mengembalikan `via: none`, `configured: false`; probe `codex` gagal jaringan, `claude` menolak model `auto`).
- Self-review tertulis: [REVIEW-PHASE-2B.md](REVIEW-PHASE-2B.md).
- Temuan minor yang tetap ada: wake UART COM3 tidak tertangkap; halaman demo di ponsel perlu scroll singkat; `cargo fmt --check`/clippy workspace menandai isu lama di crate lain (`tar-core/src/in_memory.rs:199`, `tar-core` sengaja tidak diubah); property suite memakai 2 seed sementara runner eksperimen memakai 0..4.
- Tidak ada temuan blocker/major dalam pembacaan sendiri; klaim "lulus review" tetap terbatas pada self-review.

## Langkah Berikutnya

1. Perluas eksperimen: knob CLI `--seeds`, `--slots`, `--vocab` untuk menyesuaikan angka TNR/TNM tanpa edit kode.
2. Ganti feed sensor sintetis dengan adapter ADC/sensor di firmware, validasi di board fisik.
3. Bangun `tar-store-flash` (`embedded-storage` + `sequential-storage` + CRC32) dengan uji power-cut host, lalu sambungkan ke firmware.
4. Tambah sensor/aktuator nyata dan jaringan (MQTT/ESP-NOW) untuk Fase 4; siapkan `TAR-Server` dan konformansi lintas node.
