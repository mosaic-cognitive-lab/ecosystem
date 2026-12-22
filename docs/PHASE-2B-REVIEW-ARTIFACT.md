# Phase 2B — Retained Review Artifact

**Status artefak:** dipertahankan sebagai catatan penilaian, **bukan** penerimaan/governance closure.
**Tanggal:** 2026-12-22 (post-merge verification terhadap `main` ecosystem `b273fb5e8aaf03a6696af079701b7e3d0a23e226` dan `main` tar-runtime `2393ab5fc23979a33af7115e3165a2c81143e20d`).
**Hubungan:** melengkapi [REVIEW-PHASE-2B.md](REVIEW-PHASE-2B.md) (self-review, UNREVIEWED) dan [INDEPENDENT-REVIEW-PLAN-PHASE2B.md](INDEPENDENT-REVIEW-PLAN-PHASE2B.md) (usulan, belum dijalankan).

## Dua status yang sengaja dipisah

| Status | Nilai | Arti |
|---|---|---|
| **Technical / Evidence Assessment** | **READY WITH MINOR FINDINGS** | Bukti teknis Fase 2B (Rust host/target, property, emulator, board COM3, TNR/TNM determinism) memadai untuk dipakai sebagai dasar pekerjaan lanjutan. Dua minor finding tercatat di bawah. Ini **bukan** independent review dan **bukan** penerimaan hasil. |
| **Governance Review Status** | **UNREVIEWED — independent governance closure pending** | Tidak ada model/judge kedua yang menjalankan review Fase 2B; `100x review-call --json` tetap `via: none`, `configured: false`. Verifikasi P0–P2 dan review PASS atas PR #12/#13/#14/#3 adalah penilaian paket dokumentasi, bukan penutupan governance Fase 2B. |

**Prinsip yang dijaga:** evidence dapat diterima secara teknis tanpa diam-diam memberikan governance closure. Status **tidak** diubah menjadi ACCEPTED/CLOSED. Sejarah evidence tidak ditulis ulang.

## Dasar teknis (terikat SHA)

- `tar-runtime@2393ab5`: label evidence tiers & rantai supersession; artefak asli dipertahankan (+116/−0 pada body); 70 tes workspace source-level; tidak ada kode produksi yang berubah di PR #3.
- `ecosystem@b273fb5`: ADR-021/022/023 Accepted & terindeks; `TEST-COUNT-PROVENANCE.md` (61/67/70 per revisi); EBR provenance rules; `PHASE-3C-CLOSURE.md` §8.
- `experiments@f0018d7`: TNR/TNM reference models, 30 tes dideklarasikan, `results.json` committed & deterministik menurut tes.
- Review PASS pada PR #12/#13/#14/#3 adalah COMMENT review pada head yang sesuai; bukan APPROVED, bukan otorisasi implementasi.

## Backlog — dua Minor Finding (dokumentasi)

| ID | Finding | Bukti | Dampak | Tindakan backlog | Status |
|---|---|---|---|---|---|
| **MF-2B-01** | Smoke test runner `test_run_all_contains_expected_sections` memakai seed `(0, 1)`, sedangkan `DEFAULT_SEEDS` runner = `0..4` | `experiments@f0018d7:tnr_tnm/tests/test_experiments.py` (`run_all((0, 1), "all")`, `seeds == [0, 1]`); `experiments@f0018d7:tnr_tnm/run_experiments.py:25` (`DEFAULT_SEEDS = (0, 1, 2, 3, 4)`). Ini **bukan** property-suite: dua properti Python (`tnr-gate-invariant`, `tnm-decay-transition`) telah `retire` dari ledger aktif (`tar-runtime/verify/history.tsv`, status `retired`, bukti mutasi 1/1 pada `e91002b`); validasi aktif = 30 unittest | Cakupan smoke test lebih sempit dari default eksperimen; bukan kegagalan tes dan bukan celah seed properti ledger | Perluas seed smoke test ke `0..4` atau nyatakan eksplisit sebagai smoke test terbatas; selaraskan narasi F4 di `REVIEW-PHASE-2B.md` pada kesempatan terpisah | **Backlog, belum dijadwalkan — direklasifikasi dari "property suite" ke "runner smoke test"** |
| **MF-2B-02** | Uji determinisme mencakup `results.json`, bukan `results.md` | `test_repeated_runs_match_committed_results` membandingkan `results.json`; `test_cli_writes_deterministic_json_and_markdown` hanya membandingkan byte `out.json` dua kali dan memeriksa `results.md` mengandung judul; `test_render_markdown_has_tables_and_scope` hanya struktur/tabel | Klarifikasi `results.json` normatif dan `results.md` turunan render **tidak cukup** untuk menutup finding: belum ada uji byte-equality `results.md` terhadap hasil committed | Tetap **backlog terbuka**: tambah uji determinisme byte-level untuk `results.md` atau buktikan ia sepenuhnya diturunkan dari `results.json` dalam satu run | **Backlog, belum dijadwalkan — tidak ditutup oleh klarifikasi** |

Keduanya adalah **pekerjaan dokumentasi/ujian di masa depan**, bukan alasan untuk membuka ulang implementasi Phase 2B.

## Yang tidak dilakukan

- Tidak mengubah status menjadi ACCEPTED/CLOSED.
- Tidak menjalankan independent review atau mengisi model/judge.
- Tidak mengubah kode produksi, API, firmware, dependency, roadmap, milestone, atau ADR yang diterima.
- Tidak menulis ulang evidence lama; artefak superseded tetap diberi label, bukan dihapus.
