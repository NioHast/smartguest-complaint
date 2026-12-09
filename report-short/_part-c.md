# IMPLEMENTASI DAN PENGUJIAN

## Implementasi dan Alur

SmartGuest Complaint adalah aplikasi web Next.js dengan halaman tamu tanpa akun melalui QR kamar dan formulir petugas. Kedua jalur menulis ke satu basis data SQLite lokal. Kategori dan departemen diisi layanan model bahasa melalui JSON terstruktur [@google2026], sedangkan bot Telegram mengirim notifikasi ke topik departemen.

![Dasbor ringkasan keluhan petugas](gambar/app-dasbor.jpg){width=9cm}

Alur dimulai saat tamu memindai QR, mengisi nomor kamar dan uraian, lalu mengirim tanpa akun. Keluhan dikirim ke model untuk memilih satu dari lima kategori. Petugas menerima atau mengoreksi rekomendasi, lalu memindahkan status ke Diproses dan Selesai; kegagalan model mengarahkan keluhan ke Perlu Ditinjau.

![Notifikasi otomatis pada topik Engineering](gambar/tg-engineering.jpg){width=6.5cm}

## Hasil Pengujian dan Evaluasi

Pengujian black box memakai build produksi dan basis data terpisah.

: Skenario black box

| Skenario | Hasil yang diharapkan | Status |
|---|---|---|
| Login dengan email dan kata sandi benar | Dasbor terbuka dan sesi petugas aktif | Lulus |
| Kirim keluhan dengan teks wajar | Keluhan tersimpan, status Baru, kategori dan departemen terisi | Lulus |
| Kirim keluhan tanpa teks | Ditolak, pesan kesalahan tampil, data tidak tersimpan | Lulus |
| Klasifikasi saat kunci API tidak tersedia | Keluhan tetap tersimpan sebagai Perlu Ditinjau untuk Duty Manager | Lulus |
| Ubah status Baru langsung ke Selesai | Perubahan ditolak karena status harus berurutan | Lulus |
| Ubah kategori tanpa mengisi alasan | Perubahan ditolak, kategori tidak berubah | Lulus |

Seluruh 30 skenario black box juga lulus.

Evaluasi memakai 100 keluhan sintetis, 20 per kategori. Hasilnya, 89 dari 100 keluhan contoh diklasifikasikan tepat (89%).

Tabel berikut membandingkan kategori sebenarnya dengan kategori pilihan sistem. Angka pada diagonal menunjukkan klasifikasi yang tepat, sedangkan angka di luar diagonal menunjukkan kesalahan beserta arahnya. Dari 100 keluhan contoh, 89 keluhan tepat dan 11 keluhan tertukar.

: Confusion matrix klasifikasi

| Aktual \ Prediksi | kebersihan | teknisi | fnb | resepsionis | perlu_ditinjau | Total |
|---|---:|---:|---:|---:|---:|---:|
| kebersihan | 19 | 0 | 0 | 0 | 1 | 20 |
| teknisi | 0 | 20 | 0 | 0 | 0 | 20 |
| fnb | 1 | 0 | 18 | 0 | 1 | 20 |
| resepsionis | 0 | 2 | 1 | 16 | 1 | 20 |
| perlu_ditinjau | 0 | 1 | 0 | 3 | 16 | 20 |
| **Total** | 20 | 23 | 19 | 19 | 19 | 100 |

Sebelas keluhan salah: tujuh pada 24 keluhan ambigu, empat sisanya berlabel Perlu Ditinjau. Verifikasi petugas tetap diperlukan pada batas antardepartemen [@tabassi2023].

# PENUTUP

## Kesimpulan

- SmartGuest Complaint berhasil diimplementasikan dengan dua jalur pencatatan, klasifikasi lima kategori, dan notifikasi Telegram; 30/30 skenario lulus.
- Akurasi 89,00% pada 100 keluhan sintetis: 89 keluhan tepat dan 11 keluhan tertukar.

## Keterbatasan dan Saran

- Dataset 100 keluhan sintetis berlabel tunggal belum mewakili keluhan nyata; perlu data nyata dengan anotator ganda.
- Pembatasan laju, uji beban, dan validasi ambang keyakinan belum tersedia; perlu ditambahkan sebelum publikasi.

<!-- section: back -->
