# Ekosistem Modular AI - Mosaic Cognitive Lab

Dokumentasi ekosistem AI modular dan terdistribusi: **TCS** (*Tiny Cognitive Systems*), **DCS** (*Distributed Cognitive System*), dan **TAR** (*Tiny Agent Runtime*), dari MCU ESP32-C3 sampai gateway lokal.

Repositori ini (`ecosystem`) menyimpan visi, arsitektur, keputusan desain (ADR), protokol, model memori, peta jalan, dan catatan hasil/review. Kode dan eksperimen ada di dua repo terpisah:

| Repo | Isi | Mulai dari |
| :--- | :--- | :--- |
| [`ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem) | Dokumen, diagram `images/`, roadmap, status & review | [AGENT.md](AGENT.md) |
| [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime) | Workspace Rust `#![no_std]`: `tar-core`, `tar-wire`, `tar-store-host`, `tar-edge-c3` (ESP32-C3) | [README tar-runtime](https://github.com/mosaic-cognitive-lab/tar-runtime#readme) |
| [`experiments`](https://github.com/mosaic-cognitive-lab/experiments) | Eksperimen memori PC `TNR` / `TNM` (Python) | [README experiments](https://github.com/mosaic-cognitive-lab/experiments#readme) |

## Status: Fase 2B Selesai (2026-12-20)

| Milestone | Status | Bukti |
| :--- | :--- | :--- |
| Fase 0 - Dokumentasi & review 6 gambar | Selesai | `AGENT.md`, `docs/*.md`, `images/` |
| Fase 1 - `tar-core` Rust `#![no_std]` | Selesai | 7 tes konformansi, cek target `riscv32imc-unknown-none-elf` |
| Fase 2A - `tar-wire` (TCMP/CRC32) + `tar-store-host` (WAL) | Selesai | 4 + 3 tes, pemulihan *tail-truncation* & kompaksi |
| Fase 2B - `tar-edge-c3` + TNR/TNM | Selesai | 34 tes Rust, 30 tes Python, 8 properti `holds`, emulator + board COM3 |

Ringkasan lengkap hasil tes dan review: [docs/STATUS-PHASE-2B.md](docs/STATUS-PHASE-2B.md) dan [docs/REVIEW-PHASE-2B.md](docs/REVIEW-PHASE-2B.md).

> **Catatan jujur:** belum ada model/judge kedua yang meninjau run Fase 2B. Review yang tersedia adalah *self-review* tertulis; batas ini dicatat di dokumen status dan review di atas.

## Indeks Dokumen

| Dokumen | Isi |
| :--- | :--- |
| [AGENT.md](AGENT.md) | Titik masuk tunggal, indeks dokumen, dan aturan kerja. |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Tiga lapisan, 4 profil deployment MCU-Server, 11 modul, tiga jalur kognisi. |
| [docs/DESIGN-DECISIONS.md](docs/DESIGN-DECISIONS.md) | ADR-001 s.d. ADR-018 (bahasa, profil MCU, crate, TNR/TNM, pemisahan repo). |
| [docs/PROTOCOLS-AND-CONTRACTS.md](docs/PROTOCOLS-AND-CONTRACTS.md) | `TCMP` v0.1, trait `PersistentStore`/`Clock`, `CommitTurn`, payload alert `0x0101`. |
| [docs/MEMORY-MODEL.md](docs/MEMORY-MODEL.md) | 5 kelas memori, budget MCU, `TNR`/`TNM`/`TCL`, hasil terukur Fase 2B. |
| [docs/ECOSYSTEM-AND-REFERENCES.md](docs/ECOSYSTEM-AND-REFERENCES.md) | Evaluasi Rust vs C++ vs Zero C#, matriks crate `no_std`, referensi eksternal. |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Peta jalan Fase 0-5 dengan gerbang milestone. |
| [docs/GLOSSARY.md](docs/GLOSSARY.md) | Glosarium akronim dan istilah. |
| [docs/STATUS-PHASE-2B.md](docs/STATUS-PHASE-2B.md) | Hasil tes, properti, bukti hardware/emulator, milestone, dan langkah berikutnya. |
| [docs/REVIEW-PHASE-2B.md](docs/REVIEW-PHASE-2B.md) | Self-review tertulis Fase 2B dan temuan yang tersisa. |

## Lihat dalam 10 detik

Demo host (dari repo [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime)):

```powershell
cargo run -q -p tar-edge-c3 --example edge_demo
```

Eksperimen memori (dari repo [`experiments`](https://github.com/mosaic-cognitive-lab/experiments)):

```powershell
python tnr_tnm/run_experiments.py --format digest
```

## Struktur Folder Lokal (monorepo kerja)

Workspace pengembangan ini menggabungkan ketiganya agar mudah diuji bersama:

```text
AGENT.md, docs/, images/        -> repo ecosystem
crates/, verify/, scripts/,     -> repo tar-runtime
  demo.html, Cargo.toml
experiments/tnr_tnm/            -> repo experiments (folder tnr_tnm/)
```

## Lisensi

Apache License 2.0 (lihat `LICENSE` di masing-masing repo).
