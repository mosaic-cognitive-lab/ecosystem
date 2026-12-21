# Keputusan Desain Arsitektur (Design Decisions / ADR)

Dokumen ini mencatat keputusan arsitektur mengikat (*binding*) dari dokumen sumber, 6 gambar di `images/`, baseline TAR-0 historis (`DD-001` s.d. `DD-015`), serta keputusan baru untuk implementasi Rust + MCU.

*(sources: `Ekosistem AI modular dan terdistribusi.docx`, `images/*.jpg`, arsip `DESIGN-DECISIONS.md` baseline TAR-0)*

## Ringkasan Indeks ADR

| ID | Keputusan | Status |
| :--- | :--- | :--- |
| ADR-001 | Pemisahan inti menjadi tiga lapisan: TCS × DCS × TAR | Diterima |
| ADR-002 | Prinsip *intelligence on demand* melalui tiga jalur kognisi | Diterima |
| ADR-003 | Topologi hibrida & *Hierarchical Sparse Intelligence* | Diterima |
| ADR-004 | Pemisahan identitas agen, modul, dan lokasi fisik | Diterima |
| ADR-005 | Protokol pesan internal di atas transport yang dapat diganti | Diterima |
| ADR-006 | Fondasi `TAR-0`: single-thread cooperative scheduler, agen = data persisten, state eksplisit | Diterima *(diimplementasi di Rust — lihat ADR-011)* |
| ADR-007 | Strategi multi-bahasa bertingkat (inti Rust `#![no_std]`, Python opsional, C++ FFI bila perlu) | Diperbarui oleh ADR-011 |
| ADR-008 | Ekosistem eksternal sebagai referensi / backend opsional (tanpa *lock-in*) | Diterima |
| ADR-009 | Adaptasi/RSI (`TCL`) wajib berbasis validasi, *versioning*, dan *rollback* | Diterima |
| ADR-010 | Resolusi penamaan protokol internal → **`TCMP` (*Tiny Cognitive Message Protocol*)** | **Diterima** |
| **ADR-011** | **Pilih Rust `#![no_std]` sebagai bahasa inti `tar-core` (menggantikan Zero C# untuk lintas Host+MCU)** | **Diterima (Pemilik Proyek)** |
| **ADR-012** | **Profil deployment bertingkat A/B/C/D agar realistis di MCU** | **Diterima (Revisi MCU)** |
| **ADR-013** | **Selaraskan kontrak `TAR-0` dengan spesifikasi baseline TAR-0** | **Diterima** |
| **ADR-014** | **`tar-core` zero-dependency wajib; adapter crate terpisah** | **Diterima (Fase 1)** |
| **ADR-015** | **Store host `tar-store-host`: Binary Append-Only WAL + CRC32 (zero-dep) sebagai jalur tulis cepat** | **Diterima (Fase 2A)** |
| **ADR-016** | **`tar-edge-c3`: library `#![no_std]` zero-heap + firmware `esp-hal 1.2.3` di balik feature `firmware`; alert TCMP `0x0101`; bukti emulator + COM3** | **Diterima (Fase 2B)** |
| **ADR-017** | **Eksperimen `TNR`/`TNM` Fase 2B berupa model referensi kecil deterministik (Python stdlib + numpy), bukan jaringan terlatih** | **Diterima (Fase 2B)** |
| **ADR-018** | **Pemisahan repositori publik: `ecosystem` (dokumen), `tar-runtime` (Rust + firmware + verifikasi), `experiments` (TNR/TNM)** | **Diterima (Fase 2B selesai)** |
| **ADR-019** | **Evidence-Based Release: commit jelas, tes terkait commit, benchmark tetap, pemisahan hardware/emulator, validasi baru pasca-rilis** | **Diterima (Fase 2B)** |
| **ADR-020** | **Kontrol inti Fase 3A dalam satu crate `tar-control` (`tck`/`tgm`/`tmr`/`plane`), `tar-core` tidak diubah, policy immutable default-deny** | **Diterima (Fase 3A)** |
| **ADR-021** | **Semantik Kegagalan dan Pemulihan TGM (Fase 3B): tanpa cascade (A2), state tetap (B1), tanpa retry (C1), tanpa cancel (D1), tanpa recovery otomatis (E1)** | **Diterima (Fase 3B)** |
| **ADR-022** | **TCK tetap kapabilitas control plane di dalam `tar-control` (Opsi A+C): perilaku tidak diubah, terminologi "TCK = control plane" dan "kernel = `tar-core`"** | **Diterima (Discovery 2026-12-21)** |
| **ADR-023** | **Koordinasi sebagai sifat topologi, bukan modul kelima (Opsi D): routing internal tetap di `ControlPlane`, koordinasi lintas-node sebagai peran gateway konseptual** | **Diterima (Discovery 2026-12-21)** |

---

## Ringkasan Keputusan Awal (ADR-001 s.d. ADR-010)

- **ADR-001 (TCS × DCS × TAR):** `TAR` hanya menjalankan agen & kontrak eksekusi; orkestrasi berada di `TCK`/`TGM`.
- **ADR-002 (3 Jalur Kognisi):** *fast path* (`TRS`), *predictive path* (`TWM` terinspirasi JEPA), dan *deliberative path* (`TRM` + `TNR`/`TNM`).
- **ADR-003 (Topologi Hibrida & HSI):** *hub-and-spoke*, *peer-to-peer*, *event-driven*, dan delegasi hierarkis; bedakan routing internal (MoE) dari eksternal (antar-modul/agen).
- **ADR-004 (Identitas Terpisah):** pisahkan `AgentId`, `ModuleId`, dan `Location`/`NodeId` agar delegasi tidak memutus identitas/memori.
- **ADR-005 (Transport Agnostic):** satu kontrak pesan internal di atas `IPC`, `WebSocket`, `gRPC/HTTP`, `MQTT`, atau UART/ESP-NOW.
- **ADR-006 (Fondasi `TAR-0`):** satu thread kooperatif, tanpa preemptive/hard real-time, tanpa menyimpan *native stack* saat tidur (`SleepUntil` = state persisten + timer), dan semua resource berbatas statis.
- **ADR-007 (Multi-bahasa):** diperbarui oleh **ADR-011** sehingga *core* tidak perlu diduplikasi antar C# dan C/C++.
- **ADR-008 (Anti Lock-In):** `LangGraph`, `OpenClaw`, `ESP-Claw`/`XiaoZhi`, dan `MAF` hanya referensi/backend opsional.
- **ADR-009 (TCL Terkontrol):** tidak ada *self-modification* tanpa validasi pengalaman, versi, dan kemampuan *rollback*.
- **ADR-010 (`TCMP` — Diterima):** sumber primer menulis `"TCP / Cognitive Message Protocol"`. Dipilih **`TCMP`** (*Tiny Cognitive Message Protocol*) agar tidak bertabrakan dengan `TCP` (lapisan transport) maupun `CMP` (singkatan umum), sekaligus konsisten dengan keluarga penamaan **`T*`** proyek (`TCS`, `TCK`, `TGM`, `TAR`, dst.).

---

## ADR-011: Rust `#![no_std]` sebagai Bahasa Inti `tar-core`
- **Konteks:** Dokumen awal baseline TAR-0 menargetkan **Zero C#** (native Windows x64, tanpa GC, `Arena`, tanpa exception unwinding normal). Kini arsitektur harus benar-benar dapat dikompilasi dan dijalankan di **MCU (ESP32-C3 / ESP32-S3)** sekaligus host/gateway. Di mesin lokal tersedia `rustc 1.100.1`, `cargo 1.100.1` (dinaikkan dari 1.99.1 saat Fase 2B), target `riscv32imc-unknown-none-elf`, dan `espflash 4.7.0` (`gcc`/`g++` tidak ada di PATH).
- **Pilihan yang dibandingkan:**
  - *Zero C#:* cocok untuk Windows/Linux x64, tetapi belum mendukung MCU ESP32-C3/S3 bare-metal secara langsung.
  - *C/C++:* sangat efisien untuk MCU dan SDK Espressif, namun rawan *use-after-free* / *buffer overflow* saat mengelola lifetime arena dan kontrak pesan tanpa borrow checker.
  - **Rust `#![no_std]`:** *zero-cost abstraction*, tanpa GC, `Result<T, E>` bawaan (memenuhi `DD-008`), lifetime dicek saat kompilasi (menggantikan pengecekan manual `DD-007`), dan **satu crate `tar-core` yang sama** berjalan di PC (`x86_64`) maupun ESP32-C3 (`riscv32imc`).
- **Keputusan:** Pilih **Rust `#![no_std]`** untuk `tar-core` dan runtime `TAR-0` / `TAR-Server` / `TAR-Edge`. Gunakan **C/C++** hanya sebagai adapter FFI tipis bila nanti butuh SDK vendor (mis. TensorFlow Lite Micro / ESP-SR). Gunakan **Python** hanya untuk eksperimen neural Fase 2.
- **Konsekuensi:** Baseline Zero C# (spesifikasi `TAR-0` & probe M0) diarsipkan terpisah dan tidak diubah; implementasi aktif Rust ada di repo [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime). Evaluasi crate lengkap ada di [ECOSYSTEM-AND-REFERENCES.md](ECOSYSTEM-AND-REFERENCES.md).

## ADR-012: Profil Deployment Bertingkat (A / B / C / D)
- **Konteks:** Tidak mungkin menempatkan seluruh 11 modul pada mikrokontroler dengan SRAM 320–512 KB.
- **Keputusan:** Bagi penempatan modul menjadi Profil **A** (`ESP32-C3` sensor/refleks), **B** (`ESP32-S3` TinyML), **C** (Gateway `RPi 5` / `PC i5-7500 16 GB`), dan **D** (Server/Cloud opsional). Rincian tabel ada di [ARCHITECTURE.md](ARCHITECTURE.md) §2.
- **Konsekuensi:** Node A/B tetap aman dan responsif saat gateway/server offline; `TRM`/`TNR`/`TCL` tidak membebani firmware MCU.

## ADR-013: Selaraskan Kontrak `TAR-0` dengan Spesifikasi Baseline TAR-0
- **Konteks:** Baseline TAR-0 historis sudah memiliki spesifikasi normatif `TAR-0.md` yang sangat matang (lifecycle 6 state, `CommitTurn` atomik, `IdempotencyKey`, `StateRevision`, `TurnBudget`, 13 kelas `TarError`, dan outbox at-least-once).
- **Keputusan:** Adopsi langsung kontrak perilaku `TAR-0` tersebut sebagai dasar implementasi `crates/tar-core`. Tidak menulis ulang spesifikasi yang bertentangan.
- **Konsekuensi:** Memastikan kompatibilitas konsep dengan probe M0 (`ProbeArena`, `ProbeSteadyState`, `ProbeClock`, `ProbeErrors`) meskipun bahasa berganti ke Rust.

## ADR-014: `tar-core` Zero-Dependency + Adapter Crate Terpisah
- **Konteks:** Pada sistem embedded, membebani crate inti dengan banyak dependency memperbesar risiko konflik versi, waktu kompilasi, dan ukuran binary Flash.
- **Keputusan:**
  - `crates/tar-core` wajib **zero external dependency wajib**, `#![no_std]`, `#![forbid(unsafe_code)]`, dan memakai kapasitas `const generic` (zero-heap).
  - Serialisasi biner (`postcard` + `serde`), struktur koleksi opsional (`heapless`), penyimpanan flash (`sequential-storage` + `embedded-storage`), dan HAL (`esp-hal` + `embassy-*`) diletakkan pada **crate adapter** terpisah (`tar-edge-esp`, `tar-host-std`) di langkah berikutnya.
- **Konsekuensi:** `tar-core` selalu cepat diuji offline di host sekaligus dijamin lolos kompilasi bare-metal `riscv32imc-unknown-none-elf`.

## ADR-015: `tar-store-host` Menggunakan Binary Append-Only WAL + CRC32
- **Konteks:** Dibutuhkan penyimpanan durabel `PersistentStore` tercepat dan paling efisien untuk Profil C (PC i5-7500 / Raspberry Pi 5) tanpa overhead B-tree/SQL atau kompilasi C (`libsqlite3`).
- **Keputusan:** Gunakan **append-only binary WAL + CRC32** (zero external dependency, berbasis `tar-wire`) dengan pemulihan *tail-truncation* saat CRC rusak/terpotong dan fungsi `compact()` ke snapshot. SQLite (`rusqlite`) tetap dapat ditambah nanti hanya sebagai indeks kueri opsional dashboard HTTP — bukan jalur panas `CommitTurn`.
- **Konsekuensi:** Build offline instan, latensi tulis minimum (1 append sekuensial per mutasi), dan model *crash-recovery* selaras dengan `sequential-storage` di MCU.

---

## ADR-016: `tar-edge-c3` — Library `#![no_std]` + Firmware ESP32-C3 di Balik Feature
- **Konteks:** Profil A butuh loop refleks lokal yang dapat diuji di host tanpa hardware, sekaligus binary nyata di ESP32-C3 (RISC-V) yang dapat diuji di emulator ESP-EMU dan board COM3. Kerangka kerja dan versi crate harus yang terbukti menaut (*link*) pada toolchain lokal `rustc 1.100.1`.
- **Keputusan:**
  - Crate `crates/tar-edge-c3` dipisah dua: **library** `#![no_std]`, zero-heap, `#![forbid(unsafe_code)]` (hanya bergantung `tar-core` + `tar-wire`) berisi `trs`, `alert`, `sleep`, `runtime`, `trace`; dan **binary firmware** (`src/bin/firmware.rs`) di balik feature cargo `firmware`.
  - Pin `esp-hal =1.2.3` (1.3.0 gagal link layout), `esp-println =0.18.0` (`esp32c3`,`uart`), `esp-backtrace =0.20.0`, `esp-bootloader-esp-idf =0.6.0`; target `riscv32imc-unknown-none-elf`; gambar flash gabungan 4 MB dibangun `scripts/build-image.ps1` dan tidak di-commit.
  - Alert TRS memakai TCMP `Event` dengan `payload_type = 0x0101`, payload tetap 12 byte (`version, reserved, sample_cd, threshold_cd, hysteresis_cd, sequence`), frame 88 byte (header 72 + payload 12 + CRC32 4).
  - Deep sleep RTC memakai penanda + deadline di RTC fast RAM (`#[esp_hal::ram(unstable(rtc_fast, persistent))]`) dan wake timer; `SleepUntil` lintas restart dibuktikan di host dengan `WalStore`, bukan tulis flash firmware.
  - Bukti dijalankan: 14 tes perilaku + 6 properti exhaustive di `verify/ledger.tsv` (semua mutasi tertangkap), ESP-EMU v1.5.0 `rst:0x5 (DSLEEP)` + `wake_at_utc_ms=1700000002000`, board COM3 cold-boot trace dan re-enumerasi USB setelah deep sleep; bukti mentah di `crates/tar-edge-c3/evidence/`. Log UART wake COM3 tidak tertangkap karena membuka port memicu `USB_UART_CHIP_RESET`.
- **Konsekuensi:** `cargo test --workspace` dan host Python tetap offline; firmware hanya dibangun dengan `--features firmware`. Tulis flash (`tar-store-flash`), sensor ADC nyata, dan jaringan tetap pekerjaan berikutnya.

## ADR-017: Ruang Lingkup Eksperimen `TNR`/`TNM` Fase 2B
- **Konteks:** Spesifikasi tensor `TNR` dan representasi `TNM` belum final; riset awal butuh angka terukur yang dapat direproduksi satu perintah tanpa dataset eksternal.
- **Keputusan:** `tnr_tnm/` di repo [`experiments`](https://github.com/mosaic-cognitive-lab/experiments) memakai Python 3.15.2 + numpy 2.5.5 dengan dua model referensi kecil deterministik (seed `numpy.random.default_rng`): `TNRMemory` (matriks slot `slots x dim` float32 + gate per slot, tulis blend, baca cosine) dan `TNMNetwork` (peta bobot jarang per token sumber, decay + pruning, prediksi penerus). Dua task ber-seed per modul: kapasitas/gating TNR dan prediksi/lupa TNM. Hasil dan footprint logis ditulis ke `results.json`/`results.md`; 30 tes `unittest` lulus dan 2 properti sampled Python ada di `verify/ledger.tsv`.
- **Konsekuensi:** Angka hanya berlaku untuk task sintetis ini dan bukan benchmark jaringan terlatih; footprint tidak mencakup overhead interpreter Python. Peningkatan ke model terlatih/TinyML dicatat sebagai ask berikutnya, bukan klaim Fase 2B.

## ADR-018: Pemisahan Repositori Publik (`ecosystem`, `tar-runtime`, `experiments`)
- **Konteks:** Workspace pengembangan lama berupa monorepo (workspace integrasi historis) berisi dokumen, workspace Rust + firmware, dan eksperimen Python. Agar tersimpan rapi di org GitHub `mosaic-cognitive-lab`, isi workspace dipisah ke tiga repo sesuai tanggung jawab: visi/dokumen, runtime, dan eksperimen.
- **Keputusan:**
  - [`ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem): `README.md`, `AGENT.md`, `docs/*.md` (termasuk status & review Fase 2B), `images/*`.
  - [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime): `Cargo.toml`, `.cargo/config.toml`, `crates/*`, `verify/*`, `scripts/check_phase2b.py`, `scripts/render_demo.py`, `demo.html`, `crates/tar-edge-c3/evidence/*`.
  - [`experiments`](https://github.com/mosaic-cognitive-lab/experiments): `tnr_tnm/*` (kode, tes, `results.json`, `results.md`, README) di root repo.
  - Tautan antar-repo memakai URL GitHub absolut; tautan dalam satu repo tetap relatif.
  - **Workspace standar sekarang** terdiri dari tiga repository Git independen yang berdampingan di folder induk `Mosaic-Cognitive-Lab` (`ecosystem/`, `tar-runtime/`, `experiments/`), masing-masing dengan remote dan branch `main` sendiri. **Workspace monorepo lama** hanya dipertahankan sebagai *workspace integrasi historis* (arsip), bukan tempat kerja standar dan jangan dijadikan satu Git repo besar lagi.
- **Konsekuensi:** Setiap repo dapat dikloning dan diuji mandiri: `cargo test --workspace` + `cargo check --target riscv32imc-unknown-none-elf` + `python scripts/check_phase2b.py` di `tar-runtime`; `python -m unittest discover -s tnr_tnm/tests` dan `python tnr_tnm/run_experiments.py --format digest` di `experiments`. Ledger `verify/ledger.tsv` dipertahankan sebagai catatan asli monorepo; dua baris Python menunjuk path `experiments/tnr_tnm/...` yang di repo `experiments` menjadi `tnr_tnm/...`.

## ADR-019: Evidence-Based Release sebagai Prinsip Publikasi
- **Konteks:** Ketiga repo sudah dipublikasikan dan klaim kualitas harus dapat diaudit dari commit, tes, benchmark, dan bukti lingkungan tanpa bergantung pada narasi atau hasil dari commit lain.
- **Keputusan:** Menerapkan lima aturan **Evidence-Based Release**: (1) source code punya commit yang jelas; (2) test results terkait dengan commit tersebut; (3) benchmark memiliki konfigurasi dan hasil tetap; (4) hardware dan emulator dibedakan; (5) setiap perubahan setelah release memiliki validasi baru. Detail, template evidence record, dan baseline Fase 2B ada di [EVIDENCE-BASED-RELEASE.md](EVIDENCE-BASED-RELEASE.md).
- **Konsekuensi:** Setiap catatan rilis/status mencantumkan repo + commit SHA, lingkungan/perintah tes, konfigurasi benchmark, dan label hardware/emulator. Status review tetap dicatat jujur (`UNREVIEWED` sampai judge kedua ada). Commit Fase 2B menjadi baseline awal; perubahan berikutnya wajib membuat evidence record baru dan tidak mewarisi status lulus begitu saja.

## ADR-020: Kontrol Inti Fase 3A dalam Crate `tar-control`
- **Konteks:** Fase 3 membutuhkan `TCK`, `TGM`, dan `TMR` sebelum tiga jalur kognisi dapat diintegrasikan, sementara `tar-core` sengaja dibekukan sebagai runtime inti zero-dependency dan `tar-edge-c3` fokus pada Profil A.
- **Keputusan:** Tambah satu crate `crates/tar-control` di repo [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime) dengan modul `tck` (policy immutable default-deny, registry modul dengan lifecycle eksplisit, routing ke jalur `Fast`/`Predictive`/`Deliberative`), `tgm` (goal manager zero-heap: sub-goal, prioritas, progres, `next_ready` deterministik), `tmr` (katalog spesialis + pemilihan berbasis resource), dan `plane` (`ControlPlane` yang menyatukannya). Crate `#![no_std]`, zero-heap, `#![forbid(unsafe_code)]`, hanya bergantung pada `tar-core`; `tar-core` dan `tar-edge-c3` tidak diubah.
- **Konsekuensi:** Kontrol inti dapat diuji di host dan dikompilasi untuk MCU tanpa menyentuh runtime inti atau firmware. Jalur kognisi nyata (`TRS`/`TWM`/`TRM`), adapter provider/LLM, dan persistensi goal tetap pekerjaan berikutnya. Properti baru masuk ledger `100x`; status review tetap `UNREVIEWED` sampai judge kedua ada. Detail: [PHASE-3A-CONTROL-CORE.md](PHASE-3A-CONTROL-CORE.md).

## ADR-021: Semantik Kegagalan dan Pemulihan TGM (Fase 3B)
- **Konteks:** Temuan judge round 1 (F9) menanyakan perilaku `TGM::fail` terhadap child goals; desain v1 sudah mendokumentasikan bahwa parent failure tidak cascade.
- **Keputusan:** A2+B1+C1+D1+E1 — `fail(parent)` tidak mengubah descendant; child tetap dalam state sendiri; `Failed` terminal tanpa retry; tidak ada cancellation; tidak ada recovery otomatis. Prinsip mutasi eksplisit dipertahankan.
- **Konsekuensi:** Perilaku v1 dipertahankan sebagai kontrak produksi; 9 tes konformasi permanen di `tar-runtime` mengunci ADR ini (Phase 3C). Detail: [ADR-021-goal-failure-and-recovery.md](ADR-021-goal-failure-and-recovery.md). Provenance permanen: commit `a18ba49d369d151365a7a55f9173f8d0304db1f1`, blob `957a83d2ce0a2ad5ec81f761da55d70add20c41f`.

## ADR-022: TCK sebagai Kapabilitas Control Plane, bukan Kernel Kognitif
- **Konteks:** Nama "Tiny Cognitive Kernel" menyiratkan eksekusi kognisi, padahal `tar-control::tck` + `plane` hanya policy, registry, dan routing (ADR-020). Discovery TRS/TWM/TRM/TCK menghasilkan kandidat ADR-C01; Gate 3 menerima B sebagai fondasi dengan Q3 terbuka.
- **Keputusan:** Terima **Opsi A+C** (owner, 2026-12-21): TCK tetap control plane di dalam `tar-control` tanpa perubahan perilaku; terminologi diklarifikasi — TCK = control plane, "kernel" = `tar-core`. Opsi B1/B2 (subsystem kognitif) ditolak dalam ADR ini dan memerlukan otorisasi terpisah.
- **Konsekuensi:** ADR-001/002/003/012/014/020/021 tetap konsisten; TCK tercantum di Profil C sesuai ADR-012, dan kompilasi MCU bukan bukti pemakaian di Profil A/B. Tidak ada perubahan kode, API, dependency, firmware, roadmap, atau milestone. Q3 tertutup; Q7 dan hipotesis D5a H1–H5 tetap terbuka. Detail: [ADR-022-tck-control-plane.md](ADR-022-tck-control-plane.md). Provenance: [PR #7](https://github.com/mosaic-cognitive-lab/ecosystem/pull/7), merge commit `b48021ba498e51ea757adf09de4dcaa230767641`.

## ADR-023: Koordinasi sebagai Sifat Topologi, bukan Modul Kelima
- **Konteks:** Discovery TRS/TWM/TRM/TCK (ADR-C05) menanyakan pemilik wewenang koordinasi. Audit baseline: `ControlPlane::route()` hanya routing internal; koordinasi lintas-node tidak ada pada revisi yang diaudit.
- **Keputusan:** Opsi D — routing internal tetap di `ControlPlane`, koordinasi lintas-node menjadi peran gateway secara konseptual, TCK tetap control plane (ADR-022), tanpa modul kelima. Gateway/transport/API tidak diotorisasi oleh ADR ini.
- **Konsekuensi:** ADR-001/002/003/012/020/021/022 tetap konsisten; Q5/Q6/Q8 tetap terbuka. Detail: [ADR-023-coordination-topology.md](ADR-023-coordination-topology.md). Provenance: [PR #9](https://github.com/mosaic-cognitive-lab/ecosystem/pull/9), merge commit `2642871f342f6a298c16e0f728ede19ba190355f`.

---

## Backlog Keputusan Terbuka

1. Strategi enkripsi/autentikasi ringan `MQTT` di jaringan lokal antara ESP32 dan Gateway RPi 5 / PC (TLS vs PSK/HMAC).
2. Integrasi **ESP32-DevKitC** & **ESP32-S3** (butuh `xtensa` via `espup`); ESP32-C3 sudah boot di emulator dan COM3 (ADR-016).
3. Adapter `tar-store-flash` (`embedded-storage` + `sequential-storage`) dan sensor ADC nyata untuk menggantikan feed sintetis firmware.
