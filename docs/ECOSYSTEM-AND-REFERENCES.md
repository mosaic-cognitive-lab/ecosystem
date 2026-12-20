# Ekosistem, Evaluasi Bahasa & Crate Rust `no_std`

Dokumen ini merangkum evaluasi **Rust vs C++ vs Zero C#**, daftar **crate Rust `no_std`** terverifikasi dari `crates.io` untuk implementasi MCU/Gateway, posisi referensi eksternal, serta visi jangka panjang 2030–2032.

*(sources: `Ekosistem AI modular dan terdistribusi.docx`, `images/*.jpg`, baseline TAR-0 historis, repo `mosaic-cognitive-lab`, pemeriksaan toolchain lokal & `crates.io`)*

## 1. Toolchain Lokal Terverifikasi (2026-12-20)

| Alat | Status Lokal | Kegunaan |
| :--- | :--- | :--- |
| `rustc` / `cargo` | **1.100.1** (terpasang; naik dari 1.99.1 di Fase 2B) | Compiler utama `tar-core` & runtime. |
| Target `x86_64-pc-windows-msvc` | **Terpasang** | Build & test host (`TAR-0` / `TAR-Server`). |
| Target `riscv32imc-unknown-none-elf` | **Terpasang** | Build bare-metal **ESP32-C3** (RISC-V). |
| Target `xtensa-esp32s3-none-elf` | Belum terpasang | Diperlukan nanti via `espup` untuk **ESP32-S3**. |
| `espflash` | **4.7.0** (terpasang) | Flashing & serial monitor ESP32. |
| `dotnet` | **10.0.405** (terpasang) | Build baseline referensi Zero C# (arsip historis, tidak diubah). |
| `gcc` / `g++` | Tidak ditemukan di PATH | Tidak menghambat alur Rust saat ini. |

## 2. Evaluasi Bahasa: Rust vs C++ vs Zero C#

| Kriteria | **Rust `#![no_std]` *(Dipilih)*** | C / C++ | Zero C# *(Baseline Awal)* |
| :--- | :--- | :--- | :--- |
| **Jalan di ESP32-C3/S3** | Ya, kelas satu (`esp-hal`, `riscv32imc`) | Ya, dukungan vendor terluas | Belum mendukung MCU bare-metal |
| **Satu core untuk Host + MCU** | **Ya** (`tar-core` identik di PC & ESP32) | Ya, tapi butuh disiplin ekstra | Tidak (hanya x64/WASM) |
| **Keamanan memori tanpa GC** | Dicek *borrow checker* saat compile | Manual (rawan *use-after-free* di arena) | Manual + Debug guard |
| **Error handling (`DD-008`)** | `Result<T, TarError>` bawaan | Error code / tanpa exception | `Result` manual (`finally` terlewati saat throw) |
| **FFI untuk TinyML/SDK vendor** | Mudah panggil C bila perlu | Native | Terbatas |

**Kesimpulan:** **Rust `#![no_std]`** untuk seluruh runtime (`tar-core`, `TAR-Server`, `TAR-Edge`). **C/C++** dipakai hanya sebagai adapter FFI tipis bila suatu modul TinyML/SDK vendor (mis. ESP-SR / TensorFlow Lite Micro) belum punya crate Rust setara. **Python** opsional untuk eksperimen neural Fase 2 (`TNR`, `TNM`, `TWM`, `TRM`).

## 3. Matriks Crate Rust `no_std` (untuk Lapisan Adapter Fase 2–4)

> **`crates/tar-core` sendiri tetap zero-dependency** (ADR-014). Crate berikut dipilih untuk lapisan adapter (`tar-store-flash`, `tar-edge-esp`, `tar-host-std`) ketika masuk Fase 2 & Fase 4:

| Crate | Versi Referensi (`crates.io`) | `no_std` / No-Heap | Peran dalam Ekosistem |
| :--- | :--- | :---: | :--- |
| `heapless` | `0.9.4` | Ya | Koleksi kapasitas tetap (`Vec`, `String`, `FnvIndexMap`, `spsc`) untuk adapter MCU. |
| `postcard` | `1.2.0` | Ya (dengan `serde`) | Serialisasi biner sangat ringkas untuk `CMP` (`MQTT`/UART) & record flash. |
| `serde` | `1.x` (`default-features = false`) | Ya | Trait derive serialisasi lintas `postcard` & `serde-json-core`. |
| `serde-json-core` | `0.6.0` | Ya | JSON tanpa heap bila suatu adapter MCU terpaksa bicara dengan API JSON. |
| `crc` | `3.2.1` | Ya | Checksum CRC32 untuk integritas paket & deteksi *torn-write* di flash. |
| `embedded-storage` | `0.3.2` | Ya | Trait abstraksi baca/tulis/hapus flash standar. |
| `sequential-storage` | `8.0.2` | Ya | Key-value & queue *wear-leveled* di flash MCU (`TAR-0` durable store di ESP32). |
| `esp-hal` | **`=1.2.3`** (terpakai; 1.3.0 gagal link layout) | Ya | HAL bare-metal untuk ESP32-C3 / ESP32-S3. Firmware `tar-edge-c3` juga memakai `esp-println =0.18.0` (`esp32c3`,`uart`), `esp-backtrace =0.20.0`, `esp-bootloader-esp-idf =0.6.0`. |
| `esp-storage` | `0.11.0` | Ya | Akses flash internal Espressif untuk `sequential-storage`. |
| `embassy-executor` / `embassy-time` | *(sesuaikan versi `esp-hal`)* | Ya | Async runtime kooperatif di lapisan adapter jaringan/sensor ESP32 *(opsional; `tar-core` tetap sinkron!)*. |
| `rust-mqtt` (`rust_mqtt`) | *(verifikasi saat Fase 4)* | Ya (`embedded-io-async`) | Klien MQTT ringan untuk komunikasi Profil A/B ↔ Gateway RPi 5 / PC. |
| `defmt` | *(verifikasi saat Fase 4)* | Ya | Logging biner hemat RAM/Flash untuk debugging MCU. |

> *Catatan versi:* `esp-hal 1.3.0` tidak dipakai karena gagal menaut pada `tar-edge-c3`; `=1.2.3` terbukti build, merge, boot di ESP-EMU v1.5.0 dan COM3. Sebelum menyalin versi `embassy-*` atau `esp-hal` ke adapter MCU lain, verifikasi ulang matriks kompatibilitas `esp-hal` + `esp-rtos`/embassy driver. Eksperimen `TNR`/`TNM` memakai Python 3.15.2 + numpy 2.5.5.

## 4. Posisi Terhadap Referensi Ekosistem (Anti Lock-In — ADR-008)

| Referensi | Pelajaran yang Diambil | Batas Penggunaan |
| :--- | :--- | :--- |
| **Baseline TAR-0 historis** | Spesifikasi normatif `TAR-0`, 6 state lifecycle, `CommitTurn`, `ProbeArena`/`ProbeSteadyState`. | Arsip Zero C#; tidak diubah langsung. |
| **[`mosaic-cognitive-lab/ecosystem`](https://github.com/mosaic-cognitive-lab/ecosystem)** | Dokumen, arsitektur, roadmap, status & review. | Repo dokumentasi; tidak berisi kode runtime. |
| **[`mosaic-cognitive-lab/tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime)** | Workspace Rust `crates/*` + `verify/` + `evidence/`. | Implementasi aktif TAR-0/edge. |
| **[`mosaic-cognitive-lab/experiments`](https://github.com/mosaic-cognitive-lab/experiments)** | `tnr_tnm/` (Python). | Eksperimen memori; bukan arsitektur final. |
| **LangGraph** | Alur kontrol berbasis graf/state & *checkpointing*. | Referensi konsep; bukan mesin orkestrasi wajib. |
| **OpenClaw** | Ekosistem agen modular & penggunaan *tool*. | Referensi pola integrasi. |
| **ESP-Claw / XiaoZhi** | Pola agen/asisten ringan di ESP32 & efisiensi jaringan. | Acuan desain `TAR-Edge` (Profil A/B). |
| **Microsoft Agent Framework (MAF)** | Abstraksi runtime enterprise & interoperabilitas. | Opsional di lapisan Gateway/Server saja; tidak mengunci `tar-core` atau MCU. |

## 5. Visi Jangka Panjang: Narasi 2030–2032

1. **Dari ukuran model → memori persisten:** model generatif cepat *obsolete*; memori terstruktur (`TNR`/`TNM`), state eksplisit, dan jejak eksperimen tetap bernilai.
2. **Dari *prompting* ad-hoc → *goal engineering*:** dekomposisi, prioritas, dan pelacakan goal jangka panjang (`TGM`).
3. **Dari pelatihan terpusat → *collective learning*:** adaptasi tervalidasi, berversi, dan bisa di-*rollback* (`TCL`).
4. **Aset riset bertahap:** eksperimen kecil pada hardware terbatas (ESP32, RPi 5, i5-7500) tetap berguna meski backend model terus berganti.
