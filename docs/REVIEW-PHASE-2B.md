# Self-review Fase 2B (Tahap 6)

Status review: **UNREVIEWED**. `100x review-call --json` mengembalikan `via: none`, `configured: false`. Probe langsung sebelumnya: `codex.cmd exec` macet pada `ERROR: Reconnecting... waiting for network`; `claude -p` mencetak `[claude-code:unrecognized_model] {"model":"auto","query_source":"sdk"}`. Tidak ada model kedua yang menilai run ini. Isi di bawah adalah pemeriksaan tertulis dari pembangun.

## Catatan tata kelola (audit P2)

- **Dua status dipisah** di [PHASE-2B-REVIEW-ARTIFACT.md](PHASE-2B-REVIEW-ARTIFACT.md): *Technical / Evidence Assessment = READY WITH MINOR FINDINGS* dan *Governance Review Status = UNREVIEWED — independent governance closure pending*. Penilaian teknis tidak mengubah status menjadi ACCEPTED/CLOSED.
- Status review tetap **UNREVIEWED**: self-review tertulis ini belum dinilai model/judge kedua; `100x review-call --json` masih `via: none`, `configured: false`. Sesuai AGENTS.md, model judge tidak diisi tanpa persetujuan owner.
- Rencana review independen yang **di-usulkan, belum dijalankan** ada di [INDEPENDENT-REVIEW-PLAN-PHASE2B.md](INDEPENDENT-REVIEW-PLAN-PHASE2B.md).
- Verifikasi independen di Phase 3C adalah pemeriksaan **terpisah dan terbatas** hanya untuk MF-01/MF-02 (lihat [PHASE-3C-CLOSURE.md](PHASE-3C-CLOSURE.md)); itu **bukan** review Fase 2B dan tidak mengubah status UNREVIEWED di sini.

## Klaim dua modul dan lokasi buktinya

1. **Modul 1 - `crates/tar-edge-c3`** ([repo tar-runtime](https://github.com/mosaic-cognitive-lab/tar-runtime))
   - TRS threshold/hysteresis, TCMP alert encode/decode (CRC32), durable `SleepUntil` lintas restart store: 14 tes perilaku, 6 tes properti, `verify/ledger.tsv` 6/6 `holds`, 6/6 mutasi tertanam terbunuh.
   - Live di ESP-EMU v1.5.0: [`crates/tar-edge-c3/evidence/edge-trace-full.txt`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-edge-c3/evidence/edge-trace-full.txt) menunjukkan banner, 10 sampel, 2 frame TCMP (88 B) dengan decode, `rst:0x5 (DSLEEP)`, `rtc_ms=1535`, marker `0x54415245`, `wake_at_utc_ms=1700000002000`.
   - Board fisik ESP32-C3 di COM3: cold-boot trace di `crates/tar-edge-c3/evidence/com3-serial.txt`; deep sleep dibuktikan oleh re-enumerasi USB (`com3-pnp-wake.txt`), teks UART wake tidak tertangkap karena membuka COM3 mengirim `USB_UART_CHIP_RESET` - dicatat jujur di README crate.
   - Invarian: library `#![no_std]`, zero-heap, `#![forbid(unsafe_code)]`, hanya bergantung pada `tar-core` + `tar-wire`; firmware di balik feature `firmware`.
2. **Modul 2 - `tnr_tnm`** ([repo experiments](https://github.com/mosaic-cognitive-lab/experiments))
   - Task deterministik ber-seed, 30 tes unittest lulus, `results.json` tereproduksi byte-per-byte.
   - TNR kapasitas 1.000 untuk 2/4/8/16 slot (overload 2x = 0.500); gating 1.000 vs 0.000, 532 B.
   - TNM akurasi 0.995 rata-rata (min 0.992, max 1.000) vs uniform 0.0417; 21.6 dari 576 entri jarang, 173 B vs 2304 B dense; decay 0.75 memangkas semua entri pada langkah 20, decay 0.95 menyisakan 16 entri pada akurasi 1.000, retained mass 0.2146 di langkah 30.
   - Verifikasi properti sampled: `tnr-gate-invariant` dan `tnm-decay-transition` di `verify/ledger.tsv` (masing-masing 1/1 mutasi terbunuh).

## Pemeriksaan setelah polish

- `cargo test --workspace`: 34 tes lulus (7 + 4 + 3 + 14 + 6).
- `cargo check -p tar-edge-c3 --target riscv32imc-unknown-none-elf`: lulus.
- `python scripts/check_phase2b.py`: 4 dari 4 cek lulus di workspace integrasi historis (monorepo); di repo `tar-runtime` sendiri 3 dari 3 cek lulus dengan langkah tes Python `[skip]` (repo `experiments` terpisah).
- `python -m unittest discover -s experiments/tnr_tnm/tests` (workspace integrasi historis/monorepo) / `python -m unittest discover -s tnr_tnm/tests` (repo experiments): 30 tes lulus.
- `100x verify status`: 8 `holds`, 8 file waived.
- `100x shots demo.html --label pass-3 --matrix standard`: 0 broken, 0 weak, 0 info pada 6 viewport; matriks final 15 viewport, 0 broken/weak/info.
- Byte-equality: sampel README edge, digest README, dan `<pre>` di `demo.html` sama dengan stdout nyata.

## Temuan sendiri (bukan model kedua)

- **F1 (minor, tetap):** teks UART wake di COM3 fisik tidak tertangkap karena membuka port me-reset chip; trace emulator mencakup jalur wake lengkap. Didokumentasikan.
- **F2 (minor, tetap):** halaman demo di ponsel perlu scroll singkat untuk mencapai `Result:`; batas font 12px dipertahankan; desktop 1440x900 menampilkan semuanya dalam satu layar.
- **F3 (minor, tetap):** `cargo fmt --check` workspace menandai format lama di crate lain, dan clippy workspace menandai `unnecessary_map_or` di `tar-core/src/in_memory.rs:199`; `tar-edge-c3` sendiri terformat dan tanpa warning. `tar-core` sengaja tidak diubah.
- **F4 (minor, tetap):** property suite default hanya memakai 2 seed; runner eksperimen memakai seed 0..4 secara default.

Tidak ada temuan blocker atau major dalam pembacaan pembangun sendiri. Model kedua tidak melihatnya.
