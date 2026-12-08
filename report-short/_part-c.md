# IMPLEMENTASI DAN PENGUJIAN

## Implementasi dan Alur

SmartGuest Complaint adalah aplikasi web Next.js dengan halaman tamu tanpa akun melalui QR kamar dan formulir petugas. Kedua jalur menulis ke satu basis data SQLite lokal. Kategori dan departemen diisi layanan model bahasa melalui JSON terstruktur [@google2026], sedangkan bot Telegram mengirim notifikasi ke topik departemen.

![Dasbor ringkasan keluhan petugas](gambar/app-dasbor.jpg){width=9cm}

Alur dimulai saat tamu memindai QR, mengisi nomor kamar dan uraian, lalu mengirim tanpa akun. Keluhan dikirim ke model untuk memilih satu dari lima kategori. Petugas menerima atau mengoreksi rekomendasi, lalu memindahkan status ke Diproses dan Selesai; kegagalan model mengarahkan keluhan ke Perlu Ditinjau.

![Notifikasi otomatis pada topik Engineering](gambar/tg-engineering.jpg){width=6.5cm}

## Hasil Pengujian dan Evaluasi

Pengujian black box memakai build produksi dan basis data terpisah.

: Skenario black box

| Skenario | Hasil | Status |
|---|---|---|
| Login kredensial benar | Dasbor terbuka | Lulus |
| Kirim keluhan valid | Tersimpan, status Baru | Lulus |
| Uraian kosong | Ditolak dengan pesan | Lulus |
| AI tanpa kunci | Perlu Ditinjau | Lulus |
| Lompat status ke Selesai | Ditolak | Lulus |
| Koreksi tanpa alasan | Ditolak, kategori tetap | Lulus |

30/30 skenario lulus. Evaluasi memakai 100 keluhan sintetis, 20 per kategori. Akurasi 89,00%, macro-F1 0,8889, abstain 3,75%, dan p50 888 ms.

: Confusion matrix klasifikasi

| Aktual \ Prediksi | kebersihan | teknisi | fnb | resepsionis | perlu_ditinjau |
|---|---|---:|---:|---:|---:|
| kebersihan | 19 | 0 | 0 | 0 | 1 |
| teknisi | 0 | 20 | 0 | 0 | 0 |
| fnb | 1 | 0 | 18 | 0 | 1 |
| resepsionis | 0 | 2 | 1 | 16 | 1 |
| perlu_ditinjau | 0 | 1 | 0 | 3 | 16 |

Sebelas keluhan salah: tujuh pada 24 keluhan ambigu, empat sisanya berlabel Perlu Ditinjau. Verifikasi petugas tetap diperlukan pada batas antardepartemen [@tabassi2023].

# PENUTUP

## Kesimpulan

- SmartGuest Complaint berhasil diimplementasikan dengan dua jalur pencatatan, klasifikasi lima kategori, dan notifikasi Telegram; 30/30 skenario lulus.
- Akurasi 89,00%, macro-F1 0,8889, abstain 3,75%, dan p50 888 ms pada 100 keluhan sintetis.

## Keterbatasan dan Saran

- Dataset 100 keluhan sintetis berlabel tunggal belum mewakili keluhan nyata; perlu data nyata dengan anotator ganda.
- Pembatasan laju, uji beban, dan validasi ambang keyakinan belum tersedia; perlu ditambahkan sebelum publikasi.

<!-- section: back -->
