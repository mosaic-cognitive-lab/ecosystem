# MOSAIC Bilingual Documentation Governance
# Tata Kelola Dokumentasi Bilingual MOSAIC

**Policy ID:** BDG-001  
**Version / Versi:** 0.1  
**Status:** PROPOSED — Pending Owner Review / DIUSULKAN — Menunggu Tinjauan Owner  
**Official languages / Bahasa resmi:** Bahasa Indonesia (`id`) and English (`en`), with equal official status / Bahasa Indonesia (`id`) dan Bahasa Inggris (`en`), dengan status resmi yang setara  
**Scope / Cakupan:** MOSAIC ecosystem repositories / Seluruh repositori ekosistem MOSAIC

> **Draft notice / Pemberitahuan draf:** This document is a proposal, not an accepted ADR or an approved repository-wide policy. / Dokumen ini merupakan usulan, bukan ADR yang telah diterima atau kebijakan lintas-repositori yang telah disahkan.

---

## 1. Purpose / Tujuan

**EN**

This policy proposes a governance mechanism for maintaining MOSAIC documentation in Bahasa Indonesia and English. MOSAIC has an Indonesian foundation and an international adoption objective. Both languages must therefore remain accessible, accurate, and authoritative throughout the project's lifecycle.

**ID**

Kebijakan ini mengusulkan mekanisme tata kelola untuk memelihara dokumentasi MOSAIC dalam Bahasa Indonesia dan Bahasa Inggris. MOSAIC berakar dari Indonesia dan ditujukan untuk dapat diadopsi secara internasional. Karena itu, kedua bahasa harus tetap mudah diakses, akurat, dan berwenang sepanjang siklus hidup proyek.

## 2. Fundamental Principles / Prinsip Dasar

### 2.1 Equal Official Status / Status Resmi yang Setara

**EN**

- Bahasa Indonesia and English are both official documentation languages.
- Neither language is secondary, merely a convenience translation, or automatically superior to the other.
- Both versions have equal normative authority.
- Both versions must communicate equivalent technical meaning, decisions, requirements, constraints, and evidence.

**ID**

- Bahasa Indonesia dan Bahasa Inggris sama-sama merupakan bahasa dokumentasi resmi.
- Tidak ada bahasa yang menjadi versi sekunder, sekadar terjemahan pelengkap, atau otomatis lebih tinggi daripada bahasa lainnya.
- Kedua versi memiliki kewenangan normatif yang setara.
- Kedua versi wajib menyampaikan makna teknis, keputusan, persyaratan, batasan, dan bukti yang setara.

### 2.2 Semantic Equivalence / Kesetaraan Makna

**EN**

Equivalence does not require word-for-word translation. It requires the same technical meaning, normative force, scope, requirements, acceptance criteria, evidence references, and limitations.

**ID**

Kesetaraan tidak mengharuskan terjemahan kata demi kata. Yang diwajibkan adalah kesamaan makna teknis, kekuatan normatif, cakupan, persyaratan, kriteria penerimaan, referensi bukti, dan batasan.

### 2.3 Traceability / Ketertelusuran

**EN**

Every bilingual document pair must be traceable through a shared document identifier, logical version, counterpart link, and synchronization status.

**ID**

Setiap pasangan dokumen bilingual harus dapat ditelusuri melalui identitas dokumen bersama, versi logis, tautan ke dokumen pasangannya, dan status sinkronisasi.

### 2.4 No Silent Divergence / Tidak Boleh Ada Perbedaan yang Dibiarkan

**EN**

A substantive change in one language must trigger reconciliation of the counterpart. A document pair must not be represented as synchronized while a known semantic difference remains unresolved.

**ID**

Perubahan substansial pada salah satu bahasa harus memicu rekonsiliasi terhadap dokumen pasangannya. Pasangan dokumen tidak boleh dinyatakan tersinkronisasi selama masih terdapat perbedaan makna yang diketahui dan belum diselesaikan.

## 3. Scope and Document Classes / Cakupan dan Kelas Dokumen

**EN**

The bilingual requirement is proposed for:

- Repository README and contributor entry points.
- Architecture and system design documents.
- ADRs and decision indexes.
- Specifications, protocols, and contracts.
- Roadmaps, status reports, and governance policies.
- Glossaries and developer guidance.
- Evidence reports and review records, including their explanatory narrative.

Source code identifiers, API names, command names, file paths, raw logs, and machine-readable schemas should retain their exact technical form. Explanatory text surrounding them should be bilingual where applicable.

**ID**

Persyaratan bilingual diusulkan untuk:

- README repositori dan dokumen pengantar kontributor.
- Dokumen arsitektur dan desain sistem.
- ADR dan indeks keputusan.
- Spesifikasi, protokol, dan kontrak.
- Roadmap, laporan status, dan kebijakan tata kelola.
- Glosarium dan panduan pengembang.
- Laporan bukti dan catatan review, termasuk uraian penjelasnya.

Identifier kode sumber, nama API, nama perintah, path file, log mentah, dan skema yang dapat dibaca mesin harus mempertahankan bentuk teknis aslinya. Teks penjelas yang menyertainya dibuat bilingual jika relevan.

## 4. Proposed Repository Organization / Usulan Struktur Repositori

**EN**

The preferred long-term structure is separate language directories with stable counterpart paths:

```text
docs/
  id/
    ARCHITECTURE.md
    ROADMAP.md
    DESIGN-DECISIONS.md
    GLOSSARY.md
    policies/
  en/
    ARCHITECTURE.md
    ROADMAP.md
    DESIGN-DECISIONS.md
    GLOSSARY.md
    policies/
  shared/
    evidence/
    schemas/
    diagrams/
```

Repository root README files should provide clear entry points to both languages. The exact layout may be adapted per repository, provided document identity and counterpart traceability are preserved.

**ID**

Struktur jangka panjang yang diutamakan adalah direktori terpisah untuk setiap bahasa dengan path pasangan yang stabil:

```text
docs/
  id/
    ARCHITECTURE.md
    ROADMAP.md
    DESIGN-DECISIONS.md
    GLOSSARY.md
    policies/
  en/
    ARCHITECTURE.md
    ROADMAP.md
    DESIGN-DECISIONS.md
    GLOSSARY.md
    policies/
  shared/
    evidence/
    schemas/
    diagrams/
```

README di root repositori harus menyediakan akses yang jelas ke kedua bahasa. Struktur persisnya dapat disesuaikan pada setiap repositori, selama identitas dokumen dan ketertelusuran pasangannya tetap terjaga.

## 5. Document Identity and Metadata / Identitas dan Metadata Dokumen

**EN**

Each bilingual document pair should share:

- Stable document ID.
- Logical document version.
- Matching scope and section structure where practical.
- Language designation.
- Counterpart link.
- Synchronization status.
- Change history and provenance.

Example metadata:

```yaml
document_id: MOSAIC-ARCH-001
document_version: 1.0
language: id
official_status: equal
counterpart: ../en/ARCHITECTURE.md
synchronization_status: synchronized
```

The English counterpart uses the same `document_id` and `document_version`, with `language: en` and a reciprocal counterpart link. Different file hashes are expected and do not indicate divergence by themselves.

**ID**

Setiap pasangan dokumen bilingual sebaiknya memiliki:

- ID dokumen yang stabil.
- Versi dokumen logis yang sama.
- Cakupan dan struktur bagian yang bersesuaian jika memungkinkan.
- Penanda bahasa.
- Tautan ke dokumen pasangan.
- Status sinkronisasi.
- Riwayat perubahan dan provenance.

Contoh metadata versi Bahasa Indonesia ditampilkan di atas. Versi Bahasa Inggris menggunakan `document_id` dan `document_version` yang sama, dengan `language: en` serta tautan pasangan yang saling merujuk. Hash file yang berbeda merupakan hal wajar dan tidak dengan sendirinya menunjukkan perbedaan substansi.

## 6. Change Management / Pengelolaan Perubahan

**EN**

Changes should be classified as:

1. **Editorial:** spelling, grammar, formatting, or clarity changes that do not alter technical meaning.
2. **Semantic:** changes to technical meaning, scope, architecture, requirements, constraints, or normative statements.
3. **Evidence update:** changes to commit SHAs, test counts, commands, toolchains, hardware results, measurements, or evidence references.

For semantic changes, both language versions must be updated and reviewed together before the change is considered synchronized. Evidence updates must preserve identical underlying facts and references in both versions.

**ID**

Perubahan sebaiknya diklasifikasikan menjadi:

1. **Editorial:** perubahan ejaan, tata bahasa, format, atau kejelasan yang tidak mengubah makna teknis.
2. **Substansial:** perubahan makna teknis, cakupan, arsitektur, persyaratan, batasan, atau pernyataan normatif.
3. **Pembaruan bukti:** perubahan SHA commit, jumlah tes, perintah, toolchain, hasil hardware, pengukuran, atau referensi bukti.

Untuk perubahan substansial, kedua versi bahasa harus diperbarui dan ditinjau bersama sebelum perubahan dinyatakan tersinkronisasi. Pembaruan bukti harus mempertahankan fakta dan referensi dasar yang identik pada kedua versi.

## 7. Bilingual Review / Review Bilingual

**EN**

Substantive changes require review for:

- Technical accuracy.
- Terminology consistency.
- Equivalent normative force.
- Missing, weakened, or additional requirements.
- Evidence and cross-reference consistency.

Review may be divided between language reviewers, but the final review record must establish semantic equivalence. Machine translation may assist drafting; it cannot independently approve a normative document or establish semantic equivalence.

**ID**

Perubahan substansial wajib ditinjau dari aspek:

- Akurasi teknis.
- Konsistensi terminologi.
- Kesetaraan kekuatan normatif.
- Persyaratan yang hilang, melemah, atau bertambah.
- Konsistensi bukti dan referensi silang.

Review dapat dibagi di antara reviewer bahasa, tetapi catatan review akhir harus memastikan kesetaraan makna. Terjemahan mesin boleh membantu penyusunan draf, tetapi tidak dapat secara mandiri mengesahkan dokumen normatif atau membuktikan kesetaraan makna.

## 8. Normative Language / Bahasa Normatif

**EN**

Normative terms must preserve the same force in both languages. The proposed glossary mapping is:

| English | Bahasa Indonesia |
|---|---|
| MUST | WAJIB |
| MUST NOT | DILARANG |
| SHOULD | SEBAIKNYA |
| SHOULD NOT | SEBAIKNYA TIDAK |
| MAY | BOLEH |
| REQUIRED | DIWAJIBKAN |
| OPTIONAL | OPSIONAL |
| PROPOSED | DIUSULKAN |
| ACCEPTED | DITERIMA |
| DEPRECATED | TIDAK DIREKOMENDASIKAN LAGI |

The glossary defines terminology but does not override an accepted ADR or specification.

**ID**

Istilah normatif wajib mempertahankan kekuatan makna yang sama dalam kedua bahasa. Pemetaan glosarium yang diusulkan tercantum pada tabel di atas.

Glosarium mendefinisikan terminologi, tetapi tidak mengesampingkan ADR atau spesifikasi yang telah diterima.

## 9. ADR Governance / Tata Kelola ADR

**EN**

Each new MOSAIC ADR should have Indonesian and English versions under one shared ADR identifier. Both versions must preserve identical options, decision, rationale, consequences, status, and evidence references.

Existing accepted ADRs must be migrated without changing their historical decision or acceptance provenance. Translation must not silently modify an accepted architectural decision.

**ID**

Setiap ADR MOSAIC yang baru sebaiknya memiliki versi Bahasa Indonesia dan Bahasa Inggris dengan satu ID ADR bersama. Kedua versi wajib mempertahankan opsi, keputusan, alasan, konsekuensi, status, dan referensi bukti yang identik.

ADR yang telah diterima harus dimigrasikan tanpa mengubah keputusan historis atau provenance penerimaannya. Penerjemahan tidak boleh secara diam-diam mengubah keputusan arsitektur yang telah diterima.

## 10. Synchronization States / Status Sinkronisasi

| State | English meaning | Makna Bahasa Indonesia |
|---|---|---|
| DRAFT | One or both versions are being prepared. | Satu atau kedua versi sedang disusun. |
| REVIEW REQUIRED | Semantic equivalence review is pending. | Review kesetaraan makna belum selesai. |
| SYNCHRONIZED | Both versions are aligned. | Kedua versi telah selaras. |
| OUT OF SYNC | A known change has not been reconciled. | Perubahan yang diketahui belum direkonsiliasi. |
| BLOCKED | A semantic disagreement remains unresolved. | Perbedaan makna belum terselesaikan. |
| DEPRECATED | Both versions have been superseded or retired. | Kedua versi telah digantikan atau dihentikan. |

**EN:** OUT OF SYNC does not automatically invalidate a historical decision. It indicates that the documentation pair requires reconciliation.

**ID:** OUT OF SYNC tidak otomatis membatalkan keputusan historis. Status ini menunjukkan bahwa pasangan dokumentasi memerlukan rekonsiliasi.

## 11. Conflict Resolution / Penyelesaian Perbedaan Makna

**EN**

When the two versions differ in meaning:

1. Record a documentation discrepancy.
2. Identify the affected statements and classify the difference.
3. Consult the originating ADR, specification, or owner decision.
4. Propose corrections to both versions.
5. Obtain owner approval if a normative interpretation or architectural decision is affected.
6. Record the resolution and revision provenance.

Neither language is presumed correct merely because it was edited first. If the intended meaning cannot be established, the pair remains BLOCKED until clarified.

**ID**

Jika kedua versi berbeda makna:

1. Catat sebagai ketidaksesuaian dokumentasi.
2. Identifikasi pernyataan yang terdampak dan klasifikasikan perbedaannya.
3. Periksa ADR, spesifikasi, atau keputusan owner yang menjadi sumber.
4. Usulkan koreksi pada kedua versi.
5. Dapatkan persetujuan owner jika interpretasi normatif atau keputusan arsitektur terdampak.
6. Catat penyelesaian dan provenance revisinya.

Tidak ada bahasa yang otomatis dianggap benar hanya karena diedit lebih dahulu. Jika makna yang dimaksud tidak dapat dipastikan, pasangan dokumen tetap berstatus BLOCKED sampai ada klarifikasi.

## 12. EBR Integration / Integrasi EBR

**EN**

Bilingual documentation must preserve the Evidence-Based Release model. Both versions must reference the same:

- Evidence identifiers and commit SHAs.
- Test commands, results, and test categories.
- Toolchain and configuration.
- Hardware identity and measurement values.
- Verification level and limitations.

Translation must never upgrade an evidence status. For example, Documented must not become Verified; Host Verified must not become Target Verified; Emulator Verified must not become Physical Hardware Verified; Proposed must not become Accepted; and Unreviewed must not become Reviewed.

Evidence is shared; explanatory documentation is bilingual.

**ID**

Dokumentasi bilingual wajib mempertahankan model Evidence-Based Release. Kedua versi harus merujuk pada hal yang sama:

- Identitas bukti dan SHA commit.
- Perintah tes, hasil, dan kategori pengujian.
- Toolchain dan konfigurasi.
- Identitas hardware dan nilai pengukuran.
- Tingkat verifikasi dan batasannya.

Penerjemahan tidak boleh menaikkan status bukti. Contohnya, Documented tidak boleh berubah menjadi Verified; Host Verified tidak boleh berubah menjadi Target Verified; Emulator Verified tidak boleh berubah menjadi Physical Hardware Verified; Proposed tidak boleh berubah menjadi Accepted; dan Unreviewed tidak boleh berubah menjadi Reviewed.

Buktinya digunakan bersama; dokumentasi penjelasannya tersedia dalam dua bahasa.

## 13. Automation and Quality Checks / Otomasi dan Pemeriksaan Kualitas

**EN**

Future CI checks may validate counterpart existence, document IDs, logical versions, synchronization states, required sections, links, and stale references.

Automated checks can detect structural inconsistencies but cannot prove semantic equivalence. Human review remains required for substantive changes.

**ID**

CI di masa mendatang dapat memeriksa keberadaan dokumen pasangan, ID dokumen, versi logis, status sinkronisasi, bagian wajib, tautan, dan referensi yang sudah usang.

Pemeriksaan otomatis dapat mendeteksi ketidakkonsistenan struktural, tetapi tidak dapat membuktikan kesetaraan makna. Review manusia tetap diperlukan untuk perubahan substansial.

## 14. Migration Strategy / Strategi Migrasi

**EN**

The proposed rollout is incremental:

1. **Governance foundation:** approve the policy, establish the bilingual glossary, metadata, naming conventions, and review responsibilities.
2. **Core documentation:** migrate README, architecture, design decisions, roadmap, and core specifications.
3. **ADR and historical records:** migrate accepted ADRs while preserving historical acceptance provenance.
4. **Full ecosystem:** extend the policy to tar-runtime and experiments, introduce structural CI checks, and conduct periodic synchronization audits.

Migration must not change technical behavior or silently alter historical decisions.

**ID**

Penerapan yang diusulkan dilakukan secara bertahap:

1. **Fondasi tata kelola:** sahkan kebijakan, susun glosarium bilingual, metadata, konvensi penamaan, dan tanggung jawab review.
2. **Dokumentasi inti:** migrasikan README, arsitektur, keputusan desain, roadmap, dan spesifikasi inti.
3. **ADR dan catatan historis:** migrasikan ADR yang telah diterima dengan tetap mempertahankan provenance penerimaan historis.
4. **Seluruh ekosistem:** terapkan kebijakan pada tar-runtime dan experiments, tambahkan pemeriksaan CI struktural, dan lakukan audit sinkronisasi berkala.

Migrasi tidak boleh mengubah perilaku teknis atau secara diam-diam mengubah keputusan historis.

## 15. Approval and Authority / Persetujuan dan Kewenangan

**EN**

This document is a proposal and has no policy authority until explicitly approved by the MOSAIC owner. Until approval:

- Existing repository language conventions remain in effect.
- This draft does not authorize repository-wide migration.
- No accepted ADR is modified.
- No implementation, milestone, or roadmap change is authorized.

**ID**

Dokumen ini masih berupa usulan dan belum memiliki kewenangan sebagai kebijakan sampai disetujui secara eksplisit oleh owner MOSAIC. Sebelum persetujuan:

- Konvensi bahasa yang berlaku di masing-masing repositori tetap digunakan.
- Draf ini tidak memberikan otorisasi migrasi lintas-repositori.
- Tidak ada ADR yang telah diterima yang diubah.
- Tidak ada implementasi, milestone, atau perubahan roadmap yang diotorisasi.

### Proposed Policy Statement / Pernyataan Kebijakan yang Diusulkan

**EN**

"MOSAIC recognizes Bahasa Indonesia and English as equal official documentation languages. Both versions carry equal authority and must preserve equivalent technical meaning, decisions, requirements, and evidence."

**ID**

"MOSAIC mengakui Bahasa Indonesia dan Bahasa Inggris sebagai bahasa dokumentasi resmi yang setara. Kedua versi memiliki kewenangan yang sama dan wajib mempertahankan kesetaraan makna teknis, keputusan, persyaratan, dan bukti."

---

**End of Draft / Akhir Draf**  
**BDG-001 v0.1 — PROPOSED / DIUSULKAN**
