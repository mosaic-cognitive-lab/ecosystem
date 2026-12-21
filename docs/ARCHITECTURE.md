# Arsitektur Sistem: TCS × DCS × TAR (Revisi Siap-MCU)

Dokumen ini menjelaskan struktur inti ekosistem AI modular dan terdistribusi, sudah diperbarui dari hasil tinjauan 6 gambar di `images/`, spesifikasi `TAR-0` historis, serta penyesuaian ketat agar **dapat diimplementasikan secara nyata di MCU (ESP32-C3/S3)**.

*(sources: `Ekosistem AI modular dan terdistribusi.docx`, `images/*.jpg`, arsip spesifikasi TAR-0)*

## 1. Tiga Lapisan Inti & Topologi Fisik Nyata

Mengacu pada `Arsitektur-DCS.jpg` dan `TCS-Edge-Intelligence.jpg`, topologi fisik sistem berbentuk **berjenjang (*tiered*)** — bukan semua modul ditanamkan di setiap MCU:

```mermaid
flowchart TD
    subgraph P1["Profil A: MCU Sensor/Refleks (ESP32-C3)"]
        S1["Sensor Suhu / Tanah / Gerak / Getaran"] --> E1["tar-core (no_std, no-heap)\nTRS statis + RTC Deep Sleep\nFlash Journal: planned"]
    end

    subgraph P2["Profil B: MCU Edge-AI (ESP32-S3 + PSRAM)"]
        S2["Mic Array / Sensor Cepat"] --> E2["tar-core (no_std)\nTRS + TinyML opsional + TNM-lite"]
    end

    subgraph P3["Profil C: Edge Gateway / Lokal (RPi 5 / PC i5-7500 16 GB)"]
        GW["MQTT Broker + TAR-Server (Rust std)\nTCK + TGM + TMR + TDE + SQLite/WAL"]
        GW --> MEM["TNR / TNM + TWM + Dashboard HTTP"]
    end

    subgraph P4["Profil D: Compute Server / Cloud Opsional"]
        SRV["TRM Berat + Submodel Spesialis\n(Vision / Language / Prediction / Coding)"]
        SRV --> TCL["TCL (Evaluasi, Versioning, Rollback)"]
    end

    E1 <-->|"TCMP (binary+CRC32) via MQTT/UART/ESP-NOW"| GW
    E2 <-->|"TCMP (binary+CRC32) via MQTT/WS"| GW
    GW <-->|"TCMP via gRPC/HTTP/WS (TDE)"| SRV
    GW -.->|"Opsional: Cloud Sync (MQTT/HTTPS)"| CLD["Cloud Backup / Remote Alert"]
```

| Lapisan | Prinsip Utama | Tanggung Jawab |
| :--- | :--- | :--- |
| **TCS** (*Tiny Cognitive Systems*) | *Intelligence on demand* — *"No single model needs to know everything."* | Merakit modul kognitif kecil yang spesialis dan kolaboratif. |
| **DCS** (*Distributed Cognitive System*) | *Intelligence everywhere, heavy reasoning somewhere.* | Mendistribusikan & mengoordinasikan modul lintas node (MCU → Gateway → Server). |
| **TAR** (*Tiny Agent Runtime*) | Agen adalah **data persisten**, bukan thread/stack yang hidup terus. | Menjalankan giliran (*turn*) kooperatif berbatas, menyimpan transisi state, melepas memori sementara. |

## 2. Profil Deployment Bertingkat (Perbaikan Arsitektur untuk MCU)

Sebelumnya 11 modul tampak seolah berada di semua node. Agar realistis untuk SRAM 320–512 KB dan Flash 4 MB tanpa GC, ekosistem dibagi menjadi **4 profil deployment**:

| Profil | Target Hardware | Stack Inti | Modul Aktif | Sengaja Ditiadakan di Node Ini |
| :--- | :--- | :--- | :--- | :--- |
| **A — Edge Tiny** | **ESP32-C3** (RISC-V, ~400 KB SRAM) | Rust `#![no_std]`, zero-heap, `tar-core` | **`tar-edge-c3`**: `tar-core`, `TRS` (threshold/hysteresis), alert `TCMP`, runtime `SleepUntil`, perencana RTC Deep Sleep, UART (`esp-println`); **berikutnya (planned)**: `FlashJournal` (`sequential-storage`), adapter `MQTT`/ESP-NOW, sensor ADC | `TRM`, `TNR`, `TNM` penuh, `TCL`, `TGM` penuh, heap allocator, refleksi JSON |
| **B — Edge AI** | **ESP32-S3** (Xtensa, ~512 KB SRAM ± PSRAM) | Rust `#![no_std]` (+ FFI TinyML C++ bila perlu) | Profil A + `TRS` TinyML (mis. suara/getaran), `TNM-lite` (tabel asosiatif/ring kecil), fallback lokal | `TRM` generatif besar, `TCL` training, broker MQTT, database SQL |
| **C — Edge Gateway / Lokal** | **Raspberry Pi 5** atau **PC i5-7500 / 16 GB RAM** | Rust `std` (`TAR-Server`) + Python opsional | `TCK`, `TGM`, `TMR`, `TDE`, `TNR`, `TNM`, `TWM`, `MQTT Broker`, SQLite/WAL, Dashboard HTTP | Training LLM besar (didelegasikan ke Profil D) |
| **D — Compute / Cloud** | Server GPU / Cloud *(opsional)* | Rust `std` + Python/C++ | `TRM` berat, submodel spesialis (`Vision`, `Language`, `Prediction`, `Coding`), `TCL` versi & evaluasi | Tidak boleh jadi syarat tunggal bagi refleks lokal node A/B |

### Status Implementasi Fase 2A-2B (per 2026-12-20, Fase 2B selesai)
- `crates/tar-core` (`#![no_std]`, zero-heap) + `crates/tar-wire` (TCMP v0.1 + CRC32) + `crates/tar-store-host` (Binary WAL) sudah ada di repo [`tar-runtime`](https://github.com/mosaic-cognitive-lab/tar-runtime).
- `crates/tar-edge-c3` (Profil A): library TRS/alert/sleep/runtime dan firmware ESP32-C3 (`esp-hal 1.2.3`, feature `firmware`) sudah ada; bukti boot/trace di ESP-EMU v1.5.0 dan cold-boot board COM3 tercatat di [README crate](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-edge-c3/README.md), `crates/tar-edge-c3/evidence/`, dan ADR-016.
- `tnr_tnm/` (Profil C, riset) di repo [`experiments`](https://github.com/mosaic-cognitive-lab/experiments): model referensi kecil `TNR`/`TNM` deterministik sudah ada; lihat [MEMORY-MODEL.md](MEMORY-MODEL.md) §3 dan ADR-017.
- Rincian hasil 34 tes Rust, 30 tes Python, 8 properti, dan review: [STATUS-PHASE-2B.md](STATUS-PHASE-2B.md), [REVIEW-PHASE-2B.md](REVIEW-PHASE-2B.md).

### Batasan Teknis MCU yang Mengikat Desain `tar-core`
1. **Zero-heap & `#![no_std]`:** tidak ada `malloc`/`Box`/`Vec` wajib di `tar-core`; seluruh struktur memakai kapasitas `const generic` dan slice `&mut [u8]` dari pemanggil (`TurnArena`).
2. **Agen = data persisten + *deep sleep* alami:** karena tidak ada *native stack* yang disimpan antar-turn (`TAR-0` §6), transisi `SleepUntil` memetakan langsung ke **ESP32 RTC Deep Sleep** untuk hemat daya baterai.
3. **Format biner & tahan *flash wear*:** gunakan `TCMP` biner (+ CRC32; `postcard` opsional untuk skema kompleks) di kawat/flash MCU, dan `sequential-storage` agar siklus hapus-tulis (*erase cycles*) flash minim.
4. **Abstraksi waktu & storage:** `Clock` dan `PersistentStore` adalah *trait* tipis — kode scheduler yang sama persis berjalan di unit test PC, file/SQLite gateway, dan flash ESP32.
5. **Pengaman *watchdog*:** eksekusi kooperatif wajib mengembalikan kontrol setelah `MaxSteps` / budget `pump()` agar hardware *watchdog timer* (WDT) MCU tidak reset.

## 3. Peta Modul (11 Komponen) & Metafora Tim

Menggabungkan dokumen sumber dan tabel organisasi di `images/Inntelligent-On-Demand.jpg`:

| Kategori | Modul | Nama Lengkap | Peran Tim (`images/`) | Profil Minimum |
| :--- | :--- | :--- | :--- | :--- |
| **Kontrol** | `TCK` | *Control plane* (bukan kernel kognitif; "kernel" = `tar-core`) | *Control plane*: policy, registry, routing — bukan eksekusi kognisi | C (ADR-012); kompilasi MCU bukan bukti pemakaian di A/B |
| **Kontrol** | `TGM` | Tiny Goal Manager | *Goal and project manager* (sub-goal, prioritas, progres) | C |
| **Eksekusi** | `TAR` | Tiny Agent Runtime | *Operations manager* (turn berbatas, kontrak, state) | **A** (`tar-core`) |
| **Eksekusi** | `TMR` | Tiny Model Registry | *Specialist registry* (katalog model & kebutuhan resource) | C |
| **Eksekusi** | `TDE` | Tiny Delegation Engine | Mesin delegasi node lemah → kuat + *fallback* | A/B (klien), C/D (server) |
| **Kognisi** | `TRS` | Tiny Reflex System | *Rapid response team* (*fast path* lokal) | **A** (aturan), **B** (TinyML) |
| **Kognisi** | `TWM` | Tiny World Model | *Prediction & simulation team* (prediksi laten / JEPA) | C |
| **Kognisi** | `TRM` | Tiny Recursive Model | *Chief reasoning officer* (reasoning iteratif & koreksi diri) | C/D |
| **Memori** | `TNR` | Tiny Neural RAM | *Knowledge & memory dept.* (memori kerja neural) | C |
| **Memori** | `TNM` | Tiny Neuromorphic Memory | *Knowledge & memory dept.* (asosiatif, *sparse*, temporal) | B (`-lite`), C |
| **Evolusi** | `TCL` | Tiny Continual Learning | *Learning & development* (adaptasi/RSI berversi & rollback) | C/D |

> **Terminologi (ADR-022):** `TCK` adalah kapabilitas *control plane* di `tar-control` (policy, registry, routing), bukan "kernel kognitif". Kata "kernel" mengacu pada `tar-core`. `TCK` berada di Profil C sesuai ADR-012; keberhasilan kompilasi untuk MCU **bukan** bukti bahwa TCK dipakai di Profil A/B.

### Routing lokal vs koordinasi gateway (ADR-023) `[HYP]`

`ControlPlane::route()` mengambil keputusan **routing internal** — path, modul, model, dan `NodeId` statis — di dalam satu proses kontrol. Ini bukan koordinasi antar-node. Menurut Opsi D ADR-023, koordinasi lintas-node adalah **peran gateway konseptual** (Profil C), yaitu sifat topologi/deployment, bukan modul kelima dan bukan wewenang baru bagi `TCK` (tetap *control plane*, ADR-022). Mekanisme transport, identitas/lokasi, dan penanganan timeout/idempotency **belum diimplementasikan** dan berlabel `[HYP]`. Narasi ini hanya klarifikasi konseptual; tidak mengotorisasi kode, API, protokol, firmware, roadmap, atau milestone baru.

## 4. Tiga Jalur Pemrosesan & Rekonsiliasi Gambar

```mermaid
flowchart LR
    IN["Input / Sensor / Event"] --> TCK["TCK (Router & Policy)"]
    TCK -->|"Rutin / latensi rendah"| FAST["Fast Path: TRS"]
    TCK -->|"Dapat diantisipasi"| PRED["Predictive Path: TWM"]
    TCK -->|"Kompleks / ambigu"| DELIB["Deliberative Path: TRM + TNR/TNM"]
    PRED -->|"Error prediksi tinggi"| DELIB
    DELIB -->|"Delegasi spesialis"| SUB["Submodel: Vision / Language / Prediction / Coding"]
    DELIB -->|"Butuh API/tool eksternal"| EXT["Specialized Agent + Tools + External API"]
    FAST --> OUT["CommitTurn -> Aksi (via TAR)"]
    PRED --> OUT
    SUB --> OUT
    EXT --> OUT
    OUT -.->|"Hanya pengalaman tervalidasi"| TCL["TCL (Versioned & Rollback)"]
```

**Catatan rekonsiliasi hasil review 6 gambar (`images/`):**
1. **`Hierarchical-Model-Orchestration.jpg` vs `.docx`:** gambar menaruh *Prediction* sebagai `Submodel C` di bawah `TRM`, sedangkan `.docx` menempatkan `TWM` sebagai jalur prediktif tersendiri. Rekonsiliasi: **`TWM`** tetap jalur antisipasi ringan mandiri (*predictive path* di Profil C); **`Submodel Prediction`** opsional dipakai `TRM` untuk prediksi berat/domain khusus.
2. **`TCS-spesialisasi-eksternal-independen.jpg`:** menegaskan pola **agen spesialis terisolasi** (punya `Tools` & `External API/KB` sendiri tanpa wajib berbagi `TNR/TNM`). Ini didukung di `TAR` lewat *allowlist* kapabilitas per agen.
3. **`Arsitektur-DCS.jpg` — catatan ketidaksesuaian:** kotak Gateway menyebut `OpenCV Inference ("incoming data / images")` meski Node 1–4 bukan kamera (suhu, tanah, gerak, getaran). Untuk implementasi nyata, bedakan **inferensi numerik/time-series** untuk Node 1–4 dari **modul kamera opsional** bila memakai OpenCV.
4. **`TCS-Edge-Intelligence.jpg` — catatan ilustrasi:** angka `45ms`, `98%`, dan label `MIC ARRAY v1.2` berasal dari gambar konsep AI-generated — **jangan** dipakai sebagai klaim benchmark sebelum diukur pada hardware asli.
5. **Typo nama file:** `Inntelligent-On-Demand.jpg` dan `TCS-Inntelligent-On-Demand.jpg` memiliki salah ketik di nama file; nama dibiarkan apa adanya agar tautan/riwayat file pengguna tidak rusak.
