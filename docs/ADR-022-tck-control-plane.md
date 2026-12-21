# ADR-022: TCK sebagai Kapabilitas Control Plane, bukan Kernel Kognitif

**Status:** **Accepted** — keputusan owner 2026-12-21: **Opsi A+C** (TCK tetap kapabilitas control plane di `tar-control`, dengan klarifikasi terminologi: TCK = control plane, "kernel" = `tar-core`). Status ini ditetapkan setelah review Request Changes ditutup dan dicatat secara formal di bawah.
**Review:** Request Changes yang diajukan 2026-12-21; revisi ini menanggapi kelima poin (lihat bagian Disposisi Review di bawah).
**Candidate:** ADR-C01 dari [discovery D7](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md).
**Gate 3:** B (TAR-centered modular runtime) diterima sebagai fondasi; Q3 (terminologi) kini tertutup oleh keputusan A+C pada ADR ini.
**Tanggal:** 2026-12-21
**Provenance penerimaan:** [PR #7](https://github.com/mosaic-cognitive-lab/ecosystem/pull/7), squash-merge commit [`b48021ba498e51ea757adf09de4dcaa230767641`](https://github.com/mosaic-cognitive-lab/ecosystem/commit/b48021ba498e51ea757adf09de4dcaa230767641). Keputusan owner A+C dicatat di commit `b486997e63923ce5615c50f87a13c3eeee2e46aa`. Judul PR #7 masih memakai kata "Proposed" dari draft awal; status dokumen yang berlaku adalah **Accepted**.

## Konteks

1. **Implementasi aktual (`[FACT-IMPL]`):** `tar-control::tck` berisi `Policy<const MAX_RULES>` immutable default-deny, `ModuleRegistry` dengan lifecycle eksplisit, dan `RouteHint` → `CognitivePath {Fast, Predictive, Deliberative}`. `ControlPlane::route()` memvalidasi goal non-terminal, memeriksa policy, memilih modul per jalur, lalu memilih specialist dari `ModelCatalog` berdasarkan `ResourceBudget`. TCK **tidak mengeksekusi** kognisi; ia mengambil keputusan kontrol. Implementasi ini berhasil dikompilasi untuk target MCU, tetapi itu **tidak** membuktikan TCK digunakan di profil A/B.
2. **ADR-020 (Accepted):** `tar-control` adalah satu crate dengan `tck`/`tgm`/`tmr`/`plane`, `#![no_std]`, zero-heap, `#![forbid(unsafe_code)]`; `tar-core` dan `tar-edge-c3` tidak diubah. Jalur kognisi nyata (`TRS`/`TWM`/`TRM`) adalah pekerjaan berikutnya — bukan eksekusi di dalam TCK.
3. **ADR-021 (Accepted):** semantik kegagalan TGM final A2+B1+C1+D1+E1 — `fail(parent)` tidak cascade, child state tetap, `Failed` terminal, tanpa retry/cancel/recovery. Prinsip "mutasi eksplisit" ini relevan bila TCK diberi kewenangan atas lifecycle/state.
4. **ADR-001/002/003 (Accepted):** TAR menjalankan agen & kontrak eksekusi, orkestrasi berada di `TCK`/`TGM` (ADR-001); tiga jalur `TRS`/`TWM`/`TRM` (ADR-002); topologi hibrida dengan routing internal vs eksternal dipisahkan (ADR-003).
5. **Masalah:** nama "Tiny Cognitive Kernel" menyiratkan TCK memiliki kognisi/eksekusi, padahal kode hanya policy + registry + routing. Gate 3 menerima B sebagai fondasi, tetapi belum memutuskan apakah terminologi "kernel" dipertahankan (Q3).
6. **Batas bukti (`[HYP]`):** koordinasi antar-node sebagai sifat topologi atau modul tersendiri masih Q7; ADR ini tidak menyelesaikannya.

## Opsi yang Dipertimbangkan

### Opsi A — TCK tetap kapabilitas control plane, tanpa perubahan terminologi
TCK tetap `tar-control::tck` + `plane`; nama "Tiny Cognitive Kernel" dipertahankan apa adanya. TCK tidak menjalankan/mengorkestrasi jalur kognisi.

### Opsi B — TCK menjadi subsystem yang menjalankan **atau** mengorkestrasi jalur kognitif
TCK tidak lagi hanya router. Perlu didefinisikan secara eksplisit apakah ia:
- **B1 — mengeksekusi** `TRS`/`TWM`/`TRM` di dalam TCK (memiliki lifecycle dan state jalur); atau
- **B2 — mengorkestrasi** jalur tersebut sebagai koordinator, mengambil keputusan eksekusi dan mutasi state tanpa menjalankan modelnya sendiri.

Tanpa pembedaan B1/B2, Opsi B bukan pilihan yang dapat diputuskan. Analisis awal: B1 bertabrakan langsung dengan ADR-002 (jalur adalah kapabilitas, bukan milik TCK) dan ADR-020 (`tar-control` tidak mengubah `tar-core`/`tar-edge-c3`); B2 berisiko bertabrakan dengan ADR-003 (routing internal vs eksternal) dan ADR-021 (mutasi state tersembunyi) kecuali kewenangannya dibatasi eksplisit.

### Opsi C — Ubah terminologi saja: TCK = control plane, "kernel" = `tar-core`
Perilaku tidak berubah. Hanya dokumentasi, glosarium, dan indeks yang diperbarui.

### Opsi A+C — TCK tetap control plane **dan** terminologi diklarifikasi
Kombinasi eksplisit: perilaku Opsi A dipertahankan, ditambah perubahan dokumentasi Opsi C. Ini adalah opsi yang dapat dipilih owner secara langsung (bukan asumsi bahwa A otomatis termasuk C).

## Konsekuensi per Opsi

### Opsi A — tetap control plane, nama tidak diubah

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab komponen | `tck` + `plane` tetap menjadi policy/registry/router; `TRS`/`TWM`/`TRM` tetap di luar TCK. Tidak ada pemilik baru untuk eksekusi kognisi. |
| ADR Accepted | ADR-001/002/003/020/021 tetap konsisten; ADR-012 tidak berubah. |
| Deployment profile | TCK tetap modul kontrol di Profil C; kompilasi MCU tidak dijadikan bukti penggunaan di A/B (koreksi terhadap ADR-012). |
| Dokumentasi & terminologi | Nama "Tiny Cognitive Kernel" tetap dipakai; potensi salah tafsir tetap ada dan tidak diselesaikan. |
| Kode/API/dependency | **Nol perubahan.** |
| Masih tidak diputuskan | Q3 (terminologi), Q7 (pemilik koordinasi), dan apakah Opsi C perlu menyusul. |

### Opsi B — subsystem kognitif (B1 eksekusi / B2 orkestrasi)

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab komponen | TCK menjadi pemilik lifecycle/state jalur. B1: menjalankan model/TRS di dalam TCK. B2: memutuskan dan memutasi state jalur tanpa menjalankan modelnya. `ControlPlane::route()` berisiko duplikat denganyor kewenangan baru. |
| ADR Accepted | ADR-001: orkestrasi di `TCK`/`TGM` tetap, tetapi perluasan ke eksekusi menggeser makna. ADR-002: jalur bukan lagi kapabilitas lepas. ADR-003: harus didefinisikan ulang routing internal vs eksternal. ADR-020: `tar-control` berubah peran. ADR-021: mutasi state harus eksplisit atau konflik. Perlu ADR terpisah untuk merekonsiliasi. |
| Deployment profile | ADR-012 menempatkan TCK di Profil C; B1/B2 menuntut kehadiran kontrol kognitif lebih dalam di A/B → perlu tinjau ulang profil dan bukti resource (D6), bukan asumsi kompilasi. |
| Dokumentasi & terminologi | "Kernel" menjadi harfiah untuk B1/B2; `ARCHITECTURE.md`, `GLOSSARY.md`, `DESIGN-DECISIONS.md` perlu revisi besar. |
| Kode/API/dependency | B1/B2 memerlukan desain API baru, kewenangan mutasi state, kemungkinan dependency model, dan test suites baru — **tidak diotorisasi** oleh ADR ini. |
| Masih tidak diputuskan | Pilihan B1 vs B2; kewenangan lifecycle/state; bagaimana ADR-021 dipertahankan; resource profile A/B; API dan dependency. |

### Opsi C — terminologi saja

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab komponen | Tidak berubah; `tck` tetap control plane. |
| ADR Accepted | ADR-001/002/003/020/021 tidak berubah; ADR-012 tidak berubah. ADR-014 (kernel = `tar-core`) diperkuat secara terminologis. |
| Deployment profile | Tidak berubah; TCK tetap Profil C sesuai ADR-012. |
| Dokumentasi & terminologi | "TCK" = control plane, "kernel" = `tar-core`. Perlu revisi di `ARCHITECTURE.md`, `GLOSSARY.md`, indeks ADR, README. |
| Kode/API/dependency | **Nol perubahan.** |
| Masih tidak diputuskan | Apakah perubahan terminologi cukup tanpa perubahan perilaku (Q3). |

### Opsi A+C — control plane + klarifikasi terminologi

| Aspek | Dampak |
|---|---|
| Struktur & tanggung jawab komponen | Sama seperti A: `tck` + `plane` tetap policy/registry/router; jalur kognisi tetap di luar. |
| ADR Accepted | Sama seperti A, ditambah penguatan terminologi ADR-014; tidak ada ADR Accepted yang diubah. |
| Deployment profile | Sama seperti A: TCK di Profil C; tidak klaim penggunaan A/B dari kompilasi. |
| Dokumentasi & terminologi | Sama seperti C: "TCK" = control plane, "kernel" = `tar-core`. Ini menyelesaikan Q3. |
| Kode/API/dependency | **Nol perubahan.** |
| Masih tidak diputuskan | Q7 (koordinasi lintas-node) dan validasi hipotesis D5a H1–H5. |

## Keputusan (Accepted)

Owner memilih **Opsi A+C** pada 2026-12-21: TCK tetap sebagai kapabilitas control plane di dalam `tar-control` (perilaku tidak diubah), dengan klarifikasi terminologi — TCK adalah *control plane*, sedangkan "kernel" mengacu pada `tar-core`. Keputusan ini paling sesuai dengan implementasi aktual dan ADR-020, serta menutup Q3 tanpa perubahan kode. Bagian "Keputusan Owner" di bawah berisi catatan formalnya.

## Hubungan Ringkas dengan ADR Accepted

| ADR | Hubungan |
|---|---|
| ADR-001 | TAR menjalankan agen; orkestrasi di `TCK`/`TGM` — A/A+C/C konsisten; B perlu definisi ulang. |
| ADR-002 | Tiga jalur kognisi adalah kapabilitas — A/A+C/C konsisten; B1/B2 menggeser kepemilikan. |
| ADR-003 | Routing internal vs eksternal dibedakan — B2 wajib diklarifikasi; A/A+C/C tidak berubah. |
| ADR-012 | TCK tercantum di Profil C; kompilasi MCU bukan bukti pemakaian Profil A/B. |
| ADR-014 | "Kernel" = `tar-core` — C/A+C mengukuhkan terminologi. |
| ADR-020 | `tar-control` dengan `tck`/`tgm`/`tmr`/`plane` — A/A+C/C konsisten; B konflik. |
| ADR-021 | Mutasi eksplisit TGM — A/A+C/C konsisten; B memerlukan batas kewenangan. |

## Referensi ADR-021 (permanen, dapat diaudit)

- Dokumen: `docs/ADR-021-goal-failure-and-recovery.md`
- **Teks Accepted di `main` (provenance aktif):** blob [`beb4e7f8df8119203fb7a7d41279bd4284f3ba64`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/12957039bedae46ead9705c2bf60fee771476451/docs/ADR-021-goal-failure-and-recovery.md), dipublikasikan oleh PR #10 / commit `12957039bedae46ead9705c2bf60fee771476451`. `docs/DESIGN-DECISIONS.md` di `main` kini mengindeks ADR-021 (dan ADR-023), sehingga ADR-021 **dapat** diaudit langsung di `main`.
- **Provenance historis:** [ADR-021 @ commit `a18ba49d369d151365a7a55f9173f8d0304db1f1`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/a18ba49d369d151365a7a55f9173f8d0304db1f1/docs/ADR-021-goal-failure-and-recovery.md), branch `fase-3b-tgm-design`, blob `957a83d2ce0a2ad5ec81f761da55d70add20c41f` — jejak awal penetapan Accepted; teks sama secara substansi (selisih BOM menurut audit 2026-12-22). Tetap berlaku sebagai rujukan historis, bukan lagi satu-satunya cara mengaudit ADR-021.
- Status di kedua dokumen tersebut: **Accepted**.
- Semantik final yang dikutip ADR ini: **A2 + B1 + C1 + D1 + E1** — tanpa cascade, state child tetap, `Failed` terminal, tanpa retry, tanpa cancel, tanpa recovery otomatis. Tidak ada opsi lain yang diklaim Accepted.
- Koreksi 2026-12-22: catatan lama yang menyatakan `DESIGN-DECISIONS.md` di `main` hanya memuat sampai ADR-020 dan ADR-021 tidak dapat diaudit di `main` **tidak lagi benar** setelah PR #10.

## Disposisi Review (Request Changes, 2026-12-21)

| # | Temuan | Perbaikan |
|---|---|---|
| 1 | A dan C tumpang tindih; kombinasi tidak tersedia sebagai pilihan | Menambahkan **Opsi A+C** sebagai pilihan eksplisit; rekomendasi diubah ke A+C. |
| 2 | Pemetaan ADR-012 keliru (TCK di Profil C, bukan A/B) | Semua tabel konsekuensi diperbaiki: TCK di Profil C; kompilasi MCU bukan bukti pemakaian A/B. |
| 3 | Opsi B terlalu luas; kewenangan lifecycle/state belum jelas; perlu analisis ADR-001/002/003/020/021 | Opsi B dipecah B1 (eksekusi) / B2 (orkestrasi), ditambah analisis ADR-001/002/003/020/021 di konsekuensi dan tabel hubungan. |
| 4 | Konsekuensi tidak simetris (B tidak dibahas; pernyataan nama lama tidak cocok untuk C) | Empat subbagian konsekuensi (A/B/C/A+C) dengan enam aspek identik; pernyataan terminologi diselaraskan per opsi. |
| 5 | Referensi ADR-021 tidak dapat diaudit di `main` (temuan pada saat review 2026-12-21) | Tautan permanen ke blob/commit ADR-021 Accepted ditambahkan, dengan blob SHA dan semantik A2+B1+C1+D1+E1. Catatan 2026-12-22: temuan ini telah terselesaikan oleh PR #10 — ADR-021 kini dapat diaudit langsung di `main` (lihat provenance aktif di atas). |

## Keputusan Owner (dicatat 2026-12-21)

- [ ] A — TCK tetap control plane, terminologi tidak diubah
- [x] **A+C** — TCK tetap control plane, terminologi diklarifikasi (TCK = control plane, kernel = `tar-core`)
- [ ] B1 — TCK subsystem yang mengeksekusi jalur (ditolak dalam keputusan ini; perlu desain dan otorisasi terpisah)
- [ ] B2 — TCK subsystem yang mengorkestrasi jalur (ditolak dalam keputusan ini; perlu desain dan otorisasi terpisah)
- [ ] C — terminologi saja (tercakup dalam A+C)
- [ ] Tunda / minta iterasi discovery

**Catatan formal:** owner secara eksplisit memilih A+C pada 2026-12-21 setelah Request Changes ditutup. Status ADR diubah menjadi **Accepted** dan ADR-022 didaftarkan di `DESIGN-DECISIONS.md`. Keputusan ini tidak mengubah kode, API, dependency, firmware, ADR Accepted lain, roadmap, atau milestone. B1/B2 tetap ditolak dalam ADR ini dan hanya dapat dibuka melalui ADR/otorisasi terpisah.

## Referensi lain

- [Discovery D2](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D2-responsibility-matrix.md)
- [Discovery D4](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D4-recommendation.md)
- [Discovery D7](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md)
- [Gate 3 Decision](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/GATE-3-DECISION.md)
