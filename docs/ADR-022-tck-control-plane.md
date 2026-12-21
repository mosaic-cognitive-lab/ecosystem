# ADR-022: TCK sebagai Kapabilitas Control Plane, bukan Kernel Kognitif

**Status:** **Proposed** — untuk diputuskan owner. Belum Accepted. Memproses ADR ini bukan berarti menerima isinya.
**Candidate:** ADR-C01 dari [discovery D7](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md).
**Gate 3:** B (TAR-centered modular runtime) diterima sebagai fondasi; keputusan ini masih terbuka (Q3).
**Tanggal:** 2026-12-21

## Konteks

1. **Implementasi aktual (`[FACT-IMPL]`):** `tar-control::tck` berisi `Policy<const MAX_RULES>` immutable default-deny, `ModuleRegistry` dengan lifecycle eksplisit, dan `RouteHint` → `CognitivePath {Fast, Predictive, Deliberative}`. `ControlPlane::route()` memvalidasi goal non-terminal, memeriksa policy, memilih modul per jalur, lalu memilih specialist dari `ModelCatalog` berdasarkan `ResourceBudget`. TCK **tidak mengeksekusi** kognisi; ia mengambil keputusan kontrol.
2. **ADR-020 (Accepted):** `tar-control` sengaja menjadi satu crate dengan modul `tck`/`tgm`/`tmr`/`plane`, `#![no_std]`, zero-heap, `#![forbid(unsafe_code)]`, hanya bergantung pada `tar-core`; `tar-core` dan `tar-edge-c3` tidak diubah. Jalur kognisi nyata (`TRS`/`TWM`/`TRM`) dinyatakan sebagai pekerjaan berikutnya — bukan tanggung jawab TCK.
3. **ADR-021 (Accepted):** TGM memiliki semantik kegagalan final (A2+B1+C1+D1+E1): `fail(parent)` tidak cascade, child state tetap, `Failed` terminal, tanpa retry/cancel/recovery. Ini menegaskan prinsip "mutasi eksplisit", yang relevan jika TCK diberi kewenangan lebih luas.
4. **Masalah yang ingin diselesaikan:** nama "Tiny Cognitive Kernel" menyiratkan TCK memiliki kognisi/eksekusi, padahal kode hanya melakukan policy + registry + routing. Discovery D2/D4 menunjukkan risiko duplikasi kontrol bila TCK diubah menjadi subsystem yang menjalankan jalur kognisi. Gate 3 menerima B sebagai fondasi, tetapi belum memutuskan apakah istilah "kernel" dipertahankan.
5. **Batas bukti (`[HYP]`):** apakah koordinasi antar-node menjadi sifat topologi atau modul tersendiri masih Q7/D9; ADR ini tidak menyelesaikannya.

## Alternatif yang Dipertimbangkan

### Opsi A — TCK tetap kapabilitas control plane di dalam TAR (direkomendasikan, belum diputuskan)
- **Deskripsi:** TCK tetap modul `tar-control::tck` + `plane`. Kepemilikan: policy, registry lifecycle, routing. Tidak mengeksekusi `TRS`/`TWM`/`TRM` dan tidak mengubah state kognitif secara implisit.
- **Kelebihan:** selaras dengan ADR-020; tidak ada duplikasi `ControlPlane::route()`; tidak perlu diff produksi; kontrak ADR-021 tetap utuh.
- **Kekurangan:** nama "Kernel" tetap berpotensi menyesatkan sampai glosarium diklarifikasi; tidak menyelesaikan Q3 (istilah) dan Q7 (koordinasi) sendirian.

### Opsi B — TCK dinaikkan menjadi subsystem yang memiliki eksekusi kognitif
- **Deskripsi:** TCK tidak lagi hanya router; ia menjalankan atau mengorkestrasi jalur Fast/Predictive/Deliberative sebagai subsystems.
- **Kelebihan:** satu titik masuk untuk seluruh kognisi; istilah "kernel" menjadi konsisten secara harfiah.
- **Kekurangan:** bertabrakan dengan `ControlPlane::route()` (ADR-020); berisiko memindahkan mutasi state ke kontrol (melanggar semangat ADR-021); perlu desain API, dependency, dan uji baru — tidak diotorisasi oleh discovery. `[HYP]`

### Opsi C — Ubah istilah: "control plane" untuk TCK, "kernel" untuk `tar-core`
- **Deskripsi:** tidak mengubah perilaku; hanya dokumentasi, glosarium, dan indeks. TCK = control plane; `tar-core` = kernel runtime.
- **Kelebihan:** paling jujur terhadap implementasi; biaya rendah; tidak menyentuh ADR Accepted.
- **Kekurangan:** butuh migrasi terminologi di `ARCHITECTURE.md`, `GLOSSARY.md`, `DESIGN-DECISIONS.md`, dan README; berisiko membingungkan pembaca lama. Termasuk pertanyaan Q3 yang harus diputuskan owner.

## Konsekuensi (jika Opsi A atau C dipilih)

### Positif
- Batas TCK–kognisi menjadi eksplisit; koordinasi/routing dibedakan dari reasoning (D1 R17–R19 sebagai `[RESEARCH]`, bukan aturan Accepted).
- ADR-020/021 tetap konsisten; tidak ada perubahan kode produksi atau API yang tidak disetujui.
- Landasan stabil untuk memproses ADR-C05 (koordinasi sebagai sifat topologi) terpisah.

### Negatif
- Nama lama "Tiny Cognitive Kernel" tetap ada di dokumen lama sampai klarifikasi terminologi (Opsi A).
- Tidak menjawab Q7 (pemilik koordinasi lintas-node) dan Q6 ( feasibilitas prediksi di Profil B).

### Netral
- Status hipotesis D5a H1–H5 tidak berubah; tetap `[HYP]` sampai ada bukti EBR baru.
- Tidak ada perubahan roadmap, milestone, atau implementasi yang diizinkan oleh ADR ini.

## Hubungan dengan ADR yang Sudah Diterima

| ADR | Hubungan | Efek jika ADR-022 Accepted |
|---|---|---|
| **ADR-011** (Rust `no_std` inti) | TCK mengikuti batas `no_std` melalui `tar-control` | Tidak berubah |
| **ADR-012** (profil A/B/C/D) | TCK sebagai kontrol ringan di A/B, penuh di C; Opsi B bisa menggeser profil | A/C: tidak berubah; B: perlu tinjau ulang profil |
| **ADR-014** (`tar-core` zero-dependency) | Opsi C mengukuhkan "kernel" = `tar-core` | A: netral; C: klarifikasi terminologi |
| **ADR-016** (`tar-edge-c3`, TRS aturan) | TRS tetap di edge, bukan di TCK | Tidak berubah |
| **ADR-017** (TNR/TNM model referensi) | TCK tidak menjadi pemilik model referensi | Tidak berubah |
| **ADR-018** (pemisahan repo) | TCK tetap di `tar-runtime`; ADR ini di `ecosystem` | Tidak berubah |
| **ADR-019** (EBR) | Semua klaim di ADR ini berlabel `[FACT-IMPL]`/`[HYP]`/`[RESEARCH]` | Tidak berubah |
| **ADR-020** (`tar-control` + `tck`/`tgm`/`tmr`/`plane`) | A/C mempertahankan; B mengubah kepemilikan | A/C: konsisten; B: konflik perlu resolved |
| **ADR-021** (semantik kegagalan TGM) | Prinsip mutasi eksplisit dipertahankan; TCK tidak boleh mengubah state goal diam-diam | A/C: konsisten; B: risiko konflik |

## Rekomendasi (bukan keputusan)

Saya mengusulkan **Opsi A** dengan klarifikasi terminologi ringan (kombinasi A+C di tingkat dokumentasi), tetapi **status tetap Proposed** sampai owner memutuskan. Opsi B tidak disarankan tanpa desain dan otorisasi terpisah.

## Keputusan Owner (belum diisi)

- [ ] A — TCK tetap control plane (perilaku tidak berubah)
- [ ] B — TCK menjadi subsystem kognitif (perlu desain lanjutan)
- [ ] C — ubah istilah saja (TCK = control plane; kernel = `tar-core`)
- [ ] Tunda / minta iterasi discovery

**Catatan:** tanda centang di atas bukan keputusan sampai owner mengisi dan ADR status diubah menjadi Accepted/Deprecated. Jangan menambahkan ADR-022 ke `DESIGN-DECISIONS.md` sebagai Accepted tanpa keputusan eksplisit.

## Referensi

- [Discovery D2 — Responsibility Matrix](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D2-responsibility-matrix.md)
- [Discovery D4 — Recommendation](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D4-recommendation.md)
- [Discovery D7 — ADR Candidates](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/D7-adr-candidates.md)
- [Gate 3 Decision](https://github.com/mosaic-cognitive-lab/ecosystem/blob/discovery/trs-twm-trm-tck-package/docs/discovery/GATE-3-DECISION.md)
- [ADR-020 & ADR-021](DESIGN-DECISIONS.md) — status Accepted di branch masing-masing
