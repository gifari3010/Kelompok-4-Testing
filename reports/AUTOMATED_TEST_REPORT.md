# LAPORAN PENGUJIAN OTOMATIS

**Tanggal eksekusi:** 21 November 2026 (HTTP) dan 6 Desember 2026 (Playwright) | **Target:** https://qatiarent.com/
**Script:** `tests/test_qatiarent_http.py` (pytest + requests, gaya pengujian API/Postman) dan `tests/test_qatiarent_playwright.py` (pytest + Playwright, pengujian UI end-to-end)

## Hasil Eksekusi HTTP (pytest + requests): 5/5 PASS

| ID | Kasus | Hasil |
| --- | --- | --- |
| TC-HT-01 | Beranda mengembalikan 200 dan memuat judul "Qatia" | PASS |
| TC-HT-02 | HTTP dialihkan 301/302/308 ke HTTPS | PASS |
| TC-HT-03 | URL tidak dikenal mengembalikan 404 | PASS |
| TC-HT-04 | robots.txt dan sitemap.xml tersedia (200) | PASS |
| TC-HT-05 | Parameter invalid / injeksi script / 2000 karakter: tidak ada 5xx dan script tidak terefleksi mentah | PASS |

Output pytest: `5 passed` untuk suite HTTP.

## Hasil Eksekusi Playwright (pytest + Playwright): 5 PASS, 1 SKIP

**Tanggal:** 6 Desember 2026 | **Lingkungan:** laptop penguji (Windows, Python 3.13.14, pytest 9.2.0, Playwright 1.65.3, Chromium), jaringan tanpa proxy pembatas | **Penguji:** Kaka Aditya

| ID | Kasus | Hasil |
| --- | --- | --- |
| TC-OT-01 | Halaman utama termuat (HTTP 200) dan menampilkan produk | PASS |
| TC-OT-02 | Kombinasi parameter filter (city, duration, shippingType, useByDate) diterima | PASS |
| TC-OT-03 | Nilai kota tidak valid tidak menimbulkan error 5xx | PASS |
| TC-OT-04 | Klik produk pertama membuka halaman detail yang memuat harga | SKIP |
| TC-OT-05 | URL yang tidak ada mengembalikan HTTP 404 | PASS |
| TC-OT-06 | Halaman utama termuat pada viewport mobile (375x667) | PASS |

Output pytest run final: `5 passed, 1 skipped in 13.17s`. Bukti output: `reports/hasil-playwright.txt`.

### Riwayat eksekusi (transparan)

- **21 November 2026:** suite Playwright belum dapat dijalankan dari lingkungan uji berbasis cloud yang dipakai kelompok, karena browser gagal membuka situs akibat keterbatasan proxy jaringan lingkungan tersebut (`ERR_TUNNEL_CONNECTION_FAILED`) — bukan kegagalan situs target.
- **Run 1 (6 Desember 2026, script awal):** 3 failed, 2 passed, 1 skipped. Ketiga kegagalan adalah *false failure*: script membaca teks halaman segera setelah `domcontentloaded`, padahal konten Qatiarent dirender oleh JavaScript sehingga teks terbaca kosong — konsisten dengan temuan GB-07/defect D-02 (HTML awal kosong, konten bergantung penuh pada JS). Bukti: `reports/hasil-playwright-run1.txt`.
- **Perbaikan script:** ditambahkan fungsi `tunggu_render()` yang menunggu teks halaman terisi sebelum dibaca (commit `175ac06` "Perbaiki script Playwright tunggu render").
- **Run 2 (6 Desember 2026, script perbaikan):** 5 passed, 1 skipped — hasil resmi suite Playwright.

### Catatan TC-OT-04 (SKIP)

Kasus detail produk di-skip oleh script karena tautan produk dengan pola `a[href*='product']` tidak ditemukan pada struktur DOM halaman saat eksekusi (kartu produk bukan elemen tautan anchor dengan pola href tersebut). Ini bukan kegagalan fungsi: halaman detail produk terverifikasi dapat dibuka pada pengujian manual black box, dengan bukti screenshot `reports/bukti-screenshot/SS_Detail_Produk_SylvieDress-01.png`.

## Cara Menjalankan Ulang

```
pip install pytest requests playwright
playwright install chromium
pytest tests/ -v
```