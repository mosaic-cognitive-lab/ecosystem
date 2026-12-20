# Fase 3A — Kontrol Inti (`TCK` v1, `TGM` v1, `TMR` v1)

Status: **diimplementasi (2026-12-20)** - kontrol inti di crate `tar-control` (repo `tar-runtime`). Review: judge independen `nvidia/qwen/qwen4-35b-a3b` (bukan builder) round 1: **Ready to ship: no** dengan 2 temuan major; setelah perbaikan, round 2: **Ready to ship: yes** (0 blocker/major, 3 minor dokumentasi yang sudah dibereskan).

## Tujuan

Membangun fondasi kontrol deterministik untuk Fase 3 di repo `tar-runtime`: `TCK` (registry modul, lifecycle, routing, policy immutable), `TGM` (goal, sub-goal, prioritas, progres), dan `TMR` (katalog spesialis dan kebutuhan resource). Ketiganya diuji dengan modul kognisi tiruan; belum ada LLM, jaringan, atau implementasi nyata `TRS`/`TWM`/`TRM`.

Selesai bila satu crate baru lulus tes perilaku + properti, lolos cek target `riscv32imc-unknown-none-elf`, dan bukti validasinya tercatat sesuai Evidence-Based Release.

## Konteks & Batasan

- Baseline Fase 2B: `tar-runtime@b54454c`, 34 tes Rust lulus, workspace bersih.
- `tar-core` menyediakan `AgentId`, `ModuleId`, `NodeId`, `CapabilityId`, `TarError`, dan kontrak runtime; `tar-core` tidak diubah pada irisan ini.
- Roadmap Fase 3 menyebut `TCK` v1, `TGM` v1, `TMR` v1, tiga jalur kognisi, dan adapter provider/LLM. Irisan ini mengambil tiga komponen kontrol lebih dulu.
- Batasan proyek: crate baru `#![no_std]`, zero-heap, `#![forbid(unsafe_code)]`; tanpa dependency eksternal baru; kapasitas tetap via const generic; tanpa Wi-Fi/MQTT; tanpa perubahan firmware `tar-edge-c3`.
- Prinsip Evidence-Based Release: klaim hasil harus menunjuk commit, perintah tes, dan bukti yang dapat direproduksi.

## Pendekatan

1. **Satu crate `tar-control` berisi modul `tck`, `tgm`, `tmr` (dipilih).** Batas modul jelas, workspace tidak membengkak, dan `tar-core` tetap inti minimal. Cocok untuk v1 yang belum butuh dependency silang.
2. **Tiga crate terpisah (`tar-tck`, `tar-tgm`, `tar-tmr`).** Paling terisolasi, tetapi menambah boilerplate Cargo dan menjaga tiga versi API kecil sekaligus; tidak perlu sebelum ada konsumen eksternal.
3. **Menaruh di dalam `tar-core`.** Menolak karena `tar-core` sengaja dibekukan sebagai runtime inti zero-dependency; logika kontrol akan menambah beban dan permukaan API MCU.

## Desain

### Umum

- Crate baru `crates/tar-control`, `#![no_std]`, `#![forbid(unsafe_code)]`, dependency hanya `tar-core`.
- Semua koleksi berkapasitas tetap; kelebihan kapasitas mengembalikan `TarError::CapacityExceeded`; input tidak valid mengembalikan `TarError::InvalidInput`.
- Semua urutan/pemilihan deterministik dengan tie-break eksplisit.
- Shared enum `CognitivePath { Fast, Predictive, Deliberative }` mewakili jalur `TRS`/`TWM`/`TRM`.

### `tck` — Tiny Cognitive Kernel

- **Policy immutable:** `Policy<const MAX_RULES>` dibuat dari daftar aturan allowlist `(AgentId, CapabilityId)` sekali saat konstruksi dan tidak punya API mutasi. Default deny; aturan yang tidak ada ditolak `TarError::PermissionDenied`.
- **Registry modul:** `ModuleRegistry<const MAX_MODULES>` menyimpan entri `{ ModuleId, CognitivePath, NodeId, ModuleState }`. `ModuleState` v1: `Enabled`, `Disabled`, `Faulted`. Registrasi duplikat ditolak `InvalidInput`; routing hanya ke modul `Enabled` (bila beberapa modul `Enabled` pada jalur yang sama, dipilih `ModuleId` terkecil sebagai tie-break eksplisit), selain itu `Unavailable`.
- **Routing:** `RouteRequest { agent, capability, hint }`; `RouteHint { Routine, Anticipatable, Complex }` memetakan ke `Fast`, `Predictive`, `Deliberative`. Goal opsional diberikan sebagai parameter `ControlPlane::route(request, budget, goal)`, bukan bagian `RouteRequest`, agar `tck` tidak bergantung pada `tgm`. `RouteDecision { path, model, module, node, goal }`. Pengecekan policy dilakukan sebelum lookup modul/model.
- **Lifecycle:** transisi `Enabled -> Disabled/Faulted`, `Disabled -> Enabled`, `Faulted -> Disabled`; transisi lain ditolak `InvalidInput`.

### `tgm` — Tiny Goal Manager

- `GoalId(u64)` dibuat monotonik mulai 1; `GoalManager<const MAX_GOALS>` zero-heap.
- `GoalRecord { id, parent: Option<GoalId>, priority: u8, progress: u8, state: GoalState }`; `GoalState { Pending, Active, Done, Failed }`.
- Operasi: `create_goal`, `add_subgoal(parent, priority)`, `set_priority`, `start`, `set_progress` (0–100), `complete`, `fail`, `get`, `next_ready`.
- `add_subgoal` mewajibkan parent ada dan belum terminal; ID baru tidak bisa membentuk siklus. `complete` ditolak `InvalidInput` bila masih ada child non-terminal; `Done` selalu `progress = 100`.
- `next_ready` memilih goal non-terminal tanpa child non-terminal, prioritas tertinggi, tie-break `GoalId` terkecil.

### `tmr` — Tiny Model Registry

- `ModelId(u16)`, `Specialist { model, module, path, capability, needs: ResourceRequirement, available: bool }`.
- `ResourceRequirement { memory_bytes: u32, latency_ms: u32 }`; `ResourceBudget { available_memory_bytes: u32, max_latency_ms: u32 }`.
- `ModelCatalog<const MAX_MODELS>`: `register`, `set_available`, `get`, `select(path, capability, budget)`.
- `select` memfilter kandidat yang capability + path cocok, `available`, dan kebutuhannya muat di budget; pemenang: `memory_bytes` terkecil, lalu `latency_ms` terkecil, lalu `ModelId` terkecil. Tidak ada kandidat cocok → `NotFound`; ada tapi semuanya tidak tersedia → `Unavailable`; ada yang tersedia tapi semuanya di atas budget → `BudgetExceeded`.

### Integrasi

- `ControlPlane<MAX_RULES, MAX_MODULES, MAX_GOALS, MAX_MODELS>` menyatukan `Policy`, `ModuleRegistry`, `GoalManager`, dan `ModelCatalog`.
- `ControlPlane::route` menjalankan urutan: validasi goal (bila ada) → cek policy → pilih modul via `TCK` → pilih model via `TMR` untuk modul itu → kembalikan `RouteDecision`.
- Perilaku v1 yang perlu diketahui: routing memilih modul `Enabled` dengan `ModuleId` terkecil pada jalur (tie-break eksplisit) dan tidak fallback ke modul lain bila model tidak tersedia; `TGM::fail` tidak mengkaskade child (child tetap bisa diselesaikan sendiri); `set_progress` memvalidasi rentang 0..=100 sebelum lookup ID.
- Modul kognisi nyata belum diimplementasikan; tes integrasi memakai tiga modul tiruan deterministik (fast/predictive/deliberative) dan contoh goal untuk membuktikan routing, policy, dan lifecycle bekerja bersama.

### Non-goals v1

- Tidak ada implementasi nyata `TRS`, `TWM`, `TRM`, TinyML, atau `TNR`/`TNM` di Rust.
- Tidak ada adapter provider/LLM, outbox `InvocationId`, atau batas untrusted data (M6 menyusul).
- Tidak ada persistensi goal ke WAL/flash, jaringan MQTT/ESP-NOW, dashboard, atau perubahan `tar-core`/`tar-edge-c3`/repo `experiments`.
- Tidak ada perubahan perilaku atau bukti hardware/emulator Fase 2B.

## Verifikasi & Kriteria Selesai

- Unit test dan tes integrasi `tar-control` lulus, mencakup: default-deny policy, semua transisi lifecycle valid/invalid, routing tiga jalur, pengurutan `next_ready`, penolakan goal cycle/capacity/complete dengan child aktif, dan pemilihan model + error resource.
- Properti exhaustive kecil untuk policy, invariant goal tree, dan determinisme seleksi model (pola sama dengan `tar-edge-c3/tests/properties.rs`).
- `cargo test --workspace` lulus dan `cargo check -p tar-control --target riscv32imc-unknown-none-elf` lulus.
- `tar-runtime/README.md`, `ecosystem/docs/ROADMAP.md`, `ecosystem/docs/AGENT.md`, dan catatan status/evidence Fase 3A diperbarui setelah implementasi selesai; status review tetap dicatat jujur `UNREVIEWED` sampai judge kedua ada.
- Setiap perubahan dikomit di repo masing-masing dan divalidasi ulang sesuai Evidence-Based Release sebelum push.

## Evidence Record (Fase 3A)

```text
Commit      : tar-runtime@ba66a0f (working tree: clean; kode+tests di 004c647,
              ledger di-pin ke 004c647 dan di-commit di ba66a0f)
Scope       : crate tar-control - TCK policy/registry/routing, TGM goal manager,
              TMR model catalog, ControlPlane; tar-core dan tar-edge-c3 tidak diubah.
              Pasca-review: tie-break routing eksplisit (ModuleId terkecil),
              clippy tar-control bersih, cargo fmt bersih, BOM/line endings dihapus
Tests       : cargo test --workspace -> 61 lulus, 0 gagal, clean build
              (cargo clean -p tar-control dulu; 34 Fase 2B + 27 tar-control:
              9 TCK, 7 TGM, 3 TMR, 5 plane, 3 properti)
              cargo check -p tar-control --target riscv32imc-unknown-none-elf -> lulus
              cargo fmt -p tar-control -- --check -> bersih
              cargo clippy -p tar-control --all-targets -> tanpa warning tar-control
              (rustc/cargo 1.100.1, Windows, target riscv32imc-unknown-none-elf)
Benchmarks  : tidak ada benchmark baru
Hardware    : none
Emulator    : none
Verify      : 9 aturan holds + 8 file waived, semua baris holds pinned ke 004c647
              (3 properti tar-control, masing-masing membunuh 1/1 cacat tertanam;
              dijalankan dengan `100x verify status --root .` dari tar-runtime);
              2 baris Python Fase 2B retired karena kodenya pindah ke repo experiments
Review      : round 1 oleh judge independen nvidia/qwen/qwen4-35b-a3b (bukan builder):
              Ready to ship: no dengan 2 temuan major (F1 command `100x verify status`
              tertutup marker root, F2 tie-break route tidak eksplisit); keduanya
              diperbaiki. Round 2 (model yang sama, sesi baru): Ready to ship: yes,
              0 blocker, 0 major, 3 minor dokumentasi (jumlah tes README, run note
              `.100x/project.md`, angka ROADMAP) yang sudah dibereskan. Rounds 3-5
              dari konfigurasi 5 round tidak dijalankan karena gate pemilik
              (judge ready + tidak ada temuan penting) sudah terpenuhi.
Limits      : belum ada jalur kognisi nyata (TRS/TWM/TRM), adapter provider/LLM,
              persistensi goal, atau TNR/TNM di Rust; properti goal tree memakai
              urutan 3 operasi (exhaustive kecil); target dir bersama D:\CARGO_BUILD
              berasal dari environment, bukan repo, sehingga provenance clean build
              bergantung pada `cargo clean` sebelum verifikasi.
```

Setiap perubahan setelah commit di atas wajib membuat evidence record baru sesuai [EVIDENCE-BASED-RELEASE.md](EVIDENCE-BASED-RELEASE.md).
