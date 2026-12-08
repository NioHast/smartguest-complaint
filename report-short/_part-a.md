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
