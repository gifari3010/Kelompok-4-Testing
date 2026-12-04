# LAPORAN EKSEKUSI PENGUJIAN MANUAL

**Target:** https://qatiarent.com/ | **Tanggal eksekusi:** 21 November 2026
**Penguji:** Kelompok 4 (dibantu eksekusi teknis terverifikasi dari lingkungan uji kelompok)
**Metode:** Black box (EP, BVA, decision table) dan grey box - lihat `docs/03` dan `docs/04`. White box tidak dilakukan (tidak ada akses kode sumber).

> **Catatan revisi 27 November 2026:** Kasus yang pada eksekusi 21 November sempat dilabeli "white box sisi klien" (WB-01 s.d. WB-05) direklasifikasi menjadi grey box **GB-06 s.d. GB-10**, karena white box mensyaratkan akses kode sumber yang tidak dimiliki kelompok. Hasil eksekusi dan status setiap kasus **tidak berubah** — yang berubah hanya klasifikasi metodenya.

> Kejujuran hasil: tabel ini hanya memuat kasus yang benar-benar dieksekusi dan teramati hasilnya pada tanggal di atas. Kasus yang memerlukan interaksi visual lanjutan di UI ditandai sebagai "Sebagian" dan wajib dilengkapi tangkapan layar oleh penguji saat sesi manual di browser.

| ID | Kasus | Hasil Aktual Teramati | Status |
|---|---|---|---|
| BB-01 | Buka beranda tanpa parameter | Dialihkan ke URL berparameter default: `?useByDate=23-11-2026&duration=1&city=1&shippingType=Next%20day`; daftar produk tampil ("Showing 1 to 24 of 230 results") | PASS |
| BB-02 | Kota tersedia (city=1 / area Bandung) | Halaman menampilkan produk dengan keterangan pengiriman dari area Bandung | PASS |
| BB-03 | Kota tidak valid | Status 200, parameter TIDAK dinormalisasi (tetap city=KOTA_TIDAK_ADA_123); halaman menampilkan 0 produk ("No products available at the moment."), tanpa error — hasil kosong yang wajar (verifikasi live 1 & 3 Des 2026) | PASS |
| BB-05 | Durasi ekstrem / di luar pilihan | Parameter TIDAK dinormalisasi: duration=999 diterima apa adanya (tanggal kembali 28 Agu 2029 pada verifikasi 1 Des / 30 Agu 2029 pada verifikasi 3 Des, banyak produk OUT OF STOCK) dan duration=0 juga diterima (tanggal kembali = tanggal pakai); tidak ada error 5xx, tetapi durasi di luar pilihan seharusnya ditolak/dinormalisasi (verifikasi live 1 & 3 Des 2026) | FAIL -> Defect D-04 |
| BB-11 | Daftar produk & kelengkapan label | 24 produk halaman pertama tampil lengkap: nama, brand, harga "Rp .../1-3 days", kategori, ukuran Fit | PASS |
| BB-13 | URL tidak ada | HTTP 404 | PASS |
| BB-14 | Akses HTTP | HTTP 301 ke HTTPS | PASS |
| BB-15 | Injeksi script via parameter | Status 200; string `<script>alert(1)</script>` tidak terefleksi mentah pada respons | PASS |
| BB-16 | Parameter 2000 karakter | Status 200; dinormalisasi ke default; tanpa 5xx | PASS |
| BB-04 | Durasi sewa minimum (duration=1) lewat UI/dialog Cek Jadwal | Dialog Cek Jadwal: tanggal pakai 03-12-2026, durasi 1 hari, tanggal kembali 04-12-2026; harga tampil per paket 1-3 hari (mis. Sylvie Dress Rp 290.000) — bukti SS_BB04_Durasi_1.png | PASS |
| BB-06 s.d. BB-10 | BVA tanggal dan decision table kombinasi filter lewat UI | Panel filter sudah terdokumentasi (bukti SS_Filter_UI.png), tetapi eksekusi per skenario (tanggal hari ini/kemarin/H+365 dan kombinasi filter lengkap/tidak lengkap) belum dieksekusi satu per satu secara visual | SEBAGIAN - lengkapi saat sesi manual kelompok |
| BB-12 | Pagination daftar produk | Halaman 2 tampil, indikator "Showing 25 to 48 of 230 results" konsisten — bukti SS_BB12_Pagination_Hal2.png | PASS |
| GB-06 | Header keamanan | CSP hanya `upgrade-insecure-requests`; HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy **tidak ada** | FAIL -> Defect D-01 |
| GB-07 | Struktur HTML awal | HTML awal tidak memuat form/input/img produk (0 ditemukan); konten dirender sisi klien (JavaScript) | CATATAN -> Defect D-02 (dampak SEO/aksesibilitas) |
| GB-08 | robots.txt | 200, ukuran 67 byte | PASS |
| GB-09 | sitemap.xml | 200, ukuran 545 byte | PASS |
| GB-10 | Pola redirect beranda | Konsisten: tanggal pemakaian terisi H+2 dari tanggal akses | PASS |
| GB-01 s.d. GB-04 | Manipulasi parameter (grey box) | Semua dinormalisasi ke default tanpa error 5xx; tidak ada refleksi script | PASS |
| GB-05 | Konsistensi harga daftar vs detail | Harga konsisten: Sylvie Dress Rp 290.000 pada daftar produk sama dengan pada halaman detail produk (verifikasi visual 1 Des 2026) | PASS |

**Ringkasan:** 15 PASS, 2 FAIL, 1 catatan, 1 kelompok kasus SEBAGIAN (BB-06 s.d. BB-10, perlu eksekusi visual per skenario). Diperbarui 4 Desember 2026 berdasarkan verifikasi live 1 & 3 Desember 2026.
**Lingkungan:** Server terdeteksi LiteSpeed; waktu respons beranda ±0,9-1,2 detik dan ukuran HTML ±131,8 KB dari lingkungan uji pada 21 Nov 2026.


![Fitur Cek Jadwal](01_Fitur_cek_jadwal.png)
![Daftar Produk](02_Detail_Produk.png)
![Detail Produk](03_Detail_Produk.png)

## Bukti Screenshot Verifikasi — 1 Desember 2026

**BB-01/BB-02 Beranda**

![BB-01/BB-02 Beranda](bukti-screenshot/SS_Beranda_Qatiarent.png)

**GB-05 Detail produk (konsistensi harga)**

![GB-05 Detail produk (konsistensi harga)](bukti-screenshot/SS_Detail_Produk_SylvieDress-01.png)

**BB-13 Halaman 404**

![BB-13 Halaman 404](bukti-screenshot/SS_Halaman_404-1.png)

**BB-03 Kota tidak valid**

![BB-03 Kota tidak valid](bukti-screenshot/SS_BB03_Kota_Tidak_Valid.png)

**BB-04 Durasi 1 hari**

![BB-04 Durasi 1 hari](bukti-screenshot/SS_BB04_Durasi_1.png)

**BB-05 Durasi 999**

![BB-05 Durasi 999](bukti-screenshot/SS_BB05_Durasi_999.png)

**BB-12 Pagination halaman 2**

![BB-12 Pagination halaman 2](bukti-screenshot/SS_BB12_Pagination_Hal2.png)

**BB-06 s.d. BB-10 Panel filter**

![BB-06 s.d. BB-10 Panel filter](bukti-screenshot/SS_Filter_UI.png)

**BB-14 HTTP ke HTTPS**

![BB-14 HTTP ke HTTPS](bukti-screenshot/SS_BB14_HTTP_ke_HTTPS.png)

**BB-15 Injeksi script**

![BB-15 Injeksi script](bukti-screenshot/SS_BB15_Injeksi_Script.png)

**BB-16 Parameter 2000 karakter**

![BB-16 Parameter 2000 karakter](bukti-screenshot/SS_BB16_Param_2000_Karakter.png)

**GB-08 robots.txt**

![GB-08 robots.txt](bukti-screenshot/SS_GB08_Robots.png)

**GB-09 sitemap.xml**

![GB-09 sitemap.xml](bukti-screenshot/SS_GB09_Sitemap.png)

**GB-06 Header keamanan (terminal)**

![GB-06 Header keamanan (terminal)](bukti-screenshot/Bukti_GB06_Header_Keamanan.png)

**GB-07 HTML awal (terminal)**

![GB-07 HTML awal (terminal)](bukti-screenshot/Bukti_GB07_HTML_Awal.png)

**GB-10 Redirect (terminal)**

![GB-10 Redirect (terminal)](bukti-screenshot/Bukti_GB10_Redirect.png)

**GB-01 s.d. GB-04 Manipulasi parameter (terminal)**

![GB-01 s.d. GB-04 Manipulasi parameter (terminal)](bukti-screenshot/Bukti_GB01-04_Manipulasi_Parameter.png)

### Catatan Verifikasi Ulang — 1 Desember 2026

Hasil verifikasi live 1 Desember 2026 untuk BB-03 dan BB-05 berbeda dari catatan eksekusi 21 November 2026 di tabel di atas. BB-03: city=KOTA_TIDAK_ADA_123 tidak dinormalisasi ke city=1, halaman menampilkan "No products available at the moment." (0 produk) — terkait Defect D-03. BB-05: duration=999 diterima apa adanya (tanggal kembali 28 Agustus 2029). Tabel di atas TIDAK diubah; keputusan tim mengenai hasil resmi masih pending. Hasil GB lain konsisten dengan catatan 21 November 2026.


### Verifikasi Ulang Kedua — 3 Desember 2026

Pengujian ulang live pada 3 Desember 2026 (±12:35 WIB) untuk BB-03 dan BB-05 memberikan hasil yang sama dengan verifikasi ulang 1 Desember 2026:

- BB-03 (`city=KOTA_TIDAK_ADA_123`): parameter tidak dinormalisasi; halaman menampilkan 0 produk ("No products available at the moment."), tanpa error. Bukti: `reports/bukti-screenshot/SS_BB03_Kota_Tidak_Valid_3Des.png`
- BB-05 (`duration=999`): diterima apa adanya, tidak dinormalisasi; tanggal pengembalian 30 Agustus 2029 (999 hari dari tanggal pakai 05-12-2026). Bukti: `reports/bukti-screenshot/SS_BB05_Durasi_999_3Des.png`
- BB-05 varian (`duration=0`): diterima apa adanya; tanggal pengembalian sama dengan tanggal pakai (05-12-2026). Bukti: `reports/bukti-screenshot/SS_BB05_Durasi_0_3Des.png`

Tabel hasil resmi di atas tidak diubah. Keputusan tim mengenai hasil resmi BB-03 dan BB-05 masih menunggu.

## Keputusan dan Pembaruan Hasil Resmi — 4 Desember 2026

Berdasarkan keputusan kelompok pada 4 Desember 2026, hasil verifikasi live 1 & 3 Desember 2026 ditetapkan sebagai hasil resmi dan tabel di atas telah diperbarui: BB-03 tetap PASS dengan deskripsi hasil aktual dikoreksi (parameter tidak dinormalisasi, hasil kosong 0 produk tanpa error); BB-05 berubah menjadi FAIL dan dicatat sebagai Defect D-04 (durasi 0 dan 999 diterima apa adanya tanpa penolakan/normalisasi). Kasus BB-04, BB-12, dan GB-05 yang sebelumnya SEBAGIAN kini PASS berdasarkan bukti screenshot yang sudah ter-commit. Kelompok kasus BB-06 s.d. BB-10 tetap SEBAGIAN. Catatan verifikasi ulang 1 & 3 Desember di atas dipertahankan sebagai riwayat pengujian.
