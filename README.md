# Analisis Pengujian Sistem Website Qatiarent

**Kelompok 4** — Mata Kuliah **Testing & Quality Assurance**
Kelas: **07TPLE004**
Dosen Pengampu: **ASEP ERLAN MAULANA, S.Kom., M.Kom.**
Program Studi Teknik Informatika, Universitas Pamulang

**Anggota Kelompok 4:**
- Gifari Arliansyah — Test Lead / perencana pengujian
- Kaka Aditya Akbar Nur — Manual Tester
- Haikal Ammanu — Automation & CI
- Rafi Hibban Hafizh — Wawancara QA & kajian jurnal

- **Target:** https://qatiarent.com/
- **Standar:** ISO/IEC/IEEE 29119-1:2022, ISO/IEC 25010:2023, ISO/IEC 25040:2024, ISO/IEC/IEEE 29119-5:2024
- **Laporan utama:** [`LAPORAN_LENGKAP_PENGUJIAN.md`](LAPORAN_LENGKAP_PENGUJIAN.md)

## Yang Sudah Dilakukan

- Test Plan & perancangan kasus uji **black box** (EP, BVA, decision table)
- Kasus uji **grey box** GB-01 s.d. GB-10 — white box tidak dilakukan karena tidak ada akses kode sumber
- Eksekusi manual selesai: **19 PASS, 3 FAIL, 1 catatan, 0 SEBAGIAN**, dengan bukti screenshot semua kasus
- **Otomasi** HTTP (pytest): **5/5 PASS**
- Pencatatan defect **D-01 s.d. D-05** beserta rekomendasi perbaikan
- Laporan lengkap pengujian v1.3 (Markdown di repo ini; versi Word disimpan offline)

## Yang Belum Dilakukan

- Wawancara QA profesional (pengalaman ≥3 tahun) — batas 11 Desember 2026
- Otomasi UI Playwright dari jaringan non-proxy

## Struktur Repo

| Path | Isi |
|---|---|
| `docs/01_TEST_PLAN_ISO_29119.md` | Rencana pengujian |
| `docs/02_TIMELINE.md` | Jadwal pengerjaan |
| `docs/03_TEST_CASES_BLACK_BOX.md` | Kasus uji black box (EP, BVA, decision table) |
| `docs/04_TEST_CASES_GREY_BOX.md` | Kasus uji grey box (termasuk inspeksi artefak teknis publik) + evaluasi ulang metode: white box tidak dilakukan karena tidak ada akses kode sumber |
| `docs/05_METRIK_KUALITAS_ISO_25010.md` | Metrik & evaluasi kualitas ISO 25010:2023 |
| `docs/06_LANDASAN_METODE.md` | Standar 2022-2026, alasan metode, referensi jurnal (internasional & SINTA 1-3) |
| `docs/07_PEDOMAN_WAWANCARA.md` | Pedoman & pertanyaan wawancara QA profesional |
| `reports/BUKTI_PEMILIHAN_APLIKASI.md` | Bukti kriteria pemilihan aplikasi |
| `reports/MANUAL_TEST_EXECUTION_REPORT.md` | Hasil eksekusi pengujian manual |
| `reports/AUTOMATED_TEST_REPORT.md` | Hasil eksekusi pengujian otomatis |
| `reports/DEFECT_LOG.md` | Daftar defect & rekomendasi |
| `reports/WAWANCARA_QA_PROFESIONAL.md` | Hasil wawancara QA (template - terisi setelah wawancara dilaksanakan) |
| `reports/bukti-screenshot/` | Screenshot bukti eksekusi semua kasus |
| `tests/` | Script tes otomatis (Playwright + requests, pytest) |
| `LAPORAN_LENGKAP_PENGUJIAN.md` | Laporan akhir lengkap + checklist ketentuan tugas |
