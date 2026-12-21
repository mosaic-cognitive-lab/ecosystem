# Provenance Jumlah Tes: 61 / 67 / 70

Angka **61**, **67**, dan **70** yang muncul di dokumentasi MOSAIC berasal dari **tiga hasil workspace yang terpisah pada revisi berbeda**. Ketiganya bukan tahap kumulatif dari satu run, tidak boleh dijumlahkan, dan tidak boleh dipakai silang sebagai bukti rilis.

## Ringkasan

| Angka | Revisi | Dari mana | Komposisi | Catatan |
| :--- | :--- | :--- | :--- | :--- |
| **61** | `tar-runtime` `main`, era `4cf227a` / `1617466` | `cargo test --workspace` | 34 Fase 2B + 27 `tar-control` | baseline, sebelum tes konformansi permanen |
| **67** | branch `fase-3b-tgm-design`, tes `9c913a1`, docs `3d374e9` | `cargo test --workspace` | 61 + 6 tes eksperimen TGM Fase 3B | **tidak ada di `main`** |
| **70** | `tar-runtime` `main` `bdc3733` | `cargo test --workspace` | 61 + 9 tes konformansi permanen TGM | angka rilis Phase 3C |

## 61 — baseline workspace

`cargo test --workspace` pada `mosaic-cognitive-lab/tar-runtime` `main` (commit-era `4cf227ace22b63e7e9bacb26aa14f2eda1fe688e` / `161746610c0d098b3f56bc5e5f68e10896af80ff`) menghasilkan **61 tes lulus, 0 gagal**.

| Suite | File sumber | Jumlah |
| :--- | :--- | ---: |
| `tar-core` konformansi | `crates/tar-core/tests/tar0_conformance.rs` | 7 |
| `tar-wire` (TCMP + CRC32, termasuk unit test di `src/`) | `crates/tar-wire/src/{crc,tcmp,wal}.rs` | 4 |
| `tar-store-host` WAL | `crates/tar-store-host/tests/wal_recovery.rs` | 3 |
| `tar-edge-c3` perilaku | `crates/tar-edge-c3/tests/edge_behaviour.rs` | 14 |
| `tar-edge-c3` properti | `crates/tar-edge-c3/tests/properties.rs` | 6 |
| **Subtotal Fase 2B** | | **34** |
| `tar-control` policy/registry | `crates/tar-control/tests/tck.rs` | 9 |
| `tar-control` goal manager | `crates/tar-control/tests/tgm.rs` | 7 |
| `tar-control` model registry | `crates/tar-control/tests/tmr.rs` | 3 |
| `tar-control` control plane | `crates/tar-control/tests/plane.rs` | 5 |
| `tar-control` properti | `crates/tar-control/tests/properties.rs` | 3 |
| **Subtotal `tar-control`** | | **27** |
| **Total baseline** | | **61** |

Audit ADR-023 (revisi yang diaudit: `bdc3733af60eb5e46ff82667a0a750f094b9819e`, working tree bersih) menghitung **70** tes di `main`, lalu mengurangi **9** tes konformansi permanen `tgm_conformance.rs` untuk kembali ke **61** baseline. Rincian baseline ini juga tercatat di [PHASE-3B-SPEC.md](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-control/PHASE-3B-SPEC.md).

## 67 — eksperimen Fase 3B (branch `fase-3b-tgm-design`)

**67 = 61 + 6**, dengan enam tes di `crates/tar-control/tests/tgm_phase3b_experiment.rs`. File ini hanya ada di branch `fase-3b-tgm-design` (commit tes `9c913a1bda68c5543179d6e4f36af63edabb665c`, commit dokumentasi `3d374e9`; `PHASE-3B-SPEC.md` juga merekam commit laporan `1e4ebaa5e98af9eb020efcac122a773580ab7700`) dan **tidak pernah di-merge ke `main`**. Enam tes ini mengunci eksperimen terisolasi A2+B1+C1+D1+E1, bukan kontrak produksi permanen.

Angka **70** yang pernah muncul di laporan eksperimen awal adalah kekeliruan hitung dan sudah dikoreksi menjadi **67** di `PHASE-3B-EXPERIMENT-REPORT.md` (branch `fase-3b-tgm-design`), seperti yang dicatat di `PHASE-3B-SPEC.md`. Karena itu **67 bukan angka `main`** dan tidak boleh dipakai sebagai bukti rilis.

## 70 — konformansi permanen Phase 3C (`main` `bdc3733`)

**70 = 61 + 9**, dengan sembilan tes permanen di `crates/tar-control/tests/tgm_conformance.rs` yang memanggil API produksi `GoalManager` / `GoalState` / `TarError` (tanpa model tiruan). Tidak ada diff produksi: `tgm.rs` sudah conform ADR-021 sejak baseline, sehingga Stage 1 dilewati.

| Item | Nilai |
| :--- | :--- |
| Induk sebelum PR #1 | `161746610c0d098b3f56bc5e5f68e10896af80ff` (baseline 61) |
| PR #1 | squash-merge `8887661` — "Phase 3C: permanent TGM conformance tests (ADR-021) (#1)"; commit tes `a377b4e`; menambah 9 tes konformansi |
| PR #2 | squash-merge `bdc3733` — "docs: sync host test count to 70 after Phase 3C conformance tests (#2)"; menyelaraskan angka workspace menjadi 70 |
| Hasil | `cargo test --workspace`: 70 lulus, 0 gagal; `cargo check --workspace` dan `cargo check -p tar-control --target riscv32imc-unknown-none-elf`: exit 0 |

Catatan provenance: riwayat `main` menunjukkan `1617466` adalah **induk baseline** sebelum PR #1, sedangkan squash-merge PR #2 adalah `bdc3733`. Rujukan lama yang menyebut "PR #2 `1617466`" mencampurkan kedua peran; tabel di atas yang berlaku untuk audit. Detail: [PHASE-3C-CONFORMANCE-EVIDENCE.md](https://github.com/mosaic-cognitive-lab/tar-runtime/blob/main/crates/tar-control/PHASE-3C-CONFORMANCE-EVIDENCE.md).

## Batas bukti: tes host/unit vs firmware produksi

- `crates/tar-control/tests/plane.rs`, `tck.rs`, `tmr.rs` (bersama `tgm.rs`, `properties.rs`, dan `tgm_conformance.rs`) adalah **unit/integration test host** untuk `tar-control`, dijalankan oleh `cargo test --workspace` di host. Pemanggil `ControlPlane::route()` hanya ada di test suite tersebut; **tidak ada pemanggil produksi**.
- Firmware `tar-edge-c3` (`crates/tar-edge-c3/src/bin/firmware.rs`, binary di balik feature `firmware`) bergantung hanya pada `tar-core` dan `tar-wire` — **tidak menautkan `tar-control`** — dan memakai feed sintetis `SAMPLE_TRACE_CD` dari `crates/tar-edge-c3/src/trace.rs`. Dengan demikian 61 / 67 / 70 **bukan** bukti bahwa kontrol kognitif berjalan di firmware MCU produksi.
- Level bukti: 61/67/70 adalah **host verified**; Phase 3C menambah **target build verified** (`riscv32imc-unknown-none-elf`). Emulator dan hardware fisik **tidak diuji ulang** di Phase 3C; bukti fisik Phase 3B spesifik untuk ESP32-C3 (lihat [PHASE-3C-CLOSURE.md](PHASE-3C-CLOSURE.md)).

## TNR/TNM dan TWM/TRM di repo lain

- `experiments/tnr_tnm/` menyimpan **30 tes `unittest`** yang lulus (Python 3.15.2 + numpy 2.5.5), dua model referensi kecil deterministik `TNRMemory` dan `TNMNetwork`, serta `results.json`/`results.md` yang reproduktif untuk seed `0..4`. Sesuai **ADR-017**, keduanya **model referensi, bukan jaringan terlatih maupun TinyML**; tidak ada training gradien, dataset eksternal, atau klaim *state-of-the-art*. Angka ini berada di repo terpisah dan **tidak termasuk** 61 / 67 / 70.
- `TWM` dan `TRM` tetap berupa kapabilitas konseptual (Gate 3, `[FACT-ADR]`) dan **belum memiliki implementasi** di `tar-runtime`. Yang sudah ada hanya `TRS` sebagai refleks lokal di `tar-edge-c3` Profil A, dengan bukti hardware Phase 3B untuk ESP32-C3. `TCK` adalah *control plane* di `tar-control`, bukan kernel kognitif (ADR-022).

## Aturan mengutip

Sertakan repo + commit + perintah + label lingkungan setiap kali mengutip jumlah tes. Jangan menyebut **67** sebagai angka `main`, jangan menyebut **70** untuk branch `fase-3b-tgm-design`, dan jangan menjumlahkan 30 tes Python ke angka workspace Rust. Rincian hubungan antar-angka ini juga tercatat di [ADR-023](ADR-023-coordination-topology.md) §5 baris 10 dan [STATUS-PHASE-2B.md](STATUS-PHASE-2B.md).
