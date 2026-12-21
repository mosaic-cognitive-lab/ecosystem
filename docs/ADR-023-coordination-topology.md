# ADR-023: Koordinasi sebagai Sifat Topologi, bukan Modul Kelima

**Status:** **Proposed** — untuk diputuskan owner. Belum Accepted. Memproses ADR ini tidak mengotorisasi implementasi, perubahan milestone, atau perubahan ADR lain.
**Candidate:** ADR-C05 dari [discovery D7](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md).
**Gate 3:** B (TAR-centered) diterima sebagai fondasi; C (hierarchical edge/gateway) diterima sebagai arah. Keduanya tidak mengotorisasi modul baru.
**Tanggal:** 2026-12-21

## Konteks

1. **Implementasi aktual (`[FACT-IMPL]`):** `ControlPlane::route()` sudah memilih jalur, modul, model, dan node berdasarkan policy + budget, serta mengembalikan `RouteDecision`. Koordinasi dasar sudah ada sebagai perilaku kontrol lokal — bukan sebagai modul/agent tersendiri.
2. **ADR-022 (Accepted):** TCK tetap kapabilitas control plane di `tar-control`; "kernel" = `tar-core`. Menambah coordinator baru berisiko menggandakan wewenang `ControlPlane::route()` dan mengaburkan batas TCK.
3. **ADR-001/002/003 (Accepted):** orkestrasi berada di `TCK`/`TGM` (ADR-001); jalur kognisi adalah kapabilitas (ADR-002); routing internal dan eksternal dibedakan, topologi hibrida dengan delegasi hierarkis (ADR-003).
4. **Riset eksternal (`[RESEARCH]`):** R17 (gateway routing) memperingatkan SPOF/bottleneck; R18 (pub/sub) memberi buffering offline tetapi dengan caveat konsistensi; R19 (reliability) menekankan degradasi anggun dan critical path ramping. Ini **bukan** bukti MOSAIC dan bukan aturan Accepted.
5. **Batas bukti (`[HYP]`):** D5a membuktikan hanya jalur TRS ESP32-C3 dan `ControlPlane::route()` lokal berjalan tanpa gateway. Degradasi topologi umum, broker offline, dan kepemilikan shared context (Q7) tetap hipotesis H1–H5.
6. **Masalah:** apakah koordinasi antar-node perlu komponen kelima, atau cukup merupakan sifat topologi + routing yang sudah ada? ADR ini hanya menentukan arsitektur konseptual; tidak menambah kode.

## Opsi yang Dipertimbangkan

### Opsi A — Koordinasi sebagai sifat topologi + routing yang ada
Koordinasi muncul dari `ControlPlane::route()` dan penempatan modul per profil (ADR-012). Tidak ada komponen baru; gateway tetap berperan lewat profil C/D, bukan "koordinator" tersendiri.

### Opsi B — Dedicated coordinator service
Sebuah service/agent baru yang secara eksplisit bertugas mengoordinasi node. Perlu didefinisikan wewenang atas lifecycle, state, dan delegasi.

### Opsi C — Hierarchical gateway controller
Gateway (Profil C) menjadi controller hierarkis untuk node A/B, dengan kewenangan koordinasi dan state bersama. Ini bukan service lepas, tetapi peran yang melekat pada profil C.

## Konsekuensi per Opsi

### Opsi A — sifat topologi + routing

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab komponen | Tidak ada pemilik baru; `tck`/`plane` tetap router/policy; node A/B mempertahankan otonomi lokal; gateway C/D tetap host kapabilitas. |
| ADR Accepted | ADR-001/002/003/012/020/021/022 tetap konsisten; tidak ada ADR yang perlu direvisi. |
| Deployment profile | TCK di Profil C sesuai ADR-012; kompilasi MCU bukan bukti pemakaian di A/B; tidak ada syarat gateway untuk refleks lokal. |
| Dokumentasi & terminologi | "Koordinasi" dijelaskan sebagai sifat topologi di `ARCHITECTURE.md`/`GLOSSARY.md`; bukan modul baru. |
| Kode/API/dependency | **Nol perubahan.** |
| Masih tidak diputuskan | Q7 (shared context), Q5 (safe-bounded set), dan validasi H1–H5; ADR ini tidak menjawabnya. |

### Opsi B — dedicated coordinator service

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab komponen | Komponen baru mengambil alih sebagian wewenang `ControlPlane::route()`; berisiko duplikasi kepemilikan lifecycle/state; R2 SPOF menjadi perhatian nyata `[HYP]`. |
| ADR Accepted | ADR-001 (orkestrasi di `TCK`/`TGM`) perlu rekonsiliasi; ADR-003 (routing internal vs eksternal) perlu batas baru; ADR-022 berisiko dilanggar bila coordinator mengubah state tanpa mutasi eksplisit; ADR-021 tidak boleh dinegosiasi. |
| Deployment profile | Membutuhkan penempatan baru di profil mana pun; gateway dapat menjadi required path — bertentangan dengan ADR-012 ("node A/B tetap aman saat gateway offline") tanpa bukti baru. |
| Dokumentasi & terminologi | Perlu definisi "coordinator" di glosarium, indeks modul, dan batas TCK vs coordinator. |
| Kode/API/dependency | Akan memerlukan modul/service baru, API, state ownership, dan test suites — **tidak diotorisasi** oleh ADR ini. |
| Masih tidak diputuskan | Wewenang lifecycle/state, mekanisme SPOF, API, dependency, dan bukti resource; semua tetap `[HYP]`. |

### Opsi C — hierarchical gateway controller

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab komponen | Gateway Profil C menjadi controller untuk A/B; node tetap otonom untuk refleks; coordinator bukan service lepas melainkan peran profil. |
| ADR Accepted | ADR-003 (delegasi hierarkis) didukung; ADR-012 diperkuat; ADR-001/002/020/021/022 tetap konsisten bila wewenang dibatasi pada koordinasi, bukan mutasi kognisi. |
| Deployment profile | Selaras dengan ADR-012 (C mengoordinasi A/B); konsekuensi offline bergantung pada hipotesis H1–H5 — gateway unavailable tidak boleh dianggap terverifikasi. |
| Dokumentasi & terminologi | "Gateway controller" perlu dibedakan dari "TCK control plane"; tidak boleh disebut kernel (ADR-022). |
| Kode/API/dependency | **Nol perubahan untuk ADR ini**; implementasi di masa depan tetap membutuhkan desain dan otorisasi terpisah. |
| Masih tidak diputuskan | Kepemilikan shared context (Q7), delegasi timeout/stale result, dan validasi D5a H1–H5. |

## Rekomendasi (bukan keputusan)

Saya mengusulkan **Opsi A**, dengan Opsi C sebagai penguatan arah hierarchical yang sudah diterima Gate 3, hanya jika owner ingin menyatakan peran gateway secara eksplisit. Opsi B tidak disarankan tanpa desain, bukti SPOF, dan otorisasi terpisah. Rekomendasi ini **bukan** keputusan.

## Hubungan Ringkas dengan ADR Accepted

| ADR | Hubungan |
|---|---|
| ADR-001 | Orkestrasi di `TCK`/`TGM`; A/C konsisten, B perlu rekonsiliasi. |
| ADR-002 | Jalur kognisi adalah kapabilitas; A/C tidak mengubahnya. |
| ADR-003 | Routing internal vs eksternal dibedakan; A/C selaras, B perlu batas baru. |
| ADR-012 | Profil A/B/C/D; A/C konsisten; B berisiko melanggar otonomi A/B saat gateway offline. |
| ADR-016 | `tar-edge-c3` tetap di Profil A; tidak berubah di semua opsi. |
| ADR-019 | EBR: semua klaim di ADR ini berlabel `[FACT-IMPL]`/`[RESEARCH]`/`[HYP]`. |
| ADR-020 | `tar-control` dengan `tck`/`plane`; A/C konsisten, B berisiko duplikasi. |
| ADR-021 | Mutasi eksplisit TGM; A/C konsisten, B wajib mempertahankannya. |
| ADR-022 | TCK = control plane; A/C konsisten, B berpotensi melanggar. |

## Referensi ADR-021 (permanen, dapat diaudit)

- [ADR-021 @ commit `a18ba49d369d151365a7a55f9173f8d0304db1f1`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/a18ba49d369d151365a7a55f9173f8d0304db1f1/docs/ADR-021-goal-failure-and-recovery.md), blob `957a83d2ce0a2ad5ec81f761da55d70add20c41f`, **Accepted**, semantik **A2+B1+C1+D1+E1**.
- Catatan: `DESIGN-DECISIONS.md` di `main` tidak memuat ADR-021; rujukan permanen di atas yang berlaku.

## Keputusan Owner (belum diisi)

- [ ] A — koordinasi sebagai sifat topologi + routing yang ada
- [ ] B — dedicated coordinator service (perlu desain lanjutan)
- [ ] C — hierarchical gateway controller
- [ ] Tunda / minta iterasi discovery

**Catatan:** tanda centang bukan keputusan sampai owner mengisi dan status ADR diubah menjadi Accepted/Deprecated. ADR ini tidak mengubah roadmap, milestone, kode, API, dependency, firmware, atau ADR Accepted lain.

## Referensi lain

- [Discovery D3 — Topology Alternatives](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D3-topology-alternatives.md)
- [Discovery D5a — Offline Autonomy Evidence](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D5a-offline-autonomy-evidence.md)
- [Discovery D7 — ADR Candidates](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md)
- [Gate 3 Decision](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/GATE-3-DECISION.md)
- [ADR-022 (Accepted)](ADR-022-tck-control-plane.md)
