# Evidence-Based Release (EBR)

Prinsip Mosaic Cognitive Lab: setiap klaim bahwa sebuah komponen bekerja harus dapat ditelusuri ke bukti yang dapat diperiksa dan direproduksi. Prinsip ini berlaku untuk ketiga repo (`ecosystem`, `tar-runtime`, `experiments`) dan untuk setiap perubahan setelah rilis.

## Lima Aturan

### 1. Source code punya commit yang jelas
- Setiap catatan rilis, status, atau bukti mencantumkan repo dan commit SHA (minimal 7 karakter, utamakan 40 karakter) beserta status working tree (`clean`).
- Kode yang diuji dan commit yang diklaim harus poin yang sama; jangan melaporkan hasil dari working tree kotor atau commit lain.
- Tag rilis bersifat opsional, tetapi bila ada harus menunjuk commit yang sama dengan bukti.

### 2. Test results terkait dengan commit tersebut
- Catat perintah, versi tool/runtime (mis. `rustc`/`cargo`, Python, numpy), target/OS, hasil lulus/gagal, dan tanggal.
- Perintah minimum:
  - `tar-runtime`: `cargo test --workspace`, `cargo check -p tar-edge-c3 --target riscv32imc-unknown-none-elf`, `python scripts/check_phase2b.py`.
  - `experiments`: `python -m unittest discover -s tnr_tnm/tests`, `python tnr_tnm/run_experiments.py`.
- Hasil tes hanya berlaku untuk commit yang disebut. Setelah commit berubah, aturan 5 berlaku.

### 3. Benchmark memiliki konfigurasi dan hasil tetap
- Seed, ukuran task, parameter, versi dependensi, dan path output harus tetap dan di-commit (contoh Fase 2B: `tnr_tnm/results.json` dan `tnr_tnm/results.md`, seed `0..4`).
- Menjalankan ulang harus menghasilkan output identik; jika ada variasi, catat sumber variasi dan metode pengukurannya.
- Angka tanpa konfigurasi yang dapat direproduksi tidak boleh disebut benchmark.

### 4. Hardware dan emulator dibedakan
- Setiap bukti diberi label `hardware` (board fisik dan port, mis. board ESP32-C3 di COM3) atau `emulator` (nama dan versi, mis. ESP-EMU v1.5.0).
- Jangan memakai hasil emulator untuk mengklaim perilaku hardware, atau sebaliknya.
- Jalur yang belum terbukti di salah satu lingkungan harus dicatat eksplisit (contoh: teks UART wake di COM3 belum tertangkap karena membuka port memicu `USB_UART_CHIP_RESET`).

### 5. Setiap perubahan setelah release memiliki validasi baru
- Perubahan apa pun setelah commit rilis - kode, konfigurasi, maupun dokumen yang mengubah klaim - wajib menjalankan ulang validasi yang relevan dan mencatat hasilnya terhadap commit baru.
- Status "lulus" dari commit sebelumnya tidak boleh diwariskan tanpa verifikasi; bila hanya sebagian yang diuji, tulis cakupan dan risiko yang tersisa.
- Review tetap dicatat jujur: `UNREVIEWED` (hanya self-review) sampai judge/model kedua benar-benar menjalankan review.

## Aturan Provenansi Bukti (tambahan, audit P2)

Aturan ini memperketat lima aturan di atas; tidak menggantinya.

- **Identitas klaim lengkap.** Setiap klaim wajib menyebut repo + commit SHA (utamakan 40 karakter) + status branch/tree (`clean` / nama branch) + toolchain (versi `rustc`/`cargo`, Python, numpy, OS/target) + perintah persis + keluaran aktual. Klaim yang kekurangan salah satu dari ini bukan bukti EBR.
- **Tier bukti tidak boleh dicampur.**
  - `Host Verified` — tes/build pada host OS (mis. `cargo test --workspace`, unittest, `check_phase2b.py`).
  - `Target Build Verified` — kompilasi silang ke target (mis. `cargo check --target riscv32imc-unknown-none-elf`); **bukan** eksekusi di perangkat target.
  - `Emulator Verified` — eksekusi di emulator bernama dan berversi (mis. ESP-EMU v1.5.0); **bukan** hardware.
  - `Physical Hardware Verified` — eksekusi di board/port fisik bernama (mis. ESP32-C3 di COM3).
  Hasil tier bawah tidak boleh dipakai untuk mengklaim tier atas. Jalur yang belum terbukti di suatu tier dinyatakan eksplisit.
- **Bukti yang terdampak perubahan wajib divalidasi ulang.** Setelah commit yang dibuktikan, perubahan pada kode/konfigurasi/komponen yang *berkaitan dengan klaim tersebut* mengharuskan validasi ulang yang relevan dan evidence record baru yang terikat pada commit baru (aturan 5). Perubahan pada komponen yang tidak berkaitan tidak otomatis membatalkan seluruh bukti yang ada — tentukan cakupan dampaknya secara eksplisit, lalu nyatakan bukti mana yang tetap berlaku dan mana yang perlu dijalankan ulang. Hindari dua kesalahan: menganggap semua bukti otomatis hangus, atau diam-diam mewariskan status lulus ke kode yang sudah berubah.
- **PR-head vs ancestor `main`.** SHA yang merupakan head PR atau commit off-main wajib berlabel `PR head` / `off-main`; jangan disajikan sebagai ancestor `main` tanpa verifikasi.
- **Artefak historis/superseded diberi label, bukan dihapus.** Tandai `historical`/`superseded` beserta alasan dan SHA penggantinya; jangan dibuang dari riwayat. Kasus yang sudah diketahui tercatat di [PHASE-3C-CLOSURE.md](PHASE-3C-CLOSURE.md) dan [INDEPENDENT-REVIEW-PLAN-PHASE2B.md](INDEPENDENT-REVIEW-PLAN-PHASE2B.md).

## Template Evidence Record

```text
Commit      : <repo>@<sha> (working tree: clean)
Scope       : <apa yang berubah / diuji>
Tests       : <perintah> -> <jumlah lulus/gagal> (<toolchain/OS>)
Benchmarks  : <konfigurasi/seed> -> <path hasil + hash bila ada>
Hardware    : <board/port atau none>
Emulator    : <nama/versi atau none>
Verify      : <ledger/properti holds atau n/a>
Review      : <reviewed by ... / UNREVIEWED self-review>
Limits      : <batas jujur / hal yang belum terbukti>
```

## Baseline Awal: Fase 2B (2026-12-20)

| Repo | Commit | Bukti | Lingkungan |
| :--- | :--- | :--- | :--- |
| `ecosystem` | `f288150` | README, AGENT, docs status & review | dokumen |
| `tar-runtime` | `b54454c` | 34 tes Rust, 8 properti `holds`, bukti di `crates/tar-edge-c3/evidence/` | host, emulator ESP-EMU v1.5.0, hardware board COM3 |
| `experiments` | `d603528` | 30 tes Python, `tnr_tnm/results.json` & `results.md` deterministik | host (Python 3.15.2, numpy 2.5.5) |

Catatan jujur:
- Fase 2B masih **UNREVIEWED** - review yang ada adalah self-review tertulis di [REVIEW-PHASE-2B.md](REVIEW-PHASE-2B.md), belum ada model/judge kedua.
- Bukti hardware COM3 membuktikan cold boot dan deep-sleep wake lewat re-enumerasi USB; teks UART wake belum tertangkap. Log emulator tidak mewakili hardware.
- Setiap perubahan setelah commit baseline di atas wajib membuat evidence record baru sesuai lima aturan di atas.

## Validasi Perubahan Pasca-Baseline

| Tanggal | Repo | Commit | Perubahan | Validasi |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-20 | `experiments` | `f0018d7` | Koreksi rumus footprint TNR di `tnr_tnm/README.md`: gate float32 4 byte/slot, occupancy bool 1 byte/slot, total 532 byte untuk 4 x 32 | 30/30 `unittest` lulus; `run_experiments.py --quiet` sukses; `results.json`/`results.md` tidak berubah |
| 2026-12-20 | `ecosystem` | `a323a6c` | Indeks ADR-019, Flash Journal berlabel `planned`, rumus footprint TNR di `MEMORY-MODEL.md`, penjelasan workspace integrasi historis vs workspace standar tiga repo, `AGENT.md`/status/review | Link checker 12 file OK; `git diff --check` bersih; tidak ada perubahan kode |
