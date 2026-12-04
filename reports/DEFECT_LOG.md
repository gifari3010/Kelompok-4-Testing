# DEFECT LOG - QATIARENT

| ID | Judul | Severity | Priority | Bukti | Rekomendasi |
|---|---|---|---|---|---|
| D-01 | Header keamanan penting belum diterapkan (HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy tidak ada; CSP hanya `upgrade-insecure-requests`) | Medium | Medium | Inspeksi header respons beranda, 21 Nov 2026 | Tambahkan header tersebut di level server (LiteSpeed) / aplikasi, lalu uji ulang dengan securityheaders.com |
| D-02 | Konten produk tidak ada pada HTML awal (bergantung penuh pada rendering JavaScript) | Low | Low | HTML awal: 0 form, 0 input, 0 img produk; konten muncul setelah JS jalan | Pertimbangkan server-side rendering / pre-render untuk SEO dan ketahanan bila JS gagal |
| D-03 | Kota tidak valid hanya menghasilkan daftar kosong generik tanpa penjelasan ke pengguna | Low | Low | `city=KOTA_TIDAK_ADA_123` tidak dinormalisasi; halaman menampilkan "No products available at the moment." (0 produk) tanpa keterangan bahwa kota tidak ditemukan (verifikasi live 1 & 3 Des 2026) | Tampilkan pesan spesifik "kota tidak ditemukan" agar pengguna tahu penyebab daftar kosong, bukan sekadar daftar produk kosong generik |
| D-04 | Durasi sewa di luar pilihan (0 dan 999 hari) diterima apa adanya tanpa validasi/normalisasi | Low | Low | `duration=999` diterima, tanggal kembali 28 Agu 2029 (verifikasi 1 Des) / 30 Agu 2029 (verifikasi 3 Des); `duration=0` diterima, tanggal kembali = tanggal pakai (kasus BB-05) | Validasi durasi di sisi server sesuai pilihan yang tersedia (1-3 hari); tolak atau normalisasi nilai di luar rentang dan tampilkan pesan ke pengguna |
| D-05 | Tanggal pemakaian yang sudah lampau tetap diterima tanpa validasi atau peringatan | Low | Low | `useByDate=03-12-2026` (kemarin) diterima apa adanya pada 04-12-2026; halaman menampilkan produk dengan tanggal kirim 01-12-2026 yang juga lampau, tanpa pesan apa pun (kasus BB-07) | Validasi tanggal pemakaian di sisi server: tolak tanggal sebelum hari ini atau tampilkan peringatan dan arahkan ke tanggal valid terdekat |

Defect dicatat mengikuti proses pada ISO/IEC/IEEE 29119: ditemukan saat eksekusi uji, dibuktikan, diberi severity/priority, dan disertai rekomendasi. Perbaikan berada di tangan pemilik aplikasi (pihak ketiga); kelompok hanya melaporkan.
- ### Bukti Screenshot Defect
![Defect Parameter Negatif](04_defect_parameter.png)
![Defect Header dan JS](05_defect_header_js.png)
