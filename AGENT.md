# AGENT.md — Panduan & Indeks Ekosistem Modular AI

> **Satu-satunya titik masuk (`entrypoint`).** Baca file ini lebih dulu sebelum mengubah atau menambah dokumentasi maupun kode.
> Status repositori: Fase 2B, Phase 3A, Phase 3B, dan Phase 3C selesai. Phase 3B dinyatakan ditutup oleh pemilik proyek; Phase 3C TGM production conformance resmi diterima dan ditutup pada 2026-12-21. ADR-021, ADR-022, dan ADR-023 berstatus **Accepted**; lihat [docs/PHASE-3C-CLOSURE.md](docs/PHASE-3C-CLOSURE.md) dan [docs/DESIGN-DECISIONS.md](docs/DESIGN-DECISIONS.md).
> Sumber primer: `Ekosistem AI modular dan terdistribusi.docx`, 6 diagram di `images/`, dan spesifikasi awal TAR-0 (arsip baseline Zero C#).

## Repositori

| Repo | Isi |
| :--- | :--- |
| [`ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem) | Dokumen, `images/`, roadmap, status & review (repo ini). |
| [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime) | Workspace Rust `#![no_std]`: `tar-core`, `tar-wire`, `tar-store-host`, `tar-edge-c3`, `verify/`, `demo.html`. |
| [`experiments`](https://github.com/mosaic-cognitive-lab/experiments) | Eksperimen memori PC `TNR`/`TNM` (`tnr_tnm/`). |

Hasil tes & review Fase 2B: [docs/STATUS-PHASE-2B.md](docs/STATUS-PHASE-2B.md) dan [docs/REVIEW-PHASE-2B.md](docs/REVIEW-PHASE-2B.md).

## Ringkasan Proyek

Rancangan **ekosistem AI modular dan terdistribusi** — bukan satu LLM raksasa monolitik — yang merakit sistem kognitif efisien lintas 4 kelas perangkat: **ESP32-C3** (sensor/refleks), **ESP32-S3** (edge AI/TinyML), **Edge Gateway / PC Lokal** (Raspberry Pi 5 atau i5-7500 / 16 GB RAM), dan **Server Komputasi** (opsional cloud).

Inti arsitektur bertumpu pada tiga lapisan:
- **TCS (Tiny Cognitive Systems):** modul kognitif dengan prinsip *intelligence on demand*.
- **DCS (Distributed Cognitive System):** distribusi dan kolaborasi modul lintas perangkat/jaringan.
- **TAR (Tiny Agent Runtime):** runtime eksekusi agen independen (inti **`tar-core`** ditulis dalam **Rust `#![no_std]`**, zero-heap, deterministik).

## Indeks Dokumentasi

Baca hanya dokumen yang relevan dengan tugas Anda:

| Dokumen | Isi & Tujuan | Kapan Dibaca |
| :--- | :--- | :--- |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Peta jalan Fase 0–5 (diselaraskan dengan M0–M7 `tar-runtime`), status terbaru, dan kriteria selesai. | Saat merencanakan prioritas, milestone, atau tugas berikutnya. |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arsitektur TCS × DCS × TAR, **4 profil deployment MCU→Server**, peta 11 modul, temuan 6 gambar `images/`, dan 3 jalur kognisi. | Saat merancang, memetakan batas modul, atau menyesuaikan target MCU. ||
| [docs/TCS-AUTONOMY-PRINCIPLES-PROPOSAL.md](docs/TCS-AUTONOMY-PRINCIPLES-PROPOSAL.md) | Proposal prinsip bounded autonomy, human accountability, verifiable safety, interruptibility, auditability, no self-expansion of authority, dan governed learning. **Belum diadopsi.** | Untuk evaluasi pemilik sebelum ADR atau perubahan arsitektur apa pun. |
| [docs/TCS-AGENT-CONTRACT-PROPOSAL.md](docs/TCS-AGENT-CONTRACT-PROPOSAL.md) | Proposal kontrak agen: Task/Authority/Resource Contract, immutable issuance, supersession, lifecycle, delegation, revocation, dan audit. **Belum diadopsi.** | Saat mengevaluasi batas delegasi dan koordinasi multi-agen TCS. |
| [docs/MEMORY-MODEL.md](docs/MEMORY-MODEL.md) | 5 kelas memori (diselaraskan dengan TAR-0), `TurnArena` Rust tanpa GC/heap, budget MCU, `TNR`, `TNM`, dan `TCL`. | Saat bekerja pada alokasi, arena, penyimpanan flash/state, atau adaptasi/RSI. |
| [docs/DESIGN-DECISIONS.md](docs/DESIGN-DECISIONS.md) | Catatan ADR-001 s.d. ADR-023 (Rust vs C++/Zero C#, profil MCU, edge crate, ruang lingkup eksperimen TNR/TNM, pemisahan repo, Evidence-Based Release, TGM, TCK control plane, koordinasi topologi). | Sebelum mengubah prinsip inti, bahasa, atau crate inti. |
| [docs/PROTOCOLS-AND-CONTRACTS.md](docs/PROTOCOLS-AND-CONTRACTS.md) | Pemisahan identitas, `TCMP` (binary + CRC32 untuk MCU), trait `PersistentStore`/`Clock`, `CommitTurn`, `ToolRegistry`, dan delegasi `TDE`. | Saat merancang komunikasi lintas node, adapter penyimpanan, atau API runtime. |
| [docs/ECOSYSTEM-AND-REFERENCES.md](docs/ECOSYSTEM-AND-REFERENCES.md) | Evaluasi **Rust vs C++ vs Zero C#**, matriks **crate Rust `no_std`** terverifikasi, referensi eksternal, dan visi 2030–2032. | Saat memilih crate, bahasa, adapter hardware, atau framework opsional. |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | Glosarium singkat seluruh akronim dan istilah kunci proyek. | Saat menemukan istilah/akronim yang belum jelas. |
| [docs/STATUS-PHASE-2B.md](docs/STATUS-PHASE-2B.md) | Milestone, hasil 34 tes Rust + 30 tes Python, 8 properti `holds`, bukti emulator/COM3, dan langkah berikutnya. | Saat melaporkan status, menyiapkan rilis, atau melanjutkan Fase 3/4. |
| [docs/TEST-COUNT-PROVENANCE.md](docs/TEST-COUNT-PROVENANCE.md) | Asal-usul angka 61 / 67 / 70 tes, revisi dan commitnya, serta batas tes host/unit vs firmware produksi. | Saat mengutip jumlah tes atau membandingkan hasil lintas fase. |
| [docs/REVIEW-PHASE-2B.md](docs/REVIEW-PHASE-2B.md) | Self-review tertulis Fase 2B dan temuan minor yang tersisa (status: UNREVIEWED, tanpa judge kedua). | Saat menilai kesiapan modul atau menambah tinjauan eksternal. |
| [docs/PHASE-2B-REVIEW-ARTIFACT.md](docs/PHASE-2B-REVIEW-ARTIFACT.md) | Artefak review Fase 2B: status teknis vs status governance dipisah; backlog MF-2B-01/02. | Saat membedakan penerimaan teknis dari penutupan governance. |
| [docs/EVIDENCE-BASED-RELEASE.md](docs/EVIDENCE-BASED-RELEASE.md) | Lima aturan Evidence-Based Release, template evidence record, dan baseline Fase 2B. | Sebelum merilis, melaporkan hasil, atau mengubah komponen setelah rilis. |
| [docs/PHASE-3A-CONTROL-CORE.md](docs/PHASE-3A-CONTROL-CORE.md) | Desain dan evidence Fase 3A: crate `tar-control` (`TCK` policy/registry/routing, `TGM`, `TMR`, `ControlPlane`). | Saat melanjutkan Fase 3 atau 3A. |
| [docs/PHASE-3C-TGM-PRODUCTION.md](docs/PHASE-3C-TGM-PRODUCTION.md) | Guidance historis pelaksanaan Phase 3C TGM production conformance. | Untuk menelusuri ruang lingkup, tahapan, dan acceptance criteria Phase 3C. |
| [docs/PHASE-3C-BASELINE-GAP.md](docs/PHASE-3C-BASELINE-GAP.md) | Baseline dan gap analysis Stage 0 Phase 3C. | Untuk menelusuri keputusan Gate 0. |
| [docs/PHASE-3C-CLOSURE.md](docs/PHASE-3C-CLOSURE.md) | Bukti penutupan Phase 3C, merge SHA, verdict, temuan, dan validasi. | Saat mengaudit hasil Phase 3C. |
| [`crates/tar-core/src/lib.rs`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-core/src/lib.rs) | Inti `TAR-0` dalam **Rust `#![no_std]`** zero-dependency (`#![forbid(unsafe_code)]`). | Saat menguji atau mengembangkan runtime inti. |
| [`crates/tar-wire/src/lib.rs`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-wire/src/lib.rs) | Codec biner `TCMP` v0.1 + CRC32 (`#![no_std]`, zero-heap) bersama untuk Host & MCU. | Saat mengirim pesan antar-node atau framing log biner. |
| [`crates/tar-store-host/src/lib.rs`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-store-host/src/lib.rs) | `WalStore` append-only biner + CRC32 untuk Profil C (`Host`) dengan *crash recovery*. | Saat bekerja pada persistensi durabel & kompaksi di PC/RPi 5. |
| [`crates/tar-edge-c3/README.md`](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-edge-c3/README.md) | Library `#![no_std]` TRS + alert TCMP + `SleepUntil` + firmware ESP32-C3 (`esp-hal 1.2.3`, feature `firmware`), bukti emulator & COM3, batas jujur. | Saat mengubah firmware, logika edge, atau menjalankan ulang uji ESP32-C3. |
| [`experiments/tnr_tnm/README.md`](https://github.com/mosaic-cognitive-lab/experiments/blob/main/tnr_tnm/README.md) | Eksperimen PC deterministik `TNR` (matriks slot bergerbang) & `TNM` (memori asosiatif jarang + decay), tes, dan hasil terukur. | Saat menjalankan atau memperluas eksperimen memori Fase 2B. |

> Cek cepat Fase 2B (di root `tar-runtime`): `python scripts/check_phase2b.py` (`--help` untuk opsi; `--verbose` untuk output penuh). Bila folder `experiments/tnr_tnm/tests` tersedia (hanya di workspace integrasi historis/monorepo), tes Python ikut dijalankan; di workspace standar tiga repo terpisah langkah itu dilewati dengan catatan.

## Aturan Kerja Dokumentasi & Kode

1. **Satu sumber kebenaran:** tautkan dokumen lain, jangan menyalin blok panjang yang sama di dua tempat.
2. **Bedakan fakta terukur vs ilustrasi:** angka dari gambar konsep AI (mis. `45ms` / `98%` di `TCS-Edge-Intelligence.jpg`) **bukan** benchmark resmi.
3. **Jaga dokumen tetap ringkas:** bila file melebihi ~300 baris, pecah atau arsipkan.
4. **Invarian `tar-core` & library `tar-edge-c3`:** wajib `#![no_std]`, zero-heap, `#![forbid(unsafe_code)]`, semua queue/payload/arena berbatas statis, dan lolos `cargo test` + `cargo check --target riscv32imc-unknown-none-elf`.
5. **Sumber referensi eksternal:** baseline spesifikasi & probe M0 Zero C# diarsipkan terpisah dan tidak diubah; implementasi aktif Rust ada di repo `tar-runtime` (ADR-018).
6. **Evidence-Based Release:** setiap klaim hasil/rilis wajib mengikuti [docs/EVIDENCE-BASED-RELEASE.md](docs/EVIDENCE-BASED-RELEASE.md) - commit jelas, tes terkait commit, benchmark dengan konfigurasi tetap, pemisahan hardware vs emulator, dan validasi baru untuk setiap perubahan setelah rilis (ADR-019).
