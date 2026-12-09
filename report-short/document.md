---
title: "Perancangan dan Implementasi SmartGuest Complaint: Klasifikasi Keluhan Tamu Hotel Berbasis LLM"
author: "Nama Mahasiswa"
nim: "30000000000000"
lang: "id-ID"
report_name: "Laporan-Ringkas-SmartGuest-Complaint"
structure: thesis
format: undip-msi
heading_numbering: bab_roman
captions:
  enabled: true
  table: {label: "Tabel"}
  figure: {label: "Gambar"}
  equation: {label: "Persamaan"}
  separator: " "
titles:
  toc: "DAFTAR ISI"
  tables: "DAFTAR TABEL"
  figures: "DAFTAR GAMBAR"
  bibliography: "DAFTAR PUSTAKA"
toc: false
bibliography: references.bib
---

<!-- section: cover -->

::: {custom-style="CoverTitle"}
PERANCANGAN DAN IMPLEMENTASI SMARTGUEST COMPLAINT\
KLASIFIKASI KELUHAN TAMU HOTEL BERBASIS LLM
:::

::: {custom-style="CoverLecturer"}
Mata Kuliah: **Transformasi Digital**
:::

::: {custom-style="CoverLecturer"}
Dosen: **[Nama Dosen]**
:::

\

::: {custom-style="CoverImage"}
![](logo.jpg){width=3.6cm}
:::

\

::: {custom-style="CoverLine"}
Disusun oleh:
:::

::: {custom-style="CoverName"}
**Muhammad Nio Hastungkoro**
:::

::: {custom-style="CoverLine"}
[NIM]
:::

::: {custom-style="CoverName"}
**Adnan Tawaffani**
:::

::: {custom-style="CoverLine"}
[NIM]
:::

\

::: {custom-style="CoverInstitution"}
PROGRAM STUDI MAGISTER SISTEM INFORMASI
:::

::: {custom-style="CoverInstitution"}
UNIVERSITAS DIPONEGORO
:::

::: {custom-style="CoverInstitution"}
2026
:::

<!-- section-break -->

<!-- section: body -->

# PENDAHULUAN

## Latar Belakang

Keluhan tamu merekam mutu layanan selama menginap. Pesan melalui formulir, surel, atau aplikasi pesan perlu ditangkap dan ditindaklanjuti secara konsisten [@kumawat2025]. Jumlah keluhan menuntut pengelompokan rapi, sebab catatan tanpa kategori menyulitkan hotel melihat persoalan berulang. Praktik saat ini menghadapi tiga masalah: input tidak seragam, penetapan unit penanggung jawab manual, dan rekap terpisah dari tindak lanjut. Akibatnya waktu respons memanjang dan beban kerja tiap unit sulit diukur. Transformasi digital menempatkan umpan balik sebagai bagian layanan yang responsif dan berbasis data [@vial2019].

## Rumusan Masalah dan Tujuan

Masalah yang dirumuskan adalah bagaimana mengubah teks keluhan bebas menjadi kategori baku beserta unit penanggung jawab yang tepat, dengan keputusan akhir pada petugas.

1. Merancang arsitektur yang menerima, mengklasifikasi, dan menetapkan keluhan ke unit terkait.
2. Mengimplementasikan klasifikasi LLM dengan lima kategori keluhan.
3. Mengevaluasi ketepatan klasifikasi dan kelayakan alur tindak lanjut.

## Batasan

1. Studi kasus menggunakan hotel fiktif dengan data keluhan contoh, bukan data operasional hotel nyata.
2. Klasifikasi dibatasi lima kategori dan diuji dengan data keluhan sintetis.

# LANDASAN TEORI

## Transformasi Digital dan Human-in-the-Loop

Transformasi digital mencakup perubahan proses, kompetensi, dan model layanan yang didukung teknologi, tidak sekadar penggantian alat manual [@vial2019]. Keluhan terstruktur memungkinkan hotel mengarahkan sumber daya dan mengevaluasi mutu layanan [@kumawat2025]. Klasifikasi teks memetakan teks bebas ke kategori tetap; aturan kata kunci rapuh terhadap sinonim dan bahasa campuran, sedangkan model bahasa besar menangani variasi itu tanpa aturan satu per satu. Tata kelola menempatkan manusia pada titik keputusan berdampak melalui pemantauan, dokumentasi, dan koreksi [@tabassi2023]. Model mengusulkan kategori dan unit tujuan, sedangkan petugas meninjau, mengubah, atau menolak usulan. Keluaran kosong, di luar daftar, atau ambigu ditandai untuk ditinjau, dan setiap koreksi tercatat sebagai bahan evaluasi.

# PERANCANGAN SOLUSI

## Proses Berjalan dan Usulan

Proses berjalan bertumpu pada langkah manual. Petugas menerima keluhan melalui percakapan, telepon, WhatsApp, atau surel, menafsirkan maksudnya, memilih departemen yang dianggap berwenang, lalu merekap keluhan pada buku catatan atau grup pesan internal. Pola ini menimbulkan tiga akibat: keluhan mudah terlewat karena tidak ada daftar tunggal, keluhan serupa dapat diteruskan ke departemen berbeda, dan manajemen sulit meninjau jumlah keluhan baru, diproses, serta selesai.

Proses usulan memindahkan klasifikasi dan penetapan departemen ke sistem. Tamu memindai kode QR kamar dan mengisi form publik tanpa akun, sedangkan petugas mencatat keluhan dari kanal lain dengan kanal asal sebagai keterangan. Sistem menyimpan keluhan berstatus Baru, menerbitkan nomor rujukan, mengklasifikasi teks, menetapkan kategori beserta keyakinan dan alasan, lalu memetakan kategori ke departemen. Petugas memverifikasi atau mengoreksi hasil dengan alasan tercatat. Notifikasi dikirim ke topik Telegram departemen, status diperbarui menjadi Diproses lalu Selesai, dan manajemen memantau rekap pada dasbor. Jalur ini dapat ditelusuri dari laporan tamu hingga penyelesaian [@vial2019].

: Perbandingan proses penanganan keluhan sebelum dan sesudah

| Aspek | Sebelum | Sesudah |
| --- | --- | --- |
| Pencatatan | Buku catatan dan grup pesan | Satu catatan dengan nomor rujukan |
| Penetapan departemen | Dipilih manual | Dipetakan otomatis dari kategori |
| Rekap dan notifikasi | Pesan grup dan rekap terpisah | Topik Telegram departemen dan dasbor status |

![Alur penanganan keluhan dari tamu hingga dasbor](figures/out/02-alur-sistem.png){width=9cm}

## Arsitektur dan Klasifikasi

Arsitektur terdiri atas peramban, aplikasi web, basis data, API model bahasa, dan Bot Telegram. Peramban menampilkan halaman tamu dan halaman internal melalui HTTPS. Aplikasi web memvalidasi masukan, memanggil klasifikasi, menyimpan data, dan menjadwalkan notifikasi. Hanya teks keluhan yang dikirim ke API melalui REST dengan keluaran JSON, sehingga kunci API dan identitas tamu tidak keluar dari server. Basis data lokal menyimpan keluhan, hasil analisis, akun petugas, sesi, dan jejak aktivitas. Bot Telegram mengirim pesan ke topik departemen setelah hasil klasifikasi tersimpan, sehingga notifikasi tidak menambah waktu tunggu tamu.

Klasifikasi memakai lima kategori tetap: kebersihan untuk Housekeeping, teknisi untuk Engineering, fnb untuk F&B, resepsionis untuk Front Office, dan perlu_ditinjau untuk Duty Manager. Keluaran model berupa JSON valid dengan tiga kunci, yaitu kategori, keyakinan nol sampai satu, dan alasan singkat. Definisi tiap kategori ditulis pada prompt sistem, termasuk aturan penolakan dan larangan menambah kunci [@google2026]. Kategori di luar daftar ditolak. Bila model ragu, keluarannya tidak valid, atau layanan gagal, keluhan tersimpan sebagai Perlu Ditinjau dengan keyakinan nol agar tidak ada laporan hilang, lalu petugas menetapkan kategori secara manual. Pembatasan ini menempatkan model sebagai pembantu di bawah pengawasan manusia [@tabassi2023].

![Alur klasifikasi keluhan melalui layanan LLM](figures/out/05-alur-llm.png){width=11cm}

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
