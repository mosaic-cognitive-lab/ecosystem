# Glosarium Akronim & Istilah Kunci

Daftar singkat istilah yang digunakan di seluruh dokumentasi. Untuk konteks lengkap, ikuti tautan ke dokumen utama.

| Singkatan / Istilah | Kepanjangan | Definisi Singkat | Rujukan |
| :--- | :--- | :--- | :--- |
| **TCMP** *(d/h TCP/CMP)* | Tiny Cognitive Message Protocol | Protokol pesan internal *transport-agnostic* dengan frame biner + CRC32 (`tar-wire`; ADR-010). | [PROTOCOLS-AND-CONTRACTS.md](PROTOCOLS-AND-CONTRACTS.md) |
| **DCS** | Distributed Cognitive System | Lapisan distribusi & kolaborasi modul TCS lintas perangkat (MCU → Gateway → Server). | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **Deliberative Path** | Jalur Deliberatif | Reasoning iteratif (`TRM`) yang melibatkan memori (`TNR`/`TNM`). | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **Fast Path** | Jalur Cepat | Pemrosesan refleks lokal berlatensi rendah menggunakan `TRS`. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **HSI** | Hierarchical Sparse Intelligence | Pemisahan routing internal (MoE) dari routing eksternal (antar-modul/agen). | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **JEPA** | Joint-Embedding Predictive Architecture | Pendekatan prediksi di ruang laten yang menginspirasi `TWM`. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **MAF** | Microsoft Agent Framework | Framework agen .NET yang dievaluasi sebagai referensi/backend opsional. | [ECOSYSTEM-AND-REFERENCES.md](ECOSYSTEM-AND-REFERENCES.md) |
| **MCU** | Microcontroller Unit | Perangkat komputasi sangat terbatas (mis. ESP32-C3 / ESP32-S3, SRAM 320–512 KB). | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **MoE** | Mixture of Experts | Routing internal di dalam satu model ke sub-jaringan spesialis. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **`no_std`** | Rust No Standard Library | Mode kompilasi Rust tanpa OS/heap untuk bare-metal MCU. | [ECOSYSTEM-AND-REFERENCES.md](ECOSYSTEM-AND-REFERENCES.md) |
| **`postcard`** | Postcard Serialization | Format serialisasi biner `no_std` berbasis `serde` untuk kawat & flash MCU. | [ECOSYSTEM-AND-REFERENCES.md](ECOSYSTEM-AND-REFERENCES.md) |
| **Predictive Path** | Jalur Prediktif | Pemrosesan antisipatif berbasis `TWM` sebelum eskalasi ke reasoning penuh. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **RSI** | Recursive Self-Improvement | Perbaikan diri bertahap yang dibatasi validasi, *versioning*, dan *rollback* (`TCL`). | [MEMORY-MODEL.md](MEMORY-MODEL.md) |
| **TAR** | Tiny Agent Runtime | Lapisan eksekusi agen independen (inti **`tar-core`** ditulis di Rust `#![no_std]`). | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TAR-0** | Tiny Agent Runtime v0 | Kontrak perilaku v0 (berasal dari baseline Zero C#, diimplementasi di `crates/tar-core` repo `tar-runtime`). | [DESIGN-DECISIONS.md](DESIGN-DECISIONS.md) |
| **TAR-Edge** | Tiny Agent Runtime (Edge) | Profil A (ESP32-C3) dan Profil B (ESP32-S3) berbasis `tar-core` Rust `#![no_std]`. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TAR-Server** | Tiny Agent Runtime (Server) | Profil C/D (Gateway RPi 5 / PC / Server) berbasis Rust `std`. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TCK** | *Control plane* (nama lama "Tiny Cognitive Kernel") | Kapabilitas *control plane* di `tar-control`: policy, registry, routing — bukan eksekusi kognisi. "Kernel" = `tar-core` (ADR-022). Berada di Profil C sesuai ADR-012; kompilasi MCU bukan bukti pemakaian di A/B. | [ADR-022-tck-control-plane.md](ADR-022-tck-control-plane.md) |
| **TCL** | Tiny Continual Learning | *Learning & development*: adaptasi/RSI terkontrol berversi & rollback. | [MEMORY-MODEL.md](MEMORY-MODEL.md) |
| **TCS** | Tiny Cognitive Systems | Keluarga modul kognitif dengan prinsip *intelligence on demand*. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TDE** | Tiny Delegation Engine | Delegasi tugas dari node terbatas ke node lebih kuat beserta *fallback*. | [PROTOCOLS-AND-CONTRACTS.md](PROTOCOLS-AND-CONTRACTS.md) |
| **TGM** | Tiny Goal Manager | *Goal & project manager*: dekomposisi *sub-goal*, prioritas, progres. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TMR** | Tiny Model Registry | *Specialist registry*: katalog dan pemilih model berdasarkan kebutuhan. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TNM** | Tiny Neuromorphic Memory | Memori asosiatif, *sparse*, dan temporal (versi `-lite` di Profil B). | [MEMORY-MODEL.md](MEMORY-MODEL.md) |
| **TNR** | Tiny Neural RAM | Memori kerja neural berkapasitas kecil dan akses cepat. | [MEMORY-MODEL.md](MEMORY-MODEL.md) |
| **TRM** | Tiny Recursive Model | *Chief reasoning officer*: reasoning iteratif & koreksi diri. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TRS** | Tiny Reflex System | *Rapid response team*: respons cepat/lokal (aturan di A, TinyML di B). | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **TWM** | Tiny World Model | *Prediction & simulation team*: prediksi laten terinspirasi JEPA. | [ARCHITECTURE.md](ARCHITECTURE.md) |
| **WDT** | Watchdog Timer | Pewaktu perangkat keras MCU yang me-reset chip bila loop tidak mengembalikan kontrol. | [ARCHITECTURE.md](ARCHITECTURE.md) |
