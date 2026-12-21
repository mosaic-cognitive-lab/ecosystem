# ADR-021: Semantik Kegagalan dan Pemulihan TGM (Fase 3B)

Status: **Accepted** (keputusan final; konsisten dengan invariant dan state transition v1)

**Provenance (teks Accepted di `main`):** blob [`beb4e7f8df8119203fb7a7d41279bd4284f3ba64`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/12957039bedae46ead9705c2bf60fee771476451/docs/ADR-021-goal-failure-and-recovery.md), dipublikasikan oleh PR #10 / commit `12957039bedae46ead9705c2bf60fee771476451`. Commit branch `a18ba49d369d151365a7a55f9173f8d0304db1f1` (`fase-3b-tgm-design`), blob `957a83d2ce0a2ad5ec81f761da55d70add20c41f`, tetap dicatat sebagai **provenance historis** (teks sama secara substansi; selisih BOM menurut audit 2026-12-22), bukan lagi satu-satunya lokasi teks Accepted. Status dan isi keputusan tidak berubah.

## Konteks

Temuan judge independen round 1 (Fase 3A) F9: perilaku `TGM::fail` terhadap child goals belum ditentukan dengan jelas. Dokumen desain Fase 3A (`ecosystem/docs/PHASE-3A-CONTROL-CORE.md`, "Perilaku v1") mendokumentasikan: "`TGM::fail` tidak mengkaskade child (child tetap bisa diselesaikan sendiri)".

Desain v1 saat ini (crate `tar-control`, modul `tgm`):

- `GoalState { Pending, Active, Done, Failed }`; `Done` dan `Failed` adalah terminal.
- Operasi: `create_goal`, `add_subgoal(parent, priority)`, `set_priority`, `start` (`Pending -> Active`), `set_progress` (0-100, non-terminal), `complete` (butuh semua child terminal), `fail` (dari state non-terminal), `get`, `next_ready`.
- `add_subgoal` hanya diizalkan di bawah parent yang ada dan non-terminal.
- `complete(parent)` memerlukan semua child terminal (bukan hanya non-terminal); child boleh `Done` maupun `Failed`.
- `next_ready` memilih goal non-terminal tanpa child non-terminal, urutan prioritas turun lalu `GoalId` terkecil.

Pertanyaan terbuka (F9) yang menyentuh semantik lifecycle, propagasi kegagalan, retry, cancellation, dan recovery:

1. Cascade policy: apakah kegagalan parent otomatis mempengaruhi descendant?
2. Status dan kepemilikan child saat parent gagal.
3. Retry policy: apakah goal yang `Failed` dapat di-retry?
4. Cancellation: apakah ada operasi membatalkan goal yang sedang dikerjakan?
5. Recovery: bagaimana goal yang gagal dapat dipulihkan?

Dokumen ini mengemukakan opsi dan menganalisis trade-off; keputusan akhir ditetapkan sebagai ketentuan normatif (Accepted).

## Batasan dan Prinsip yang Berlaku (v1, tidak berubah)

- Prinsip eksplisit: tidak ada transformasi tersembunyi; setiap perubahan state harus lewat operasi eksplisit.
- Prinsip hierarki: TGM mengelola lifecycle tiap goal, tetapi tidak boleh mengambil keputusan kebijakan (cascade/block) untuk goal turunannya secara diam-diam; setiap dampak harus eksplisit (opsi + aturan transisi).
- Prinsip deterministik: urutan pemilihan (`next_ready`) selalu tie-break eksplisit (prioritas turun, `GoalId` terkecil).
- Batasan kapasitas tetap (const generic, zero-heap) dan `#![forbid(unsafe_code)]` tidak berubah.
- `tar-core` dan `tar-edge-c3` tidak diubah pada irisan ini.

## Opsi yang Dipertimbangkan

### Opsi A - Cascade policy (kegagalan parent terhadap descendant)

- **A1 (Cascade):** `fail(parent)` mengembalikan descendant yang masih non-terminal menjadi `Failed`; descendant yang sudah terminal (`Done` maupun `Failed`) tetap tidak berubah (invariant terminal immutable).
- **A2 (Tidak cascade, perilaku v1):** `fail(parent)` tidak mengubah state descendant; child tetap berjalan mengikuti lifecycle sendiri.
- **A3 (Block):** `fail(parent)` membuat descendant tidak dapat start/complete (mis. state `Blocked`), tetapi state-nya tidak berubah menjadi `Failed`.

Trade-off:

| Opsi | Kelebihan | Kekurangan |
| :--- | :--- | :--- |
| A1 | Invariant sederhana; tidak ada child "orphan" di bawah parent gagal | Membatalkan pekerjaan child yang mungkin sudah berjalan; bertentangan dengan filosofi eksplisit/tidak tersembunyi |
| A2 | Perilaku minimal; cocok sistem terdistribusi (child independent) | Perlu aturan status eksplisit agar tidak ambigu |
| A3 | Mengontrol child dengan state baru | Membutuhkan state baru (`Blocked`), menyempitkan enum `GoalState`; kompleksitas |

### Opsi B - Status dan kepemilikan child saat parent gagal

- **B1 (State tetap):** child tetap dalam state sendiri (`Pending`/`Active`/`Done`/`Failed`); ini berlaku pada kombinasi A2 (direkomendasi). Jika opsi A1 dipilih, A1 mengatur state descendant (lihat tabel kombinasi).
- **B2 (State baru):** penambahan state `Blocked` yang ditetapkan melalui mutasi oleh kegagalan ancestor untuk child di bawah parent terminal `Failed` yang masih non-terminal.

Trade-off:

| Opsi | Kelebihan | Kekurangan |
| :--- | :--- | :--- |
| B1 | Tidak perlu perubahan enum state; perilaku v1 dipertahankan | Status "di bawah parent gagal" tidak terukur secara eksplisit |
| B2 | Status eksplisit terukur | Enum `GoalState` bertambah; perlu aturan transisi baru |

### Opsi C - Retry policy (goal `Failed` dapat di-retry?)

- **C1 (Tidak ada retry):** `Failed` adalah terminal; tidak ada operasi untuk mengembalikan ke `Pending`/`Active`.
- **C2 (Retry eksplisit):** ada operasi eksplisit (mis. `retry(id)` atau transisi `Failed -> Pending`) untuk memungkinkan pengulangan, dengan syarat yang ditentukan.
- **C3 (Retry otomatis):** scheduler memicu retry otomatis, belum relevan karena belum ada scheduler integrasi di Fase 3B.

Trade-off:

| Opsi | Kelebihan | Kekurangan |
| :--- | :--- | :--- |
| C1 | Sederhana; terminal immutable konsisten dengan v1 | Tidak ada jalur untuk kegagalan sementara |
| C2 | Memberi kontrol penuh; eksplisit | Perlu aturan (siapa yang memutuskan, kapan, apakah ancestor ikut) |
| C3 | Coba otomatis | Masalah timing; tidak dapat diuji tanpa scheduler |

### Opsi D - Cancellation

- **D1 (Tidak ada):** tidak ada operasi membatalkan goal `Pending`/`Active`.
- **D2 (Cancel):** operasi `cancel(id)` dengan state baru atau transisi langsung ke terminal.

Trade-off:

| Opsi | Kelebihan | Kekurangan |
| :--- | :--- | :--- |
| D1 | Scope terbatas; fase berfokus pada kegagalan | Tidak ada mekanisme hentikan yang bersih |
| D2 | Memberi kontrol; perlu state baru | Semantik baru; perlu aturan terhadap child dan recovery |

### Opsi E - Recovery

- **E1 (Tidak ada):** goal `Failed` tidak dapat dipulihkan kecuali C2 dipilih.
- **E2 (Recovery via retry):** jika C2 dipilih, recovery adalah retry dari root yang gagal; subtree ikut di-restart sesuai aturan baru.

Trade-off:

| Opsi | Kelebihan | Kekurangan |
| :--- | :--- | :--- |
| E1 | Minimal; fase berfokus pada kegagalan | Tidak ada jalur pemulihan |
| E2 | Memberi recovery end-to-end | Kompleks; interaksi dengan A, B, C harus didefinisikan bersama |

## Keputusan (Accepted)

Keputusan final (normatif):

1. **A2 - Tidak cascade (wajib):** `fail(parent)` tidak mengubah state descendant. Konsekuensi: `start(child)`, `complete(child)`, dan `next_ready` tidak bergantung pada status parent (baik parent `Pending`, `Active`, `Done`, maupun `Failed`).
2. **B1 - Status tetap (wajib):** child tetap berada dalam state masing-masing (`Pending`/`Active`/`Done`/`Failed`); operasi `start`, `complete`, dan `next_ready` pada child tidak memerlukan kondisi pada parent.
3. **C1 - Tanpa retry (wajib):** `Failed` tetap terminal; tidak ada operasi retry.
4. **D1 - Tanpa cancellation (wajib):** tidak ada operasi cancel.
5. **E1 - Tanpa recovery otomatis (wajib):** tidak ada mekanisme otomatis untuk mengembalikan goal `Failed` ke state non-terminal.

Catatan: Opsi opsional (A1, B2, C2, D2, E2) tetap pertimbangan untuk fase berikutnya; terminal immutable berlaku kecuali C2.

## Model State (State-Transition Diagram)

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Active : start()
    Active --> Done : complete()
    Pending --> Done : complete()
    Pending --> Failed : fail()
    Active --> Failed : fail()
    Done --> [*]
    Failed --> [*]
```

Transisi yang sudah ada (v1):

- `start`: `Pending -> Active` (hanya dari `Pending`).
- `complete`: dari state non-terminal (`Pending` atau `Active`) -> `Done`, dengan syarat semua child terminal.
- `fail`: dari state non-terminal (`Pending` atau `Active`) -> `Failed`.
- `Done` dan `Failed` terminal: tidak ada transisi dari terminal.

## Aturan Parent-Child (hasil diskusi)

Aturan yang berlaku untuk setiap opsi (wajib):

1. `add_subgoal(parent, priority)` mensyaratkan `parent` ada dan non-terminal.
2. `complete(id)` mensyaratkan semua child terminal (bukan hanya non-terminal).
3. `next_ready` memilih goal non-terminal tanpa child non-terminal; urutan prioritas turun lalu `GoalId` terkecil.
4. Id parent < id child (acyclic) - enforce oleh konstruksi.

Aturan tambahan yang diusulkan (bersifat proposal, bergantung pada opsi dipilih):

- Jika **A1** dipilih: `fail(parent)` mengembalikan descendant yang masih non-terminal menjadi `Failed` (secara transitif); descendant terminal (`Done` maupun `Failed`) tidak diubah.
- Jika **A3** dipilih: child dengan ancestor terminal `Failed` tidak dapat `start` maupun `complete`. Konsekuensi: child yang masih `Pending` tetap `Pending` (tidak bisa `start`); child yang sudah `Active` ketika ancestor menjadi `Failed` tetap berada di state `Active` (tidak diubah oleh `fail(parent)`) dan tidak dapat `complete`; child yang sudah terminal (`Done`/`Failed`) tetap dipertahankan.
- Jika **B2** dipilih: state `Blocked` harus didefinisikan dan aturan transisinya ditentukan; `fail(parent)` menetapkan `Blocked` pada setiap descendant non-terminal; descendant terminal (`Done` maupun `Failed`) tidak diubah.
- Jika **C2** dipilih: transisi `Failed -> Pending` harus eksplisit, hanya sekali per unit kegagalan, dan harus menentukan status subtree.
- Jika **D2** dipilih: state baru untuk cancel harus didefinisikan dan aturan terhadap child.

### Kompatibilitas Opsi

| Kombinasi | Efek pada descendant |
| :--- | :--- |
| A1 | descendant yang masih non-terminal menjadi `Failed`; descendant terminal (`Done` maupun `Failed`) tidak diubah |
| A2 + B1 (direkomendasi) | state descendant tidak berubah oleh `fail(parent)` |
| A3 | child dengan ancestor terminal `Failed` tidak dapat `start`/`complete`; status child tidak diubah oleh `fail(parent)` |
| B2 (tanpa A1/A3) | child di bawah parent terminal `Failed` memiliki state `Blocked`; descendant terminal (`Done` maupun `Failed`) tidak diubah |

## Invariants yang Harus Berlaku (kandidat)

Invariant wajib (berlaku untuk setiap opsi):

- `progress` selalu dalam `0..=100`; goal `Done` memiliki `progress == 100`.
- Tidak ada mutasi pada goal terminal, kecuali jika opsi C2 dipilih.
- `add_subgoal` tidak membuat cycle (parent id < child id).
- `next_ready` deterministik: jika ada pilihan, dipilih maksimum prioritas, lalu `GoalId` terkecil.

Invariant opsional (bergantung pada opsi dipilih):

- **A1:** jika goal `G` berubah menjadi `Failed` melalui cascade (A1), maka setiap descendant `G` yang masih non-terminal pada momen `fail()` dipanggil telah berubah menjadi `Failed`; descendant `G` yang sudah terminal (`Done` maupun `Failed`) pada momen itu tidak diubah.
- **A3:** jika ada goal `Failed`, maka child di bawah ancestor terminal `Failed` tidak boleh `start` maupun `complete`; status child tidak diubah oleh `fail(parent)`.
- **B2:** jika opsi B2 dipilih, setiap descendant di bawah parent terminal `Failed` yang masih non-terminal ditetapkan state `Blocked` melalui mutasi eksplisit oleh kegagalan ancestor; descendant terminal (`Done` maupun `Failed`) tidak diubah.
- **C2:** transisi retry hanya dari `Failed` dan hanya sekali per unit kegagalan. Satu unit kegagalan didefinisikan sebagai satu periode di mana goal berada di state `Failed`; setelah `retry`, goal harus melewati siklus `Pending -> Active -> (Done | Failed)` sebelum dapat di-retry lagi.

## Konsekuensi terhadap Komponen

### TGM

- Pada opsi A2+B1 (disarankan): tidak ada perubahan API; perilaku v1 dipertahankan. Risiko: konsistensi antar parent/child tidak terukur secara eksplisit.
- Jika opsi A1/B2/C2/D2 dipilih nanti: perlu penambahan enum state, operasi baru, dan properti uji (exhaustive) yang mencakup kombinasi kegagalan/retry/cancel.

### TMR

- Kegagalan goal tidak mengubah logika seleksi model. Namun jika opsi A1 (cascade) dipilih, model yang terikat goal gagal ikut terbebas dari selection; ini perlu diverifikasi lewat property `prop_model_selection_deterministic` pasca-perubahan.

### Scheduler (kerja terkait)

- `next_ready` tidak berubah pada A2+B1; pada opsi cascade/block/retry, urutan readiness dapat berubah dan harus didefinisikan (tie-break tetap eksplisit).

## Risiko dan Kriteria Evaluasi

Risiko utama: keputusan A1 vs A2 mempengaruhi keandalan sistem terdistribusi dan konsistensi hierarki. Kriteria untuk mengunci keputusan (setelah review bersama):

1. Semua invariant wajib lulus pada eksperimen (unit + properti exhaustive) untuk setiap opsi yang dipertimbangkan.
2. Perilaku yang dipilih didokumentasikan di `PHASE-3A-CONTROL-CORE.md` (perilaku v1 yang perlu diketahui) dan evidence record di `ecosystem`.
3. Judge independen (Qwen4) menjalankan verifikasi ulang setelah implementasi.

## Referensi

- `ecosystem/docs/PHASE-3A-CONTROL-CORE.md` (desain v1 TGM)
- `ecosystem/docs/DESIGN-DECISIONS.md` (indeks ADR)
- Temuan judge round 1, F9 (`.100x/review/findings.md`)
