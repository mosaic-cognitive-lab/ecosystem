# Rencana Review Independen Fase 2B (PROPOSAL — BELUM DIJALANKAN)

> **Status: PROPOSED / NOT STARTED.** Review Fase 2B tetap **UNREVIEWED** (hanya self-review). Tidak ada model/judge kedua yang dikonfigurasi atau dijalankan. Dokumen ini **mengusulkan** proses; ia tidak melakukan review dan tidak mengubah status review. Konfigurasi `100x review-call --json`: `via: none`, `configured: false`. Sesuai AGENTS.md, model judge tidak boleh diisi tanpa persetujuan owner.

## 1. Tujuan

Menyiapkan proses agar klaim hasil Fase 2B dapat dinilai oleh pihak kedua yang benar-benar independen, dengan bukti yang terikat pada commit, perintah, dan keluaran yang dapat direproduksi, sesuai Evidence-Based Release (EBR). Ini adalah rencana, bukan eksekusi, bukan bukti review.

## 2. Ruang lingkup (artefak yang ditinjau)

- `experiments` / `tnr_tnm`: kode, tes, dan hasil (`results.json`, `results.md`) yang berlabel deterministik.
- Entri `verify/ledger.tsv`: 8 properti `holds`, termasuk `tnr-gate-invariant` dan `tnm-decay-transition` serta mutasi yang terbunuh.
- Bukti Rust Fase 2B di `tar-runtime`: `tar-core`, `tar-wire`, `tar-store-host`, `tar-edge-c3`, ditambah `demo.html`, `scripts/check_phase2b.py`, dan `crates/tar-edge-c3/evidence/`.
- Dokumen pendukung di `ecosystem` yang dibaca sebagai konteks: `STATUS-PHASE-2B.md`, `REVIEW-PHASE-2B.md`, `EVIDENCE-BASED-RELEASE.md` (tidak diedit oleh reviewer dalam kapasitas ini).

## 3. Peran reviewer

- Reviewer = model/judge kedua yang **akan ditunjuk oleh owner**. Nama/model sengaja **tidak diisi** di dokumen ini.
- Implementer (Hy4) bukan reviewer independen; self-review tertulis yang sudah ada tidak dihitung sebagai review independen.
- Sebelum review dimulai, owner harus: (a) menunjuk reviewer, (b) mengisi konfigurasi judge melalui jalur yang disetujui, (c) menetapkan tanggal target. Tanpa itu, status tetap **UNREVIEWED**.

## 4. Checklist bukti (untuk diverifikasi reviewer)

### Commit yang dirujuk

| Repo | Commit | Peran |
| :--- | :--- | :--- |
| `ecosystem` | `f288150` | baseline dokumen/status/review Fase 2B |
| `ecosystem` | `a323a6c` | indeks ADR-019 dan koreksi dokumen pasca-baseline |
| `tar-runtime` | `b54454c` | baseline 34 tes Rust, 8 properti `holds`, evidence edge |
| `experiments` | `d603528` | baseline 30 tes Python, `results.json`/`results.md` deterministik |
| `experiments` | `f0018d7` | koreksi rumus footprint TNR pasca-baseline |

Catatan SHA: setiap SHA harus dicek apakah merupakan ancestor `main` di repo masing-masing, dengan working tree `clean`. SHA yang berupa PR-head/off-main wajib diberi label demikian, bukan disajikan sebagai ancestor `main`.

### Perintah dan keluaran yang diharapkan

- `cargo test --workspace` → 34 lulus (7 + 4 + 3 + 14 + 6), 0 gagal.
- `cargo check -p tar-edge-c3 --target riscv32imc-unknown-none-elf` → exit 0.
- `python scripts/check_phase2b.py` → 3/3 di repo `tar-runtime` (langkah tes Python `[skip]`); 4/4 di workspace integrasi historis/monorepo.
- `python -m unittest discover -s tnr_tnm/tests` → 30 lulus.
- `python tnr_tnm/run_experiments.py` → sukses; `results.json`/`results.md` byte-identik dengan baseline.
- `100x verify status` → 8 `holds`, 8 file waived.
- `100x shots demo.html --label pass-3 --matrix standard` → 0 broken/weak/info pada 6 viewport; matriks final 15 viewport, 0 broken/weak/info.
- Byte-equality: cuplikan README edge, digest README, dan `<pre>` di `demo.html` sama dengan stdout nyata.

### Label lingkungan (tidak boleh dicampur)

- `Host Verified`: `cargo test --workspace`, unittest, `check_phase2b.py`, byte-equality.
- `Target Build Verified`: `cargo check --target riscv32imc-unknown-none-elf` (kompilasi silang, **bukan** eksekusi di target).
- `Emulator Verified`: ESP-EMU v1.5.0 — `evidence/edge-trace-full.txt` (banner, 10 sampel, 2 frame TCMP 88 B dengan decode, `rst:0x5 (DSLEEP)`, `rtc_ms=1535`, marker `0x54415245`, `wake_at_utc_ms=1700000002000`).
- `Physical Hardware Verified`: board ESP32-C3 di COM3 — artefak kanonik menurut indeks evidence terbaru: `crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-com3.txt` (cold boot, 2 alert TCMP, `SleepUntil`; commit `b647a32`) dan `crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-wake-uart.txt` (RTC wake langsung via UART heartbeat, commit `1617466`). Artefak historis `com3-serial.txt` dan `com3-pnp-wake.txt` tetap dipertahankan sebagai bukti pendukung pada revisinya, tetapi bukan rename untuk artefak Phase 3B; lihat `crates/tar-edge-c3/evidence/README.md` di `tar-runtime`. Batas jujur: bukti hanya untuk board COM3 yang disebut, bukan board lain; emulator tidak dipakai sebagai bukti hardware.
- Toolchain: `rustc`/`cargo` (versi tercatat di evidence repo), Python 3.15.2, numpy 2.5.5, host Windows.

### Caveat provenansi lintas-fase (informasional, di luar ruang lingkup Fase 2B)

Dicatat saat audit P2; lihat `EVIDENCE-BASED-RELEASE.md`: ADR-021 pernah mengutip `a18ba49`/`957a83d` (off-main); kini ADR-021 berada di `main` via PR #10 `1295703`. Dokumen bukti `tar-runtime` mengutip `a377b4e` (PR-head, bukan ancestor `main`); anchor hardware `1e4ebaa`/`b647a32` dan anchor tes `8887661`/`bdc3733` disjoint. Artefak historis ini diberi label, bukan dihapus, dan tidak boleh dipakai sebagai bukti fase lain tanpa pelabelan ulang.

## 5. Target date (proposal)

**Owner yang menetapkan.** Belum ada tanggal yang disepakati; dokumen ini tidak menjalankan atau menjadwalkan apa pun.

## 6. Kriteria masuk (entry)

- Semua SHA dan perintah di checklist dapat di-resolve di repo masing-masing dengan working tree `clean`.
- Reviewer kedua telah ditunjuk owner dan dikonfigurasi; akses baca ke tiga repo tersedia.
- Ruang lingkup dan batas (`hardware` vs `emulator`) disetujui owner.

## 7. Kriteria keluar (exit)

- Reviewer menghasilkan temuan tertulis yang memuat identitas reviewer, model/judge, SHA yang ditinjau, tanggal, dan kelas temuan (Blocker / Major / Minor).
- Setiap temuan diberi status (open/closed) disertai bukti perbaikan pada commit baru; perubahan source memicu rerun sesuai aturan EBR.
- Status boleh diusulkan naik menjadi `REVIEWED` **hanya jika** reviewer kedua benar-benar menjalankan tinjauan, tidak ada Blocker/Major, dan semua Minor tertutup. Sampai saat itu status tetap **UNREVIEWED**.

## 8. Pernyataan eksplisit

Review ini **belum dimulai**. Tidak ada model/judge yang dikonfigurasi (`via: none`, `configured: false`) dan tidak ada reviewer yang ditunjuk. Status Fase 2B tetap **UNREVIEWED** (self-review only) sampai reviewer kedua benar-benar menjalankan tinjauan. Dokumen ini adalah proposal dan bukan bukti bahwa review telah terjadi.
