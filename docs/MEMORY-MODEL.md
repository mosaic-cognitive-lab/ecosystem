# Model Memori & Evolusi (TAR-0 + MCU + TNR/TNM/TCL)

Dokumen ini menyatukan model memori eksekusi `TAR-0` (dari arsip `MEMORY-MODEL.md` baseline TAR-0), penyesuaian ketat untuk **SRAM/Flash MCU**, serta lapisan memori kognitif jangka panjang (`TNR`, `TNM`, `TCL`).

*(sources: `Ekosistem AI modular dan terdistribusi.docx`, arsip `MEMORY-MODEL.md` baseline TAR-0)*

## 1. Lima Kelas Memori Runtime (`TAR-0` → Rust `#![no_std]`)

| Kelas Memori | Lokasi Fisik (Host / MCU) | Isi | Aturan Lifetime & Batas |
| :--- | :--- | :--- | :--- |
| **1. Process-lifetime** | `static` / array `const generic` di RAM | Index scheduler, ring queue event, tabel timer, registri tool statis, counter diagnostik | Dialokasikan sekali saat boot; **tidak boleh tumbuh tanpa batas**. |
| **2. Durable memory** | Host: `WalStore` (`tar-store-host`) / SQLite · MCU: **Flash** (`sequential-storage`, belum dibuat) · emulator/board C3: penanda + deadline di RTC fast RAM (bukti deep sleep Fase 2B) | Definisi agen, state & `StateRevision`, event belum selesai, timer `SleepUntil`, outbox | Sumber kebenaran (*authoritative*). Tidak boleh berisi pointer, slice, handle, atau referensi RAM. |
| **3. Turn-lifetime** | **`TurnArena<'a>`** (slice `&mut [u8]` statis) | Snapshot turn, buffer parsing sementara, payload proposal state | Wajib di-`reset()` pada **setiap** outcome (`Completed`, `Yielded`, `SleepUntil`, `WaitingForEvent`, `Failed`). |
| **4. Scratch memory** | Sub-mark `TurnArena::mark()` / `restore()` | Komputasi lokal, serialisasi/deserialisasi paket | Kapasitas tetap; penuh → kembalikan `TarError::CapacityExceeded` (dilarang *silent drop*). |
| **5. Host-owned resource** | Dimiliki adapter I/O | Socket, UART, SPI/I2C, file handle, koneksi MQTT | Tidak boleh masuk ke state agen atau hidup melewati `SleepUntil` / reset MCU. |

> **Keunggulan Rust atas Zero C#:** pada Zero C#, mencegah referensi *dangling* setelah `Arena.Reset()` mengandalkan disiplin & Debug guard. Di Rust `tar-core`, `#![forbid(unsafe_code)]` dan *borrow checker* memblokir referensi hidup keluar dari `TurnArena` langsung saat kompilasi.

## 2. Estimasi Budget Memori MCU (Konservatif — Wajib Diukur di Hardware)

Angka berikut adalah **batas desain awal (target budget)** untuk memandu ukuran `const generic` pada Profil A/B, **bukan** hasil pengukuran akhir:

| Target | SRAM Fisik (kira-kira) | Alokasi Desain `tar-core` | Sisa untuk Wi-Fi/MQTT/HAL/Stack | Penyimpanan Durabel |
| :--- | :--- | :--- | :--- | :--- |
| **ESP32-C3** *(Profil A)* | ~400 KB | **≤ 16–32 KB** statis (`MAX_AGENTS=4`, `MAX_QUEUE=16`, `MAX_PAYLOAD=128–256 B`, `TurnArena=4 KB`) | Mayoritas SRAM tersisa untuk stack radio Wi-Fi/BLE & MQTT | Partisi Flash khusus via `sequential-storage` (CRC + *wear leveling*) |
| **ESP32-S3** *(Profil B)* | ~512 KB (+ PSRAM opsional) | **≤ 32–64 KB** statis (+ buffer TinyML / `TNM-lite` di PSRAM bila tersedia) | Cukup untuk `embassy` / driver mic / radio | Partisi Flash + opsional *LittleFS* / ring log di PSRAM |
| **Gateway / PC** *(Profil C)* | 4–16 GB RAM | Dikonfigurasi lega (mis. ribuan event, payload KB–MB) | Tersedia untuk `TNR`/`TNM`/`TWM`/broker | File WAL / SQLite |

## 3. Lapisan Memori Kognitif & Evolusi (`TNR`, `TNM`, `TCL`)

```mermaid
flowchart TD
    OBS["Observasi / Event / Hasil Aksi"] --> ST["Durable State TAR-0\n(Flash MCU / WAL-SQLite Gateway)"]
    ST -->|"Profil B (ringkas)"| TNML["TNM-lite: Tabel Asosiatif / Ring Pola"]
    ST -->|"Profil C (penuh)"| TNR["TNR: Tiny Neural RAM\n(Working Memory Neural)"]
    ST -->|"Profil C (penuh)"| TNM["TNM: Tiny Neuromorphic Memory\n(Asosiatif, Sparse, Temporal)"]
    TNR <--> TRM["TRM (Deliberative Reasoning)"]
    TNM <--> TRM
    TNM -.->|"Pola & antisipasi"| TWM["TWM (World Model)"]
    TNR --> VAL["Validasi Pengalaman (Policy / TCK)"]
    TNM --> VAL
    VAL -->|"Lolos validasi"| TCL["TCL: Tiny Continual Learning\n(Versi Baru + Evaluasi + Rollback)"]
```

| Komponen | Fungsi Utama | Profil | Status Spesifikasi |
| :--- | :--- | :--- | :--- |
| **Durable State `TAR-0`** | State eksplisit, identitas, revisi, timer, outbox. | **A, B, C, D** | **Diimplementasi di `crates/tar-core` (trait + `InMemoryStore`), `WalStore` (`tar-store-host`), dan dipakai `tar-edge-c3`.** |
| **`TNR`** (*Tiny Neural RAM*) | Memori kerja neural kecil untuk reasoning iteratif (`TRM`). | **C** (eksperimen Python) | **Model referensi Fase 2B** di [`tnr_tnm/tnr.py`](https://github.com/mosaic-cognitive-lab/experiments/blob/main/tnr_tnm/tnr.py): matriks slot `slots x dim` float32 + gate per slot (lihat §3.1). Bentuk tensor final belum ditetapkan. |
| **`TNM`** (*Tiny Neuromorphic Memory*) | Memori **asosiatif, *sparse*, dan temporal** (versi `-lite` di S3). | **B (`-lite`), C** | **Model referensi Fase 2B** di [`tnr_tnm/tnm.py`](https://github.com/mosaic-cognitive-lab/experiments/blob/main/tnr_tnm/tnm.py): peta bobot jarang per token sumber, decay + pruning (lihat §3.1). Belum ada versi firmware/S3. |
| **`TCL`** (*Tiny Continual Learning*) | Adaptasi/RSI terkontrol dari pengalaman tervalidasi dengan **versioning & rollback**. | **C, D** | Prinsip ditetapkan; kriteria validasi & batas *immutable* TBD (Fase 5). |

### 3.1 Hasil Terukur Fase 2B ([`tnr_tnm/results.md`](https://github.com/mosaic-cognitive-lab/experiments/blob/main/tnr_tnm/results.md), seed 0..4, 30 tes `unittest`)
- **TNR kapasitas:** recall 1.000 untuk 2/4/8/16 slot (`dim=32`); overload 2x turun ke 0.500 (slot ring menimpa pola lama). Footprint logis `slots*dim*4 + slots*4 + slots*1` byte - matriks float32 + gate float32 + occupancy bool (mis. 4 slot x 32 dimensi = 512 + 16 + 4 = 532 byte).
- **TNR gating:** gate 0.1 mempertahankan target (akurasi 1.000); gate 1.0 menimpa target (0.000).
- **TNM prediksi:** akurasi 0.995 (min 0.992, max 1.000) vs baseline uniform 0.0417; rata-rata 21.6 entri jarang dari 576 (density 0.037); 173 byte logis vs 2.304 byte matriks dense (vocab 24).
- **TNM lupa:** decay 0.75 + prune 0.03 menghapus semua entri pada langkah 20 (akurasi 1.000 → 0.000); decay 0.95 mempertahankan 16 entri, akurasi 1.000, retained mass 0.2146 pada langkah 30.
- Batas: model referensi sintetis, bukan jaringan terlatih; footprint tidak menghitung overhead interpreter Python.

## 4. Pemisahan Memori Persisten vs Model

- **Disimpan di Model (`TMR` / spesialis / LLM):** pengetahuan umum & komputasi pola; boleh diganti saat model lama *obsolete*.
- **Disimpan di Lapisan Memori (`TAR-0` / `TNR` / `TNM`):** identitas agen, riwayat goal (`TGM`), pengalaman tervalidasi, asosiasi temporal, dan jejak eksperimen lintas generasi model.

## 5. Aturan Verifikasi Memori (Adopsi dari `tar-runtime` M3)

1. Uji **steady-state** (≥ 1.000 turn berulang): `TurnArena::used()` wajib kembali ke `0` setiap selesai turn dan `peak_used` **tidak boleh naik** setelah warm-up.
2. Injeksi kegagalan alokasi: permintaan melebihi kapasitas `TurnArena` wajib mengembalikan `CapacityExceeded` tanpa mengubah posisi arena sebelumnya.
3. Tidak ada `alloc` tersembunyi di `tar-core` (dibuktikan lewat `#![no_std]` tanpa `extern crate alloc`).
4. Untuk flash MCU (Fase 4): uji mati listrik (*power-cut*) sebelum/sesudah `CommitTurn` menggunakan CRC & log sekuensial.
5. **Bukti Fase 2B `SleepUntil`:** `crates/tar-edge-c3` diuji dengan `WalStore` lintas restart (timer dimaterialisasi tepat saat due) dan di ESP-EMU v1.5.0 (`rst:0x5 (DSLEEP)`, `wake_at_utc_ms=1700000002000`, penanda RTC `0x54415245`), dengan bukti mentah di [`crates/tar-edge-c3/evidence/`](https://github.com/mosaic-cognitive-lab/tar-runtime/tree/main/crates/tar-edge-c3/evidence). COM3 membuktikan cold-boot trace dan re-enumerasi USB setelah deep sleep; log UART wake belum tertangkap. Ringkasan lengkap: [STATUS-PHASE-2B.md](STATUS-PHASE-2B.md).
