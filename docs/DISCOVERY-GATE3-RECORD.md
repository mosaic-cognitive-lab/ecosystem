# Rekam Preservasi — Keputusan Gate 3 (Paket Discovery TRS/TWM/TRM/TCK)

**Jenis dokumen:** preservation record — **bukan** ADR, **bukan** penerimaan paket discovery, **bukan** otorisasi implementasi.
**Tanggal pencatatan/audit:** 2026-12-22.
**Tujuan:** mengawetkan keputusan owner Gate 3 agar tetap dapat diaudit dari `main` **tanpa** me-merge PR #5 dan tanpa mengubah status paket discovery.

## 1. Sumber dan status paket

- Keputusan Gate 3 berada **hanya** pada branch discovery yang belum di-merge: `origin/discovery/trs-twm-trm-tck-package`, head `2be075d1c0d37ba6a9fc95249d093592caa5412a` (`docs: record Gate 3 owner decisions on discovery package`).
- Dokumen sumber: `docs/discovery/GATE-3-DECISION.md` pada branch tersebut. Dokumen itu sendiri mencatat "head at decision `8744352f78c200891491c646459aa4bc3e1f2a71`" (head paket saat keputusan dicatat); head branch saat ini adalah `2be075d1...`, yaitu commit pencatatan keputusan.
- **PR #5 berstatus OPEN dan tidak di-merge.** Gate 3 / owner secara eksplisit meminta agar PR #5 tidak di-merge ke `main`.
- Paket discovery tetap **Proposed / branch-only**. Rekam ini adalah **preservasi**, bukan penerimaan: ia tidak mengubah status paket menjadi Accepted, tidak mengotorisasi merge PR #5, dan tidak menjadikan dokumen discovery di branch sebagai dokumen normatif di `main`.
- Tautan: [PR #5](https://github.com/mosaic-cognitive-lab/ecosystem/pull/5) · [GATE-3-DECISION.md @ `2be075d1`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/2be075d1c0d37ba6a9fc95249d093592caa5412a/docs/discovery/GATE-3-DECISION.md)

## 2. Status Gate 2 — apa yang sebenarnya terjadi

- Status yang dilaporkan owner: **READY FOR GATE 3** (2026-12-21).
- Bentuk artifact review: **COMMENTED oleh owner**, **bukan APPROVED oleh bot/reviewer otomatis**. Tidak ada review bot berstatus APPROVED yang dapat dipakai sebagai dasar klaim Gate 2 lolos.
- Catatan disiplin bukti dari dokumen sumber: pada saat pencatatan, artifact review GitHub yang terlihat di PR #5 adalah review **BLOCKED** pukul 05:08Z pada head sebelumnya; tidak ditemukan artifact "READY" yang lebih baru melalui PR review API. Rekam ini menyimpan pernyataan owner sebagaimana adanya dan **tidak** mengklaim artifact independen yang tidak teramati.

## 3. Empat keputusan Gate 3 (substansi, verbatim-in-substance)

| ID | Pertanyaan | Keputusan owner | Konsekuensi |
|---|---|---|---|
| G3-01 | TAR-centered modular runtime (Alternatif B) sebagai fondasi? | **Accepted** | B adalah fondasi konseptual. TCK/TGM/TMR/ControlPlane tetap di TAR; keputusan ini sendiri tidak mengotorisasi kode maupun perubahan ADR. |
| G3-02 | Hierarchical edge/gateway cognition (Alternatif C) sebagai arah pengembangan? | **Accepted as direction** | C adalah arah pengembangan. Perilaku offline/degraded tetap `[HYP]` (D5a H1–H5) sampai diukur; tidak ada klaim degradasi terdistribusi terverifikasi. |
| G3-03 | TWM dan TRM tetap capability/service sampai ada bukti penempatan lebih kuat? | **Accepted** | TWM/TRM bukan subsystem; tidak ada crate/module baru yang disetujui. Tinjau ulang hanya dengan bukti baru dan keputusan terpisah. |
| G3-04 | Tujuh kandidat ADR (D7) masuk tahap keputusan berikutnya? | **Accepted — separate process** | ADR-C01..C07 diproses terpisah, satu per satu. Tidak ada yang Accepted sebelum keputusan owner masing-masing. |

## 4. Yang TIDAK diotorisasi oleh Gate 3

- Tidak ada perubahan `ROADMAP.md`, tidak ada fase/milestone baru.
- Tidak ada perubahan kode produksi, API, dependency, firmware, atau protokol.
- Tidak ada edit pada ADR Accepted (ADR-011…ADR-021) maupun entri Accepted di `DESIGN-DECISIONS.md`. (Catatan 2026-12-22: PR #10 mempublikasikan ADR-021 ke `main` melalui alur terpisah; itu **bukan** otorisasi yang berasal dari Gate 3.)
- Tidak ada klaim bahwa item `[HYP]` di D5a telah menjadi fakta.
- Tidak ada merge PR #5 ke `main`.

## 5. Hubungan dengan ADR Accepted di `main`

- ADR-021 (A2+B1+C1+D1+E1), ADR-022 (Opsi A+C), dan ADR-023 (Opsi D) adalah ADR Accepted tersendiri di `main`; statusnya **tidak berubah** karena rekam ini.
- Rekam ini hanya mengawetkan keputusan Gate 3 yang masih berada di branch discovery. Ia tidak mengubah isi/keputusan ADR mana pun, tidak menjadikan paket discovery Accepted, dan tidak menambah roadmap atau milestone.

## 6. Pelabelan artifact bukti — ditangani terpisah

Pelabelan artifact yang **tersupersede** di repo saudara `tar-runtime` ditangani oleh agen lain. Rekam ini **tidak menyentuh, menghapus, atau menulis ulang** file mana pun di `tar-runtime`. Dari audit 2026-12-22, artifact yang diketahui tersupersede:

- `crates/tar-edge-c3/evidence/edge-trace-full.txt`
- `crates/tar-edge-c3/evidence/edge-phase3b-riscv-c3-uart.txt`

keduanya tersupersede oleh:

- `crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-com3.txt`
- `crates/tar-edge-c3/evidence/edge-phase3b-hw-c3-wake-uart.txt`

File lama dipertahankan sebagai jejak historis; penentuan label final dan narasi bukti menjadi tanggung jawab alur pelabelan terpisah di `tar-runtime`.

## 7. Referensi

- [Gate 3 Decision @ `2be075d1`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/2be075d1c0d37ba6a9fc95249d093592caa5412a/docs/discovery/GATE-3-DECISION.md) (branch discovery, belum di-merge)
- [PR #5 — OPEN, jangan di-merge](https://github.com/mosaic-cognitive-lab/ecosystem/pull/5)
- [ADR-021 @ `main`](https://github.com/mosaic-cognitive-lab/ecosystem/blob/12957039bedae46ead9705c2bf60fee771476451/docs/ADR-021-goal-failure-and-recovery.md)
- [ADR-022 @ `main`](ADR-022-tck-control-plane.md)
- [ADR-023 @ `main`](ADR-023-coordination-topology.md)
