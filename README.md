# Ekosistem Modular AI - Mosaic Cognitive Lab

Dokumentasi ekosistem AI modular dan terdistribusi: **TCS** (*Tiny Cognitive Systems*), **DCS** (*Distributed Cognitive System*), dan **TAR** (*Tiny Agent Runtime*), dari MCU ESP32-C3 sampai gateway lokal.

Repositori ini (`ecosystem`) menyimpan visi, arsitektur, keputusan desain (ADR), protokol, model memori, peta jalan, dan catatan hasil/review. Kode dan eksperimen ada di dua repo terpisah:

| Repo | Isi | Mulai dari |
| :--- | :--- | :--- |
| [`ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem) | Dokumen, diagram `images/`, roadmap, status & review | [AGENT.md](AGENT.md) |
| [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime) | Workspace Rust `#![no_std]`: `tar-core`, `tar-wire`, `tar-store-host`, `tar-edge-c3` (ESP32-C3) | [README tar-runtime](https://github.com/mosaic-cognitive-lab/tar-runtime#readme) |
| [`experiments`](https://github.com/mosaic-cognitive-lab/experiments) | Eksperimen memori PC `TNR` / `TNM` (Python) | [README experiments](https://github.com/mosaic-cognitive-lab/experiments#readme) |

## Status: Phase 3C Selesai (2026-12-21)

| Milestone | Status | Bukti |
| :--- | :--- | :--- |
| Fase 0 - Dokumentasi & review gambar | Selesai | `AGENT.md`, `docs/*.md`, `images/` |
| Fase 1 - `tar-core` Rust `#![no_std]` | Selesai | 7 tes konformansi, cek target `riscv32imc-unknown-none-elf` |
| Fase 2A - `tar-wire` (TCMP/CRC32) + `tar-store-host` (WAL) | Selesai | 4 + 3 tes, pemulihan *tail-truncation* & kompaksi |
| Fase 2B - `tar-edge-c3` + TNR/TNM | Selesai | 34 tes Rust, 30 tes Python, 8 properti `holds`, emulator + bukti board COM3 |
| Phase 3A - Fondasi kontrol | Selesai | 61 tes workspace, RISC-V target check, status `100x verify` |
| Phase 3B - Kontrak kegagalan/pemulihan TGM | Selesai | ADR-021 Accepted (A2+B1+C1+D1+E1), host, RISC-V, ESP-EMU, bukti fisik ESP32-C3 |
| Phase 3C - TGM production conformance | **Diterima & ditutup** | 9 tes konformansi permanen, 70 tes workspace, RISC-V target check, independent review; MF-01/MF-02 ditutup |

Ringkasan Phase 3C: [closure record](docs/PHASE-3C-CLOSURE.md), [baseline gap analysis](docs/PHASE-3C-BASELINE-GAP.md), [production conformance evidence](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-control/PHASE-3C-CONFORMANCE-EVIDENCE.md).

Phase 3C tidak menambahkan perubahan production pada TGM karena baseline sudah sesuai ADR-021. Deliverable-nya adalah permanent conformance tests dan EBR evidence. Validasi Phase 3C: host verified dan target build verified. Emulator dan hardware tidak diuji ulang pada fase ini; bukti hardware Phase 3B tetap spesifik untuk ESP32-C3.

## Prinsip: Evidence-Based Release (EBR)

Mosaic tidak hanya membangun ekosistem AI; setiap klaim bahwa komponennya bekerja harus dapat dibuktikan dan ditelusuri. Lima aturan yang mengikat:

1. **Source code punya commit yang jelas** - setiap bukti/status menunjuk repo + commit SHA dan working tree bersih.
2. **Test results terkait dengan commit tersebut** - perintah, versi tool, dan hasil lulus/gagal dicatat untuk commit yang sama.
3. **Benchmark memiliki konfigurasi dan hasil tetap** - seed, parameter, versi, dan file hasil di-commit serta dapat direproduksi.
4. **Hardware dan emulator dibedakan** - setiap bukti diberi label `hardware` atau `emulator`; klaim satu lingkungan tidak dipakai untuk lingkungan lain.
5. **Setiap perubahan setelah release memiliki validasi baru** - status lulus tidak diwariskan; perubahan wajib diuji ulang dan dicatat terhadap commit baru.

Detail, template evidence record, dan baseline Fase 2B ada di [docs/EVIDENCE-BASED-RELEASE.md](docs/EVIDENCE-BASED-RELEASE.md).

## Indeks Dokumen

| Dokumen | Isi |
| :--- | :--- |
| [AGENT.md](AGENT.md) | Titik masuk tunggal, indeks dokumen, dan aturan kerja. |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Tiga lapisan, 4 profil deployment MCU-Server, 11 modul, tiga jalur kognisi. |
| [docs/DESIGN-DECISIONS.md](docs/DESIGN-DECISIONS.md) | ADR-001 s.d. ADR-023 (bahasa, profil MCU, crate, TNR/TNM, EBR, TGM, TCK control plane, dan koordinasi topologi). |
| [docs/PROTOCOLS-AND-CONTRACTS.md](docs/PROTOCOLS-AND-CONTRACTS.md) | `TCMP` v0.1, trait `PersistentStore`/`Clock`, `CommitTurn`, payload alert `0x0101`. |
| [docs/MEMORY-MODEL.md](docs/MEMORY-MODEL.md) | 5 kelas memori, budget MCU, `TNR`/`TNM`/`TCL`, hasil terukur. |
| [docs/ECOSYSTEM-AND-REFERENCES.md](docs/ECOSYSTEM-AND-REFERENCES.md) | Evaluasi Rust vs C++ vs Zero C#, matriks crate `no_std`, referensi eksternal. |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Peta jalan Fase 0-5 dan gerbang milestone. |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | Glosarium akronim dan istilah. |
| [docs/STATUS-PHASE-2B.md](docs/STATUS-PHASE-2B.md) | Hasil tes, properti, bukti hardware/emulator, milestone. |
| [docs/TEST-COUNT-PROVENANCE.md](docs/TEST-COUNT-PROVENANCE.md) | Rekonsiliasi angka 61 / 67 / 70 tes lintas revisi dan repo; batas tes host/unit vs firmware produksi. |
| [docs/REVIEW-PHASE-2B.md](docs/REVIEW-PHASE-2B.md) | Self-review tertulis Fase 2B dan temuan yang tersisa. |
| [docs/PHASE-2B-REVIEW-ARTIFACT.md](docs/PHASE-2B-REVIEW-ARTIFACT.md) | Dua status terpisah: technical/evidence READY WITH MINOR FINDINGS; governance UNREVIEWED. Backlog dua minor finding. |
| [docs/EVIDENCE-BASED-RELEASE.md](docs/EVIDENCE-BASED-RELEASE.md) | Lima aturan EBR, template evidence record, baseline. |
| [docs/PHASE-3A-CONTROL-CORE.md](docs/PHASE-3A-CONTROL-CORE.md) | Desain dan evidence Fase 3A. |
| [docs/PHASE-3C-TGM-PRODUCTION.md](docs/PHASE-3C-TGM-PRODUCTION.md) | Guidance Phase 3C (sudah dilaksanakan dan ditutup). |
| [docs/PHASE-3C-BASELINE-GAP.md](docs/PHASE-3C-BASELINE-GAP.md) | Baseline dan gap analysis Stage 0 Phase 3C. |
| [docs/PHASE-3C-CLOSURE.md](docs/PHASE-3C-CLOSURE.md) | Closure record Phase 3C: merge SHA, verdict review, disposisi minor findings, validasi. |

## Lihat dalam 10 detik

Demo host (dari repo [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime)):

```powershell
cargo run -q -p tar-edge-c3 --example edge_demo
```

Eksperimen memori (dari repo [`experiments`](https://github.com/mosaic-cognitive-lab/experiments)):

```powershell
python tnr_tnm/run_experiments.py --format digest
```

## Struktur Workspace Kerja

Workspace pengembangan lama berupa monorepo dan hanya dipertahankan sebagai **workspace integrasi historis** (arsip; lihat ADR-018). **Workspace standar sekarang** terdiri dari **tiga repository Git independen yang berdampingan** di folder induk `Mosaic-Cognitive-Lab`:

```text
ecosystem/      -> repo dokumen, images/, status & review
tar-runtime/    -> repo workspace Rust, firmware, verify/, scripts/, demo.html
experiments/    -> repo tnr_tnm/
```

Setiap folder adalah clone repo GitHub sendiri dengan remote dan branch `main` masing-masing. Perubahan baru dilakukan di repo yang relevan lalu di-push ke `main` agar selalu sinkron; jangan membuat satu Git repo besar lagi untuk ketiga folder ini.

## Lisensi

Apache License 2.0 (lihat `LICENSE` di masing-masing repo).
