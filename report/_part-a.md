---
title: "Perancangan dan Implementasi SmartGuest Complaint: Klasifikasi Keluhan Tamu Hotel Berbasis LLM"
author: "Nama Mahasiswa"
nim: "30000000000000"
lang: "id-ID"
report_name: "Laporan-SmartGuest-Complaint"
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
![](logo.jpg){width=4.88cm}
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

<!-- section: front -->

<!-- daftar-isi -->
<!-- daftar-tabel -->
<!-- daftar-gambar -->

<!-- section-break -->

<!-- section: body -->

# Pendahuluan

## Latar Belakang

Keluhan tamu merupakan umpan balik layanan yang paling dekat dengan pengalaman menginap. Tamu menyampaikannya melalui resepsionis, telepon kamar, atau pesan singkat, dan sebagian besar berbentuk teks bebas. Mutu informasi sangat bergantung pada cara petugas mencatat, memilih kata, dan menambahkan keterangan pendukung. Padahal keluhan adalah masukan perbaikan yang sulit digantikan bila informasinya hilang pada tahap pencatatan. Kajian penanganan keluhan menempatkan ketepatan pengarahan dan konsistensi pencatatan sebagai bagian dari mutu layanan, bukan urusan administrasi semata [@kumawat2025].

Pada hotel skala kecil dan menengah, terdapat tiga masalah operasional yang saling terkait. Pertama, input tidak seragam: satu keluhan dapat ditulis sebagai kalimat panjang, singkatan, campuran istilah, atau beberapa persoalan sekaligus. Kedua, penentuan unit penanggung jawab dilakukan manual, sehingga keluhan yang menyentuh dua departemen mudah diteruskan ke unit yang kurang tepat. Ketiga, rekap tidak konsisten karena catatan tersebar di buku, lembar kerja, dan aplikasi pesan dengan label yang berbeda antar petugas. Penambahan aplikasi saja tidak menyelesaikan ketiga masalah itu, sebab transformasi digital menuntut perubahan cara kerja dan pembagian peran; pemasangan perangkat lunak di atas alur lama tidak memadai [@vial2019]. Perbaikan karena itu perlu dimulai sejak keluhan dicatat, termasuk cara kategori dan departemen ditetapkan.

## Rumusan Masalah

Persoalan utama penelitian ini adalah bagaimana merancang alur pencatatan keluhan tamu yang menghasilkan kategori dan departemen secara konsisten tanpa menghilangkan kendali petugas. Persoalan tersebut dirinci menjadi tiga pertanyaan berikut.

1. Bagaimana merancang alur klasifikasi keluhan tamu hotel dengan lima kategori tetap dan mekanisme koreksi oleh petugas?
2. Seberapa tepat klasifikasi tersebut terhadap teks keluhan berbahasa Indonesia, dan bagaimana ketepatan itu diukur?
3. Bagaimana mendokumentasikan alur operasional agar dapat direplikasi dan dievaluasi?

## Tujuan

Penelitian ini memiliki tiga tujuan yang sejajar dengan pertanyaan di atas.

1. Menghasilkan prototipe alur pencatatan keluhan yang mencakup klasifikasi kategori, penetapan departemen, koreksi petugas, dan pencatatan status.
2. Mengukur ketepatan klasifikasi pada dataset evaluasi berbahasa Indonesia dengan metrik yang dinyatakan eksplisit.
3. Mendokumentasikan alur operasional, batasan, dan proses evaluasi agar hasilnya dapat ditinjau dan direplikasi.

## Manfaat

- **Operasional:** tersedianya alur pencatatan yang seragam sehingga keluhan tidak lagi bergantung pada kebiasaan mencatat masing-masing petugas.
- **Manajerial:** tersedianya data keluhan yang dapat direkap menurut status dan kategori sebagai dasar penilaian layanan dan penetapan prioritas perbaikan.
- **Akademik:** tersedianya contoh penerapan model bahasa pada klasifikasi teks berbahasa Indonesia yang sempit, disertai pengukuran ketepatan dan pembahasan batasannya.

## Batasan

- Studi kasus menggunakan hotel fiktif dengan data keluhan contoh, bukan data operasional hotel nyata. Kategori dibatasi lima: kebersihan kamar, teknisi dan fasilitas, makanan dan minuman, resepsionis, serta perlu ditinjau.
- Teks yang diklasifikasikan terbatas pada keluhan berbahasa Indonesia tanpa integrasi dengan sistem operasi hotel yang sudah berjalan.
- Evaluasi ketepatan dilakukan pada dataset sintetis, bukan pada keluhan asli dalam jumlah besar.
- Sistem dijalankan secara lokal pada satu mesin, sehingga hasilnya tidak dapat langsung digeneralisasi ke hotel lain.

## Sistematika Penulisan

Laporan ini disusun dalam lima bab. Bab pertama menguraikan latar belakang, rumusan masalah, tujuan, manfaat, batasan, dan sistematika penulisan. Bab kedua membahas landasan teori mengenai transformasi digital dan layanan hotel, klasifikasi teks dengan model bahasa besar, serta *human-in-the-loop* dan tata kelola risiko. Bab ketiga menjelaskan metode penelitian yang mencakup rancangan alur dan prosedur evaluasi. Bab keempat menyajikan hasil pengukuran ketepatan beserta pembahasannya, dan bab kelima memuat kesimpulan, keterbatasan, serta saran pengembangan lanjutan.

# Landasan Teori

## Transformasi Digital dan Layanan Hotel

Transformasi digital adalah proses perubahan yang menyentuh strategi, struktur, proses, dan kemampuan organisasi, sedangkan penggantian alat hanya bagian kecil di dalamnya [@vial2019]. Perubahan itu mencakup model bisnis dan pembagian peran, sehingga hasilnya bergantung pada kesesuaian teknologi dengan cara kerja yang dijalankan [@verhoef2021]. Aplikasi yang canggih tidak menghasilkan perbaikan bila prosesnya tetap manual, dan proses baru tidak bertahan bila staf tidak memahami perannya.

Layanan hotel terbentuk dari rangkaian interaksi antara tamu dan staf, mulai dari pemesanan hingga kepergian. Keluhan muncul ketika harapan tidak terpenuhi, dan penanganannya menuntut penyelesaian masalah teknis sekaligus pengelolaan hubungan dengan tamu. Alur manual umumnya berjalan dari penyampaian keluhan, pencatatan pada media yang tersedia, penerusan ke departemen yang dianggap berwenang, hingga tindak lanjut yang kadang tidak tercatat. Kelemahan terletak pada titik serah terima: informasi berubah bentuk saat berpindah media, dan keluhan tanpa unit yang jelas memperpanjang waktu penyelesaian. Kajian penanganan keluhan menekankan ketepatan pengarahan ke unit berwenang dan konsistensi pencatatan sebagai bahan evaluasi, di samping kecepatan respons [@kumawat2025].

Perbaikan alur karena itu menuntut kategori dan departemen ditetapkan sejak keluhan dibuat, agar keluhan dari kanal berbeda memiliki struktur yang sama.

## Klasifikasi Teks dengan Model Bahasa Besar

Klasifikasi teks menetapkan satu label dari himpunan label yang telah ditentukan untuk setiap masukan. Pendekatan klasik menuntut data berlabel dalam jumlah memadai dan pelatihan ulang setiap kali label berubah. Model bahasa besar mengubah hal itu karena tugas klasifikasi dapat dijalankan melalui instruksi tanpa pembaruan bobot model. Panduan resmi menegaskan bahwa mutu keluaran dipengaruhi kejelasan instruksi, penentuan format, dan contoh yang relevan [@google2026].

Pada penelitian ini, model diminta menghasilkan keluaran terstruktur yang memuat label kategori, tingkat keyakinan, dan alasan singkat. Keluaran itu diperiksa terhadap daftar kategori yang tetap sebelum dipakai; bila tidak sesuai, ambigu, atau layanan model gagal, keluhan ditandai untuk ditinjau dan tetap tersimpan. Karena model menyusun jawaban berdasarkan pola dan tidak menjamin kebenaran, label usulan diperlakukan sebagai bahan verifikasi, bukan keputusan akhir.

![Alur klasifikasi keluhan melalui layanan model bahasa besar](figures/out/03-alur-klasifikasi.png){width=15cm}

Diagram alur itu memperlihatkan bahwa keluaran model menjadi bahan verifikasi, sementara keputusan akhir tetap di tangan petugas.

## Human-in-the-Loop dan Tata Kelola Risiko

*Human-in-the-loop* menempatkan manusia di dalam siklus keputusan sistem untuk meninjau, mengoreksi, menyetujui, atau menghentikan keluaran. Berbeda dari penggunaan biasa, manusia diberi kewenangan formal dan jejak keputusannya dicatat. Pada sistem berbasis model bahasa, mekanisme ini diperlukan karena kesalahan model tidak selalu terlihat, konteks organisasi sering tidak tertangkap teks keluhan, dan tanggung jawab keputusan tetap berada pada organisasi. Temuan penelitian menempatkan verifikasi petugas sebagai bagian dari proses penanganan, bukan langkah tambahan [@kumawat2025].

Tata kelola risiko AI menyediakan kerangka untuk mengenali, menilai, dan menangani risiko tersebut. Kerangka NIST AI RMF mengelompokkan aktivitas tata kelola ke dalam empat fungsi: *Govern* menetapkan kebijakan, peran, dan tanggung jawab; *Map* mengidentifikasi konteks penggunaan dan pihak yang terdampak; *Measure* menilai risiko dan kinerja dengan metrik yang dinyatakan; serta *Manage* memilih tindakan penanganan dan memantau hasilnya [@tabassi2023]. Pada penelitian ini, keempat fungsi itu diterjemahkan menjadi peran petugas sebagai penentu akhir, kewajiban alasan pada setiap koreksi, pengukuran ketepatan pada dataset evaluasi, dan penandaan keluhan sebagai perlu ditinjau ketika model gagal. Dengan begitu, tata kelola risiko menyertai perancangan, bukan pekerjaan tambahan di akhir.
