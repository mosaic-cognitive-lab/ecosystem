# ADR-023: Koordinasi sebagai Sifat Topologi, bukan Modul Kelima

**Status:** **Accepted** — owner memilih Opsi D pada 2026-12-21. PR #9 telah di-merge ke `main` pada commit `2642871f342f6a298c16e0f728ede19ba190355f`. Penerimaan ADR dan merge tidak mengotorisasi implementasi gateway/transport/protokol/API, perubahan roadmap/milestone, atau revisi ADR Accepted lain.
**Candidate:** ADR-C05 dari [discovery D7](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md).
**Brief pemrosesan:** `ecosystem/docs/MOSAIC — ADR-C05 Processing Brief.md` (lokal, dimasukkan ke repo dalam PR ini sebagai [lampiran](./MOSAIC-ADR-C05-PROCESSING-BRIEF.md)).
**Gate 3:** B (TAR-centered) = fondasi; C (hierarchical edge/gateway) = arah; keduanya tidak mengotorisasi modul kelima.
**Tanggal:** 2026-12-21

## 1. Konteks dan masalah

Pertanyaan inti: **di mana wewenang koordinasi berada di MOSAIC?** Dua kesalahan yang harus dihindari secara bersamaan:

1. **Jangan membuat coordinator hanya karena sistem terdistribusi.** Topologi tersebar tidak otomatis menuntut komponen baru; itu dapat menambah SPOF dan duplikasi wewenang (R17/R19 `[RESEARCH]`, R2 `[HYP]`).
2. **Jangan menganggap koordinasi selesai hanya karena `ControlPlane` memiliki `route()`.** Routing cognitive path/module/model adalah keputusan kontrol lokal; itu bukan koordinasi antar-node fisik, bukan transport, dan bukan delegasi lintas perangkat.

ADR ini menentukan **pemilik wewenang koordinasi dan batasnya**, bukan menambah modul. Tidak ada kode/API/protokol yang diotorisasi.

## 2. Audit baseline (source-backed)

Source revision: `mosaic-cognitive-lab/tar-runtime` `main` @ `bdc3733af60eb5e46ff82667a0a750f094b9819e`, working tree bersih saat audit.

| Komponen / simbol | File | Perilaku saat ini | Pemilik state | Input → output | Lokasi | Label |
|---|---|---|---|---|---|---|
| `Policy<N>::is_allowed` | `crates/tar-control/src/tck.rs` | Allowlist statis, default-deny, tanpa mutator | `Policy` (lokal) | `(AgentId, CapabilityId)` → `bool` | lokal, dapat dikompilasi MCU | `[FACT-IMPL]` |
| `ModuleState {Enabled, Disabled, Faulted}` | `tck.rs` | Lifecycle modul dengan transisi eksplisit | `ModuleRegistry` | `set_state` → `Result` | lokal | `[FACT-IMPL]` |
| `ModuleEntry {module, path, node, state}` | `tck.rs` | Satu instance modul pada satu `NodeId` | `ModuleRegistry` | `register` → `Result` | lokal (data statis) | `[FACT-IMPL]` |
| `ModuleRegistry::route(path)` | `tck.rs` | Memilih `ModuleEntry` `Enabled` dengan `ModuleId` terkecil untuk satu `CognitivePath` | `ModuleRegistry` | `CognitivePath` → `ModuleEntry` / `Unavailable` / `NotFound` | lokal | `[FACT-IMPL]` |
| `ControlPlane::route(...)` | `crates/tar-control/src/plane.rs` | Cek goal non-terminal → policy → `modules.route` → `models.select`; mengembalikan `RouteDecision` | `ControlPlane` (pinjaman registry/catalog) | `RouteRequest + ResourceBudget + Option<GoalId>` → `RouteDecision` | lokal | `[FACT-IMPL]` |
| `RouteDecision.node` | `plane.rs:117` | **Diambil dari `ModuleEntry.node` yang didaftarkan secara statis**; bukan hasil negosiasi/penemuan node | `ModuleRegistry` | `NodeId` | lokal (identitas) | `[FACT-IMPL]` |
| `NodeId(pub u16)` | `crates/tar-core/src/types.rs:16` | Identitas numerik saja; **tidak ada tipe `Location`, alamat, atau transport** | tidak ada (tipe nilai) | — | lintas profil sebagai identifier | `[FACT-IMPL]` |
| `GoalManager` / ADR-021 | `tgm.rs` | A2+B1+C1+D1+E1: tanpa cascade, child state tetap, `Failed` terminal | `GoalManager` | `fail/start/complete/next_ready` | lokal | `[FACT-ADR]` + `[FACT-IMPL]` |
| `ModelCatalog::select` | `tmr.rs` | Memilih specialist berdasar path/capability/budget | `ModelCatalog` | → `Specialist` | lokal | `[FACT-IMPL]` |
| TRS ESP32-C3 | `tar-edge-c3` evidence | Refleks lokal terverifikasi di board COM3 tanpa gateway | `ReflexEngine` | sampel → alert TCMP | Profil A | `[FACT-IMPL]` + physical hardware verified (Phase 3B) |

**Temuan audit penting:** tidak ada kode yang mengirim pesan ke `NodeId`, tidak ada transport, tidak ada `Location`, dan tidak ada pemanggil `ControlPlane::route()` di luar tes. `RouteDecision.node` adalah **label identitas statis**, bukan bukti koordinasi node fisik. Dengan demikian, klaim "koordinasi sudah selesai karena `ControlPlane` punya routing" **tidak dapat diterima**; klaim "perlu coordinator baru karena sistem terdistribusi" juga **tidak dapat diterima** tanpa analisis di bawah.

## 3. Pemisahan tanggung jawab (jangan digabung)

| Tanggung jawab | Definisi | Status di MOSAIC |
|---|---|---|
| Keputusan koordinasi | Siapa yang menentukan node/service mana yang bertugas untuk suatu pekerjaan lintas-node | **Tidak ada implementasi** `[FACT-IMPL]` (audit absence); bagaimana mekanismenya kelak = `[HYP]`. `RouteDecision.node` bukan ini |
| Keputusan routing | Memilih path/modul/model dalam satu proses kontrol | **Ada** `[FACT-IMPL]` — `ControlPlane::route()` |
| Eksekusi kognisi | Menjalankan TRS/TWM/TRM | Sebagian ada (TRS) `[FACT-IMPL]`; TWM/TRM = capability/service `[FACT-ADR]` Gate 3 |
| Lifecycle goal | Status dan transisi goal | **Ada** `[FACT-ADR]` ADR-021 |
| Mutasi state | Perubahan eksplisit pada goal/modul | **Ada** `[FACT-IMPL]`; wajib eksplisit `[FACT-ADR]` ADR-021 |
| Pengiriman transport | Mengirim/menerima pesan antar-node | **Tidak ada implementasi** `[FACT-IMPL]` (audit absence); desain/mekanisme masa depan = `[HYP]` |

Enam tanggung jawab ini tidak boleh digabung hanya karena suatu hari diimplementasikan dalam satu proses.

## 4. Opsi yang Dipertimbangkan

- **A — Koordinasi sebagai sifat topologi, bukan hasil routing.** Tidak ada komponen koordinator baru. Wewenang koordinasi lintas-node **tidak** berasal dari `ControlPlane::route()` — `route()` hanya routing internal (path/modul/model + `NodeId` statis). Opsi A menyatakan koordinasi lintas-node tetap **belum diimplementasikan** `[FACT-IMPL]` dan, bila diperlukan, menjadi sifat topologi/deployment (siapa berbicara dengan siapa) yang harus dirancang terpisah `[HYP]`. Opsi A tidak mengklaim koordinasi selesai hanya karena ada routing.
- **B — Dedicated coordinator service.** Service/agent baru dengan wewenang eksplisit atas koordinasi lintas-modul/lintas-node; perlu didefinisikan state ownership, lifecycle, failure behavior, dan hubungannya dengan `ControlPlane`.
- **C — Hierarchical gateway controller.** Gateway Profil C menjadi controller untuk node A/B dan layanan upstream; bukan service lepas, melainkan peran profil. Perlu didefinisikan apa yang tetap lokal dan apa yang terjadi saat gateway unavailable.
- **D — Routing internal + peran koordinator gateway (kombinasi terikat, opsional).** Ini **bukan** "A+C" dari ADR-022. ADR-022 A+C = TCK tetap control plane + klarifikasi terminologi (TCK = control plane, kernel = `tar-core`); tidak ada kaitan dengan koordinasi lintas-node. Opsi D di ADR ini = A (routing internal, koordinasi lintas-node belum ada) + C (gateway sebagai koordinator hierarkis), dengan batas wewenang eksplisit. Dinamai **D** sengaja agar tidak tertukar dengan A+C ADR-022. Hanya dipertimbangkan bila A/C sendiri tidak cukup; bukan default.

## 5. Kriteria keputusan (12 poin brief)

| # | Kriteria | A | B | C | D (routing internal + peran koordinator gateway; bukan A+C ADR-022) |
|---|---|---|---|---|---|
| 1 | Authority & responsibility boundaries | Tidak ada wewenang baru; batas `ControlPlane` tetap | Perlu wewenang baru; berisiko duplikat | Wewenang melekat pada peran gateway, bukan modul baru | Routing internal tetap di `ControlPlane`; koordinasi lintas-node = peran gateway konseptual; tidak ada modul kelima |
| 2 | Goal ownership & state mutation | `GoalManager` tetap pemilik; ADR-021 utuh | Perlu aturan agar coordinator tidak memutasi goal diam-diam | Sama seperti A, selama gateway bukan pemilik goal | `GoalManager` tetap pemilik; gateway tidak memutasi goal (ADR-021 utuh) |
| 3 | Node identity & location | `NodeId` statis cukup sebagai label | Perlu definisi `Location`/alamat `[HYP]` | `NodeId` + profil C sebagai pengelompokan `[HYP]` | `NodeId` statis untuk routing; peran gateway sebagai koordinator `[HYP]`, bukan implementasi |
| 4 | Internal vs external routing | Internal saja; eksternal belum ada | Harus memisahkan keduanya secara eksplisit | Eksternal menjadi tanggung jawab gateway `[HYP]` | Internal di `ControlPlane`; eksternal menjadi peran gateway `[HYP]`; implementasi belum ada |
| 5 | Event/message flow & transport | Belum ada transport `[HYP]` | Perlu desain transport + idempotency | Perlu desain transport; offline behavior `[HYP]` | Transport belum ada `[FACT-IMPL]` (absensi); desain masa depan `[HYP]` |
| 6 | Gateway availability / SPOF | Tidak bergantung gateway untuk refleks lokal | Berisiko SPOF bila semua lewat coordinator | Gateway bisa SPOF; ADR-012 mensyaratkan A/B aman offline | Gateway berperan koordinator, tetapi ketersediaannya bukan syarat refleks lokal (ADR-012 `[FACT-ADR]`); degradasi `[HYP]` |
| 7 | Offline & degraded | Hanya TRS lokal terverifikasi (D5a); sisanya `[HYP]` | `[HYP]` tanpa bukti | `[HYP]` tanpa bukti | TRS lokal terverifikasi; koordinasi saat gateway offline `[HYP]` |
| 8 | Timeout/retry/duplicate/stale/idempotency | Belum didefinisikan `[HYP]` | Wajib didefinisikan sebelum layak | Wajib didefinisikan sebelum layak | Belum didefinisikan `[HYP]`; perlu otorisasi terpisah |
| 9 | Resource cost C3/S3/gateway/server | Nol tambahan | Tambahan resource tidak terukur `[HYP]` | Tambahan di gateway; D6 memberi batas vendor, bukan ukuran MOSAIC | Nol tambahan untuk ADR ini; biaya implementasi gateway `[HYP]` |
| 10 | Testability & EBR | Hasil **workspace** terpisah: Phase 3B 67 tes lulus; Phase 3C 70 tes lulus. Keduanya bukan pengujian multi-node | Butuh test suite baru; belum ada | Butuh multi-node E2E; belum ada | Hasil **workspace** terpisah: Phase 3B 67 tes lulus; Phase 3C 70 tes lulus. **Tidak ada** pengujian koordinasi lintas-node |
| 11 | Kesesuaian ADR Accepted | Sesuai semua | Perlu rekonsiliasi ADR-001/003/020/022 | Sesuai ADR-003/012/022 dengan batas tegas | Sesuai ADR-001/002/003/012/020/021/022; ADR-022 A+C tidak berubah |
| 12 | Kompleksitas & extensibility | Paling rendah | Paling tinggi | Menengah; tumbuh bila delegasi ditambah | Menengah; menambah peran gateway tanpa modul baru |

Baris 10 menyebut dua hasil **workspace** yang terpisah dan tidak dijumlahkan sebagai satu run: **Phase 3B = 67 tes lulus** (61 baseline + 6 tes eksperimen) dan **Phase 3C = 70 tes lulus** (61 baseline + 9 tes konformasi permanen). Keduanya adalah pengujian workspace, **bukan** pengujian koordinasi multi-node. Tidak ada opsi yang terbukti secara eksperimen untuk koordinasi lintas-node; semua baris No. 3–8 untuk opsi B/C/D adalah `[HYP]` atau `[INF]` kecuali absensi implementasi yang berlabel `[FACT-IMPL]` (scoped).

## 6. Konsekuensi per Opsi

### Opsi A — sifat topologi + routing

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab | Tidak ada pemilik baru; `tck`/`plane` tetap router/policy internal. Koordinasi lintas-node **tidak dihasilkan oleh `route()`** dan `route()` tidak mengklaimnya selesai. ADR-012 **mensyaratkan** node A/B aman saat gateway offline (`[FACT-ADR]`). Bukti D5a terdiri dari dua level yang berbeda dan tidak boleh digabung: (1) **physical hardware verified** — jalur TRS pada board ESP32-C3 COM3; (2) **host verified** — `ControlPlane::route()` lokal (bukan hardware). Otonomi topologi penuh tetap `[HYP]`. |
| ADR Accepted | ADR-001/002/003/012/020/021/022 tetap konsisten; tidak ada revisi. ADR-012 = persyaratan normatif, bukan bukti implementasi. |
| Deployment profile | TCK di Profil C (**persyaratan ADR-012**, `[FACT-ADR]`); kompilasi MCU bukan bukti pemakaian A/B. Bukti implementasi A hanya TRS C3 (`[FACT-IMPL]`/hardware), bukan seluruh profil A/B. |
| Dokumentasi & terminologi | "Koordinasi" = sifat topologi, bukan modul; TCK = control plane (ADR-022). |
| Kode/API/dependency | **Nol perubahan.** |
| Masih tidak diputuskan | Q7 (shared context), Q5 (safe-bounded set), H1–H5; ADR ini tidak menjawabnya. |

### Opsi B — dedicated coordinator service

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab | Wewenang baru berisiko duplikasi `ControlPlane::route()`; SPOF (R2 `[HYP]`); harus memisahkan 6 tanggung jawab di §3. |
| ADR Accepted | ADR-001 (orkestrasi di `TCK`/`TGM`) perlu rekonsiliasi; ADR-003 (routing internal/eksternal) perlu batas; ADR-022 berisiko dilanggar; ADR-021 tidak boleh dinegosiasi. |
| Deployment profile | Penempatan baru; gateway dapat menjadi required path → bertentangan dengan ADR-012 tanpa bukti. |
| Dokumentasi & terminologi | Perlu definisi "coordinator", batas TCK vs coordinator, glosarium, indeks modul. |
| Kode/API/dependency | Modul/service baru, API, state ownership, transport, test suite — **tidak diotorisasi**. |
| Masih tidak diputuskan | Wewenang lifecycle/state, SPOF, API, dependency, resource, semua `[HYP]`. |

### Opsi C — hierarchical gateway controller

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab | Gateway Profil C diusulkan sebagai koordinator A/B; node tetap otonom **untuk refleks yang sudah dibuktikan** (`[FACT-IMPL]` D5a), bukan otonomi penuh. Bukan service lepas. |
| ADR Accepted | ADR-003/012/022 didukung bila wewenang dibatasi pada koordinasi; ADR-001/002/020/021 tidak berubah. ADR-012 menetapkan persyaratan offline; D5a belum membuktikannya lintas topologi. |
| Deployment profile | Selaras dengan **persyaratan** ADR-012 (`[FACT-ADR]`); bukti D5a hanya TRS C3. Offline behavior untuk koordinasi gateway masih `[HYP]` (H1–H5). |
| Dokumentasi & terminologi | "Gateway controller" dibedakan dari "TCK control plane"; tidak disebut kernel (ADR-022). |
| Kode/API/dependency | **Nol perubahan untuk ADR ini**; implementasi masa depan tetap butuh otorisasi terpisah. |
| Masih tidak diputuskan | Q7, timeout/stale result, dan validasi H1–H5. |

### Opsi D — routing internal + peran koordinator gateway (bukan A+C ADR-022)

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab | Routing internal tetap seperti A; koordinasi lintas-node mengikuti C dengan batas eksplisit. Tidak menambah modul kelima. Berbeda dengan A+C ADR-022 yang hanya mengatur TCK/terminologi. |
| ADR Accepted | Tidak ada revisi ADR Accepted. ADR-022 A+C tetap berlaku apa pun keputusan ADR-023; jangan disamakan. |
| Deployment profile | A/B lokal (bukti D5a hanya TRS C3) + C koordinator (**persyaratan** ADR-012, bukan bukti); kompilasi MCU bukan bukti pemakaian A/B. |
| Dokumentasi & terminologi | Perlu narasi "routing lokal vs koordinasi gateway" di `ARCHITECTURE.md`. |
| Kode/API/dependency | **Nol perubahan untuk ADR ini.** |
| Masih tidak diputuskan | Q7, H1–H5, dan mekanisme delegasi utilities tidak dibahas di sini. |

## 7. Topology comparison (textual flow)

```
A (topology property):
  node A/B: sensor -> TRS -> alert lokal        [FACT-IMPL]
  ControlPlane::route() -> path/module/model/node(label statis) [FACT-IMPL]
  koordinasi lintas-node: TIDAK ADA KODE       [FACT-IMPL] (audit absence)
  mekanisme koordinasi lintas-node kelak:      [HYP] (belum dirancang)

B (dedicated coordinator):
  node A/B -> coordinator -> node/target       [HYP, menderita SPOF R2]

C (hierarchical gateway):
  node A/B -> gateway(C) -> optional server(D) [HYP untuk transport & offline]
  node A/B tetap refleks lokal saat gateway down [FACT-IMPL hanya untuk TRS]

D (routing internal + peran koordinator gateway; bukan A+C ADR-022):
  node A/B: ControlPlane::route() -> path/module/model/NodeId(statik) [FACT-IMPL, host]
  koordinasi lintas-node: peran gateway(C) [HYP - konseptual, belum ada implementasi]
  transport/identitas/localisasi: belum ada [FACT-IMPL absensi pada revisi bdc3733]
 node A/B refleks lokal saat gateway down [FACT-IMPL hanya TRS C3; sisanya HYP]
```

Diagram ini konseptual; bukan desain protokol atau API.

## 8. Responsibility / authority matrix

| Responsibility | Pemilik saat ini | Pemilik usulan A | Pemilik usulan B | Pemilik usulan C | Pemilik usulan D (bukan A+C ADR-022) |
|---|---|---|---|---|---|
| Policy allowlist | `Policy` `[FACT-IMPL]` | `Policy` | `Policy` | `Policy` | `Policy` |
| Module lifecycle | `ModuleRegistry` `[FACT-IMPL]` | `ModuleRegistry` | coordinator (baru) `[HYP]` | `ModuleRegistry` + gateway role `[HYP]` | `ModuleRegistry`; gateway tidak mengambil alih |
| Goal lifecycle | `GoalManager` `[FACT-ADR]` | `GoalManager` | harus tetap `GoalManager` | `GoalManager` | `GoalManager` (ADR-021 utuh) |
| Path/module/model routing | `ControlPlane` `[FACT-IMPL]` | `ControlPlane` | coordinator + `ControlPlane` | `ControlPlane` + gateway `[HYP]` | `ControlPlane` tetap pemilik routing internal |
| Node selection (label) | `ModuleEntry.node` `[FACT-IMPL]` | statis | dinamis `[HYP]` | profil C `[HYP]` | statis untuk routing; koordinasi gateway `[HYP]` |
| Cross-node coordination | **tidak ada implementasi** `[FACT-IMPL]` (audit absence); mekanisme masa depan `[HYP]` | sifat topologi (mekanisme tetap `[HYP]`) | coordinator service `[HYP]` | gateway controller `[HYP]` | peran gateway secara konseptual `[HYP]`; implementasi belum ada |
| Transport delivery | **tidak ada implementasi** `[FACT-IMPL]` (audit absence); desain masa depan `[HYP]` | tidak ditambah | perlu desain `[HYP]` | perlu desain `[HYP]` | belum ada; desain butuh otorisasi terpisah `[HYP]` |

## 9. Accepted ADR compatibility matrix

| ADR | A | B | C | D (routing internal + koordinator gateway; **bukan** A+C ADR-022) |
|---|---|---|---|---|
| ADR-001 (TCS/DCS/TAR) | konsisten | rekonsiliasi | konsisten | konsisten |
| ADR-002 (3 jalur) | konsisten | rekonsiliasi | konsisten | konsisten |
| ADR-003 (topologi hibrida) | konsisten | perlu batas routing | konsisten, sesuai delegasi hierarkis | konsisten |
| ADR-012 (profil A/B/C/D) | konsisten | berisiko melanggar otonomi offline | konsisten | konsisten |
| ADR-016 (`tar-edge-c3`) | tidak berubah | tidak berubah | tidak berubah | tidak berubah |
| ADR-019 (EBR) | label jelas | klaim `[HYP]` | klaim `[HYP]` | label jelas |
| ADR-020 (`tar-control`) | konsisten | duplikasi risiko | konsisten | konsisten |
| ADR-021 (TGM A2+B1+C1+D1+E1) | konsisten | wajib dipertahankan | konsisten | konsisten |
| ADR-022 (TCK = control plane) | konsisten | berisiko | konsisten bukan kernel | konsisten |

## 10. Evidence & assumption register

| ID | Pernyataan | Label | Sumber / batas |
|---|---|---|---|
| E1 | `ControlPlane::route()` memilih path/module/model dan mengembalikan `NodeId` statis | `[FACT-IMPL]` | `tar-runtime` `main` `bdc3733`, `plane.rs`, `tck.rs` |
| E2 | Tidak ada transport/koordinasi node di `tar-control` | `[FACT-IMPL]` (absensi scoped pada revisi yang diaudit, bukan klaim sepanjang riwayat proyek) | Repo `mosaic-cognitive-lab/tar-runtime`, branch `main`, commit `bdc3733af60eb5e46ff82667a0a750f094b9819e`, working tree bersih. Ruang lingkup: seluruh file `crates/**/*.rs` di workspace (pencarian `.route(` dan simbol `NodeId`/`Location`), dengan fokus `crates/tar-control/src/{tck,plane,tgm,tmr}.rs` dan `crates/tar-core/src/types.rs`. Simbol yang diperiksa: `ModuleRegistry::route`, `ControlPlane::route`, `RouteDecision.node`, `ModuleEntry.node`, `NodeId(pub u16)`. Hasil: tidak ada transport, alamat/`Location`, koordinator, atau pemanggil `route()` di luar tes. Kesimpulan ini berlaku **hanya** untuk revisi tersebut; tidak menyatakan fitur tidak pernah ada di seluruh riwayat proyek. Mekanisme koordinasi masa depan tetap `[HYP]`. |
| E3 | TRS lokal berjalan tanpa gateway pada ESP32-C3 | `[FACT-IMPL]` + physical hardware verified | Phase 3B `edge-phase3b-hw-c3-com3.txt` |
| E4 | Gateway SPOF, broker buffering, degradasi anggun | `[RESEARCH]` | R17/R18/R19; bukan bukti MOSAIC |
| E5 | Koordinasi lintas-node, timeout/stale/idempotency | `[HYP]` | tidak ada implementasi/test MOSAIC |
| E6 | Resource cost opsi B/C | `[HYP]` | D6 memberi spesifikasi vendor, bukan pengukuran MOSAIC |
| E7 | TCK di Profil C, bukan A/B | `[FACT-ADR]` | ADR-012 + `ARCHITECTURE.md` |
| E8 | Gate 3 B+C bukan otorisasi modul baru | `[FACT-ADR]` | `GATE-3-DECISION.md` di branch discovery |

## 11. Rekomendasi awal dan keputusan owner

**Catatan historis — rekomendasi awal perancang:** saya mengusulkan **Opsi A** — koordinasi bukan modul baru, dan `route()` tidak dianggap sebagai koordinasi lintas-node. **Opsi D** (routing internal + peran koordinator gateway) kala itu disebut sebagai alternatif bila owner ingin menyatakan peran gateway secara eksplisit; ini **bukan** A+C ADR-022. **Opsi B tidak disarankan** sampai ada bukti SPOF dan desain wewenang. Catatan ini dipertahankan sebagai jejak evaluasi awal dan bukan rekomendasi akhir.

**Keputusan arsitektur owner (2026-12-21):** owner memilih dan menerima **Opsi D** — routing internal tetap di `ControlPlane`, sedangkan koordinasi lintas-node menjadi **peran konseptual gateway**. `route()` tetap bukan koordinasi lintas-node; keputusan ini menyatakan peran koordinasi pada level arsitektur tanpa menambah modul kelima atau menduplikasi wewenang TCK. Alasan dan batas otorisasi ada di §15.

Rekomendasi awal perancang di atas adalah catatan historis. Owner kemudian secara formal memilih Opsi D; keputusan itu menerima ADR-023 tanpa mengotorisasi merge PR #9, implementasi, atau perubahan roadmap/milestone. Review independen dan keputusan owner tetap merupakan gate yang terpisah.

## 12. Non-goals & batas implementasi

- Tidak menambah modul kelima, coordinator, service, atau agent baru.
- Tidak mengubah `ControlPlane`, `TCK`, `TGM`, `TMR`, `tar-core`, `tar-edge-c3`.
- Tidak menambah transport, protokol, wire format, `Location`, atau API.
- Tidak mengubah roadmap, milestone, atau ADR Accepted lain.
- Tidak mengklaim koordinasi lintas-node terverifikasi; tidak menaikkan `[HYP]` menjadi fakta.

## 13. Referensi ADR-021 (permanen, dapat diaudit)

- **Teks Accepted di `main` (provenance aktif):** blob [`beb4e7f8df8119203fb7a7d41279bd4284f3ba64`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/12957039bedae46ead9705c2bf60fee771476451/docs/ADR-021-goal-failure-and-recovery.md), dipublikasikan oleh PR #10 / commit `12957039bedae46ead9705c2bf60fee771476451`. **Accepted**, semantik **A2+B1+C1+D1+E1**. `DESIGN-DECISIONS.md` di `main` kini mengindeks ADR-021 (dan ADR-023), sehingga ADR-021 dapat diaudit langsung di `main`.
- **Provenance historis:** [ADR-021 @ commit `a18ba49d369d151365a7a55f9173f8d0304db1f1`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/a18ba49d369d151365a7a55f9173f8d0304db1f1/docs/ADR-021-goal-failure-and-recovery.md), blob `957a83d2ce0a2ad5ec81f761da55d70add20c41f` (branch `fase-3b-tgm-design`) — jejak awal penetapan Accepted; teks sama secara substansi (selisih BOM menurut audit 2026-12-22). Tetap dicatat sebagai rujukan historis.
- Koreksi 2026-12-22: pernyataan lama "`DESIGN-DECISIONS.md` di `main` tidak memuat ADR-021" tidak lagi benar setelah PR #10.

## 14. Governance & review

- Status **Accepted** setelah keputusan formal owner memilih Opsi D pada 2026-12-21.
- Review independen diminta **sebelum** keputusan owner; review bukan penerimaan.
- PR #9 telah **MERGED** ke `main` pada commit `2642871f342f6a298c16e0f728ede19ba190355f` (dikonfirmasi 2026-12-21). Merge tidak mengotorisasi implementasi atau perubahan milestone.
- PR #5 dan Gate 3 historis tidak diubah.

## 15. Status review dan keputusan owner (2026-12-21)

**Keputusan owner: Opsi D — routing internal + peran koordinator gateway.** Owner menyetujui Opsi D dan menerima ADR-023 pada 2026-12-21. Ini menjadi keputusan arsitektur resmi MOSAIC berikutnya setelah ADR-022. Internal routing tetap berada di `ControlPlane`; gateway mendapat peran konseptual untuk koordinasi lintas-node; modul kelima tidak ditambahkan; TCK tetap menjadi kapabilitas Control Plane.

Alasan keputusan:
1. Mempertahankan TCK sebagai control-plane capability sesuai ADR-022.
2. Tidak membuat modul kelima atau menduplikasi wewenang TCK.
3. Mempertahankan TAR sebagai fondasi modular.
4. Mengakomodasi arah hierarchical edge/gateway yang sudah dipilih pada Gate 3.
5. Memisahkan routing lokal dari koordinasi lintas-node.

Batas yang menyertai keputusan:
- Peran gateway adalah **keputusan arsitektural konseptual**, bukan implementasi yang sudah tersedia (`[HYP]`).
- Offline autonomy secara menyeluruh **belum terbukti**; D5a hanya membuktikan TRS ESP32-C3 (hardware) dan `ControlPlane::route()` (host).
- ADR-021 tetap berlaku tanpa perubahan (A2+B1+C1+D1+E1).
- Implementasi kode, gateway, transport, protokol, API, dan firmware memerlukan **otorisasi tersendiri**.

| Item | Status |
|---|---|
| Head review final | `6736c2c06152286b7625638e10d243900af85610` |
| Substansi review | **PASS** (verifikasi ulang temuan P2 pada head tersebut; review record 2026-12-21T14:35:03Z di PR #9) |
| Head review sebelumnya | `94967762e3402f53e93fd08ed4d85dc0710a30be` (minor E2 telah ditangani), `4f69847…`, `e5ca12b…` |
| Keputusan arsitektur | Opsi D — routing internal di `ControlPlane`, koordinasi lintas-node sebagai peran gateway konseptual |
| ADR-023 | **Accepted** — Opsi D dipilih secara formal oleh owner pada 2026-12-21 |
| Catatan review Copilot | `caaf1fe` — **PASS** |
| Merge PR #9 | **MERGED** — `2642871f342f6a298c16e0f728ede19ba190355f` (dikonfirmasi 2026-12-21) |
| Implementasi | **Belum diotorisasi** — kode, gateway, transport, protokol, API, dan firmware butuh otorisasi terpisah |

**Pembedaan yang mengikat:** review PASS ≠ ADR Accepted ≠ otorisasi implementasi. ADR-023 diterima oleh owner dan PR #9 telah di-merge; keduanya tidak mengotorisasi implementasi gateway/transport/protokol/API maupun perubahan roadmap/milestone.

Catatan E2: absensi koordinasi/transport di source yang diaudit tetap `[FACT-IMPL]` (scoped), sedangkan mekanisme topologi masa depan tetap `[HYP]`; perbaikan level bukti TRS-hardware vs `ControlPlane::route()`-host sudah diterapkan di head review di atas.

## Keputusan Owner (dicatat 2026-12-21)

- [ ] A — koordinasi sebagai sifat topologi; `route()` bukan koordinasi lintas-node (koordinasi belum ada `[FACT-IMPL]`, mekanisme `[HYP]`)
- [x] D — routing internal di `ControlPlane` + peran konseptual gateway untuk koordinasi lintas-node; tidak menambah modul kelima dan TCK tetap kapabilitas Control Plane (**bukan** A+C ADR-022)
- [ ] B — dedicated coordinator service (perlu desain lanjutan)
- [ ] C — hierarchical gateway controller
- [ ] Tunda / minta iterasi discovery

## Referensi lain

- [Discovery D2](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D2-responsibility-matrix.md)
- [Discovery D3](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D3-topology-alternatives.md)
- [Discovery D5a](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D5a-offline-autonomy-evidence.md)
- [Discovery D7](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md)
- [Gate 3 Decision](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/GATE-3-DECISION.md)
- [ADR-022 (Accepted)](ADR-022-tck-control-plane.md)
