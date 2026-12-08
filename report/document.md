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

- Konteks penggunaan terbatas pada satu hotel dengan lima kategori tetap: kebersihan kamar, teknisi dan fasilitas, makanan dan minuman, resepsionis, serta perlu ditinjau.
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

# PERANCANGAN SOLUSI

Bab ini menjabarkan rancangan SmartGuest Complaint sebagai solusi atas penanganan keluhan tamu hotel yang masih manual. Rancangan berfokus pada proses bisnis: siapa melapor, siapa memutuskan, dan bagaimana keluhan bergerak dari tamu hingga dasbor manajemen.

## Analisis Proses Berjalan

Proses berjalan bertumpu pada empat langkah manual. Keluhan diterima petugas front office melalui percakapan langsung, telepon, WhatsApp, surel, atau catatan di meja resepsionis. Petugas membaca teks tersebut dan menafsirkan sendiri masalah yang dimaksud tamu. Berdasarkan tafsiran itu, petugas memilih departemen yang dianggap berwenang, misalnya Housekeeping untuk kamar yang belum dibersihkan atau Engineering untuk AC yang tidak dingin. Keluhan kemudian direkap pada buku catatan, lembar kerja, atau pesan grup internal agar dapat ditindaklanjuti.

![Perbandingan proses penanganan keluhan sebelum dan sesudah](figures/out/01-proses-keluhan.png){width=11cm}

Empat langkah itu tidak meninggalkan jejak yang seragam. Teks keluhan ditulis dengan panjang dan istilah yang beragam, catatan tersebar di beberapa kanal tanpa nomor rujukan yang sama, dan pemilihan departemen sepenuhnya bergantung pada pengetahuan petugas yang sedang bertugas. Tidak ada mekanisme baku yang memastikan sebuah keluhan benar-benar ditangani, dan riwayat perubahan tidak terekam.

Pola tersebut menghasilkan tiga akibat yang saling menguatkan. Pertama, keluhan mudah terlewat karena tidak ada daftar tunggal yang memuat seluruh laporan masuk. Kedua, keluhan serupa dapat diteruskan ke departemen berbeda, sehingga penanganan menjadi tidak konsisten dan sebagian keluhan berpindah tangan berulang kali. Ketiga, manajemen sulit meninjau jumlah keluhan baru, yang sedang diproses, dan yang sudah selesai, sehingga evaluasi layanan bertumpu pada ingatan dan rekap terpisah.

Kelemahan ini bersifat struktural dan melampaui ketidakrapian petugas. Transformasi digital menuntut penataan ulang proses dan pembagian kerja; pemindahan formulir ke layar saja tidak cukup [@vial2019]. Karena itu solusi harus menyatukan pencatatan, klasifikasi, penetapan departemen, notifikasi, dan pemantauan status dalam satu alur yang dapat ditelusuri.

## Proses Usulan

Proses usulan mempertahankan kemudahan pelaporan bagi tamu, tetapi memindahkan klasifikasi dan penetapan departemen ke sistem. Tamu tetap melapor tanpa akun, sedangkan petugas memperoleh catatan yang konsisten dan bernomor rujukan.

![Alur penanganan keluhan dari tamu hingga dasbor](figures/out/02-alur-sistem.png){width=11cm}

: Delapan langkah proses usulan

| Tahap | Aktor | Keluaran |
| --- | --- | --- |
| Tamu memindai QR kamar dan mengisi form | Tamu | Keluhan dengan nomor kamar |
| Petugas mencatat keluhan dari kanal lain | Petugas | Keluhan dengan kanal asal |
| Sistem menyimpan keluhan berstatus Baru | Sistem | Nomor rujukan |
| Sistem mengklasifikasi teks dan menetapkan departemen | Sistem | Kategori, confidence, alasan, departemen |
| Petugas memverifikasi atau mengoreksi kategori | Petugas | Kategori berlaku dan alasan koreksi |
| Sistem mengirim notifikasi Telegram | Sistem | Pesan ke topik departemen |
| Departemen menangani dan memperbarui status | Departemen | Status Diproses lalu Selesai |
| Manajemen memantau dasbor | Manajemen | Rekap status dan kategori |

Ada dua jalur masuk. Jalur pertama adalah tamu yang memindai kode QR di kamar dan mengisi form publik tanpa akun; nomor kamar sudah terisi dari tautan sehingga tamu hanya perlu menulis keluhan. Jalur kedua adalah petugas yang mencatat keluhan yang datang melalui front desk, telepon, WhatsApp, atau surel, lalu memilih kanal asal agar sumber laporan tetap terekam. Kedua jalur bertemu pada pencatatan yang sama: satu nomor rujukan, satu proses klasifikasi, dan satu pemetaan departemen. Perbedaan kanal hanya memengaruhi keterangan asal laporan, bukan cara keluhan ditangani.

Pemisahan tugas pada alur ini disengaja. Sistem menangani pencatatan, klasifikasi awal, penetapan departemen, dan notifikasi; manusia menangani penilaian akhir, koreksi, dan keputusan status. Kategori yang diubah petugas otomatis mengubah departemen tujuan mengikuti pemetaan tetap, dan perubahan wajib disertai alasan agar dapat dipertanggungjawabkan. Pembagian ini mencerminkan bahwa transformasi proses menuntut perubahan kapabilitas dan tata kelola, sedangkan penambahan perangkat lunak saja tidak mencukupi [@verhoef2021].

## Aktor dan Tanggung Jawab

Sistem melibatkan empat aktor. Akses tamu tetap terbuka, sedangkan fungsi operasional memerlukan sesi petugas.

: Aktor dan tanggung jawab

| Aktor | Tanggung jawab |
| --- | --- |
| Tamu | Memindai QR, menulis keluhan, dan menerima nomor rujukan tanpa akun |
| Petugas Front Office | Mencatat keluhan dari berbagai kanal, memverifikasi klasifikasi, mengoreksi kategori, dan memindahkan status |
| Departemen | Menerima notifikasi, menangani keluhan sesuai bidangnya, dan melaporkan penyelesaian |
| Manajemen | Memantau dasbor, menangani keluhan Perlu Ditinjau, dan mengevaluasi pola keluhan |

Tamu tidak memiliki kredensial dan hanya dapat menulis melalui jalur publik. Departemen tidak memakai akun terpisah; notifikasi dikirim ke topik Telegram departemen, sedangkan pembaruan status dilakukan petugas bersesi yang mewakili departemen. Manajemen memakai dasbor yang sama karena peran pengawas belum dipisahkan secara formal.

## Kebutuhan Fungsional

Kebutuhan fungsional disusun dari alur utama dan dibatasi pada kemampuan yang benar-benar dipakai.

: Kebutuhan fungsional sistem

| Kode | Kebutuhan | Aktor |
| --- | --- | --- |
| FR-01 | Menyediakan QR per kamar dan form tamu tanpa akun | Tamu |
| FR-02 | Mengklasifikasi teks keluhan ke lima kategori tetap dengan bantuan AI | Sistem |
| FR-03 | Menetapkan departemen secara otomatis dari kategori melalui pemetaan tetap | Sistem |
| FR-04 | Memungkinkan petugas memverifikasi atau mengoreksi kategori disertai alasan | Petugas |
| FR-05 | Mengirim notifikasi keluhan baru ke topik Telegram departemen | Sistem |
| FR-06 | Menampilkan status keluhan dan dasbor rekap bagi manajemen | Petugas dan Manajemen |

Kanal WhatsApp hanya menjadi label asal laporan, bukan integrasi pesan, dan tidak ada akun tamu untuk melacak riwayat. Dengan begitu ruang lingkup tetap dapat diselesaikan dan diuji sebagai satu aplikasi web.

## Kebutuhan Non-Fungsional

Kebutuhan non-fungsional menetapkan target yang dapat diukur atau diverifikasi langsung.

: Kebutuhan non-fungsional dan target

| Aspek | Target | Alasan |
| --- | --- | --- |
| Kinerja klasifikasi | Di bawah 2 detik | Tamu menunggu di halaman form |
| Keandalan pencatatan | Keluhan tetap tersimpan saat AI gagal | Kehilangan laporan lebih merugikan daripada koreksi manual |
| Akses tamu | Tanpa akun dan tanpa pemasangan aplikasi | Hambatan masuk harus minimal |
| Privasi data | Data tersimpan lokal; hanya teks keluhan dikirim ke layanan AI | Nama dan nomor kamar tidak perlu keluar dari server |

Kegagalan AI dipetakan menjadi Perlu Ditinjau, bukan respons galat, sehingga tamu tetap menerima nomor rujukan.

## Rancangan Arsitektur dan Data

Arsitektur terdiri atas empat bagian: peramban, lapisan aplikasi, basis data lokal, dan layanan pendukung berupa API model bahasa serta Telegram Bot API. Peramban menampilkan halaman tamu dan halaman internal. Lapisan aplikasi memvalidasi masukan, memanggil klasifikasi, menyimpan data, dan menjadwalkan notifikasi. Basis data menyimpan data operasional pada berkas lokal, sedangkan layanan pendukung menghasilkan kategori dan mengirim pesan departemen.

![Arsitektur sistem SmartGuest Complaint](figures/out/04-arsitektur.png){width=15cm}

Data disimpan dalam lima tabel. Tabel pengguna memuat akun petugas, sedangkan tabel sesi menjaga agar permintaan internal hanya dilayani bagi petugas yang sudah masuk. Tabel keluhan menyimpan laporan tamu beserta kategori, departemen, status, dan nomor rujukan. Tabel analisis keluhan menyimpan keluaran mentah AI sebagai bukti usulan klasifikasi, dan tabel jejak aktivitas mencatat pencatatan, koreksi, serta perubahan status beserta pelakunya.

Alur data dimulai ketika peramban mengirim keluhan ke lapisan aplikasi. Masukan divalidasi, lalu hanya teks keluhan yang dikirim ke layanan AI. Hasil klasifikasi dipetakan ke departemen, disimpan bersama keluhan, dan dikembalikan sebagai nomor rujukan. Notifikasi Telegram dijadwalkan setelah respons agar tidak menambah waktu tunggu tamu. Halaman internal membaca data melalui jalur bersesi, sedangkan halaman tamu hanya dapat menulis. Kunci API tidak pernah sampai ke peramban.

## Rancangan Klasifikasi dan Pengujian

Klasifikasi memakai satu jalur, yaitu model bahasa besar melalui API, tanpa pelatihan model khusus dan tanpa aturan kata kunci. Lima kategori tetap dipetakan langsung ke departemen.

: Kategori, departemen, dan contoh keluhan

| Kategori | Departemen | Contoh keluhan |
| --- | --- | --- |
| kebersihan | Housekeeping | Handuk belum diganti dan kamar mandi berbau |
| teknisi | Engineering | AC tidak dingin dan air panas tidak keluar |
| fnb | F&B | Sarapan terlambat diantar dan rasa makanan hambar |
| resepsionis | Front Office | Antrean check-in panjang dan tagihan tidak sesuai |
| perlu_ditinjau | Duty Manager | "Tolong dicek ya, terima kasih" tanpa keterangan masalah |

Prompt sistem ditulis tetap dan memuat definisi kategori, format keluaran, aturan abstain, serta larangan menambah kunci.

: System prompt klasifikasi keluhan

| Bagian | Isi instruksi |
| --- | --- |
| Peran | Anda asisten operasional hotel yang mengklasifikasikan keluhan tamu ke lima kategori tetap dan hanya membalas dengan JSON. |
| Kategori 1: kebersihan | Kebersihan kamar, kamar mandi, handuk dan sprei, sampah, serta bau. |
| Kategori 2: teknisi | AC, air panas, listrik, lampu, WiFi, TV, lift, kunci, dan kerusakan fasilitas. |
| Kategori 3: fnb | Makanan, minuman, sarapan, restoran, room service, rasa dan kualitas sajian. |
| Kategori 4: resepsionis | Check-in, check-out, antrean, reservasi, pelayanan front desk, dan tagihan. |
| Kategori 5: perlu_ditinjau | Keluhan tidak jelas, ambigu, pujian, atau di luar empat kategori lain. |
| Format keluaran | JSON valid tanpa markdown dengan kunci kategori, confidence bernilai 0 sampai 1, dan alasan singkat berbahasa Indonesia. |
| Aturan abstain | Jika ragu, gunakan perlu_ditinjau. |
| Larangan | Jangan menambahkan kunci lain dan jangan menulis teks di luar JSON. |

Kegagalan layanan AI tidak menggagalkan pencatatan. Bila AI belum dikonfigurasi, penyedia gagal atau melewati batas waktu, maupun keluarannya tidak valid, keluhan tetap disimpan sebagai Perlu Ditinjau dengan confidence nol dan alasan yang menyebut penyebabnya. Petugas kemudian memeriksa manual dan menetapkan kategori yang tepat. Perilaku ini menjadikan AI sebagai pembantu, bukan syarat mutlak, sejalan dengan prinsip pengawasan manusia dalam pengelolaan risiko sistem AI [@tabassi2023].

Pengujian dibagi menjadi dua bagian. Black box menguji perilaku aplikasi pada kondisi normal, gagal, dan data tidak valid, misalnya keluhan sah, teks kosong, nomor kamar tidak sah, AI tidak tersedia, keluaran AI rusak, akses tanpa sesi, koreksi tanpa alasan, dan status yang melompat. Evaluasi klasifikasi memakai 100 keluhan berlabel, 20 untuk setiap kategori, yang mencakup keluhan jelas, ambigu, salah ketik, dan teks yang bukan keluhan. Setiap item dibandingkan dengan labelnya, lalu disusun confusion matrix lima kali lima untuk melihat kategori yang paling sering tertukar, dilengkapi akurasi, precision, recall, dan F1 per kategori. Hasil pengukuran disajikan pada bab berikutnya. Kualitas klasifikasi tetap bergantung pada kejelasan teks dan instruksi, sehingga prompt dan model dibekukan selama satu run agar hasil mencerminkan pengukuran [@kumawat2025]. Keluaran JSON terstruktur mempermudah pemrosesan otomatis dan mengurangi penguraian teks bebas [@google2026].

# IMPLEMENTASI DAN PENGUJIAN

Bab ini memaparkan hasil implementasi SmartGuest Complaint dan pengujiannya, dengan penekanan pada perilaku yang dialami tamu dan petugas. Seluruh angka berasal dari eksekusi pada 27 November 2026.

## Gambaran Implementasi

SmartGuest Complaint adalah aplikasi web yang menyatukan pencatatan keluhan tamu hotel dari dua jalur: halaman tamu yang dibuka melalui QR di kamar dan formulir yang diisi petugas di meja depan. Kedua jalur menulis ke satu basis data lokal pada mesin yang sama, sehingga tidak ada buku catatan terpisah atau rekapitulasi manual antardepartemen. Kategori dan departemen keluhan diisi otomatis oleh layanan model bahasa, sedangkan notifikasi dikirim ke grup Telegram melalui bot agar petugas mengetahui keluhan baru tanpa harus membuka aplikasi. Basis data lokal dipilih karena hanya memerlukan satu berkas, sedangkan layanan model bahasa dan bot Telegram diperlakukan sebagai layanan pendamping yang boleh gagal tanpa menghentikan pencatatan.

Layar pertama petugas adalah dasbor. Dasbor merangkum jumlah keluhan menurut status dan kategori, menampilkan keluhan terbaru, serta memberi pintasan ke formulir pencatatan. Ringkasan ini menggantikan rekapitulasi manual, karena angkanya selalu berasal dari data yang sama dengan yang dipakai departemen.

![Dasbor ringkasan keluhan petugas](gambar/app-dasbor.jpg){width=14cm}

Di samping dasbor, petugas memakai tiga layar lain: formulir pencatatan, daftar keluhan dengan panel detail, dan halaman QR kamar. Halaman tamu sengaja dibuat tanpa login agar tamu cukup memindai QR, mengisi nomor kamar dan keluhan, lalu mengirim. Semua layar memakai tiga status yang sama, yaitu Baru, Diproses, dan Selesai, sehingga tamu, petugas depan, dan departemen melihat istilah yang konsisten.

## Alur Klasifikasi dan Penanganan

Alur dimulai ketika tamu memindai QR di kamar dan membuka halaman tamu. Tamu mengisi nomor kamar dan uraian keluhan, lalu mengirim tanpa membuat akun. Petugas dapat mencatat keluhan yang diterima secara lisan pada formulir yang sama, sehingga kedua sumber masuk ke antrean identik.

Sebelum disimpan, masukan diperiksa. Uraian keluhan wajib diisi, dibatasi panjangnya, dan nomor kamar harus mengikuti pola yang berlaku. Masukan yang tidak lolos ditolak dengan pesan yang menyebut bagian yang perlu diperbaiki, sehingga data kotor tidak masuk ke antrean departemen.

![Formulir pencatatan keluhan dan rekomendasi kategori](gambar/app-catat.jpg){width=14cm}

Keluhan yang lolos validasi dikirim ke layanan model bahasa. Model diminta memilih satu dari lima kategori tetap, yaitu kebersihan, teknisi, fnb, resepsionis, atau perlu_ditinjau, beserta alasan singkat dan tingkat keyakinan. Keluaran dibatasi pada format terstruktur agar dapat dibaca sistem tanpa penafsiran ulang [@google2026]. Kategori kemudian dipetakan ke departemen: kebersihan ke housekeeping, teknisi ke engineering, fnb ke food and beverage, resepsionis ke front office, dan perlu_ditinjau ke Duty Manager.

Setelah tersimpan, keluhan berstatus Baru dan notifikasi Telegram dijadwalkan setelah tanggapan dikirim ke tamu. Urutan ini disengaja agar tamu tidak menunggu notifikasi, dan kegagalan Telegram tidak membatalkan keluhan yang sudah tercatat. Petugas lalu membuka detail, membaca rekomendasi beserta alasannya, dan memutuskan apakah rekomendasi diterima atau dikoreksi. Koreksi wajib disertai alasan, tercatat pada riwayat, dan mengubah departemen tujuan bila kategorinya berubah. Setelah ditangani, status bergerak dari Baru ke Diproses lalu Selesai; lompatan status ditolak agar tidak ada keluhan yang ditutup tanpa pernah diproses.

Kegagalan layanan model tidak menghentikan alur. Bila kunci layanan belum diatur, permintaan melewati batas waktu, penyedia membalas kesalahan, atau keluarannya tidak sesuai kategori yang tersedia, keluhan tetap disimpan sebagai Perlu Ditinjau dan diarahkan ke Duty Manager. Tamu tetap menerima konfirmasi bahwa keluhannya tercatat, dan petugas melihat alasan kegagalan pada panel detail. Dengan cara ini ketidakpastian menjadi antrean terlihat, bukan keluhan hilang atau kategori dipaksakan.

![Notifikasi otomatis pada topik Engineering untuk keluhan kategori Teknisi dan Fasilitas](gambar/tg-engineering.jpg){width=12cm}

## Hasil Pengujian Black Box

Pengujian black box dijalankan pada build produksi dengan basis data terpisah agar data uji tidak bercampur dengan data pengembangan. Sebanyak 30 skenario disusun dalam tiga kelompok: jalur normal, jalur kegagalan, dan masukan tidak valid. Setiap skenario menetapkan hasil yang diharapkan lebih dahulu, lalu hasil aktual dicatat dari tanggapan antarmuka. Penilaian hanya memakai perilaku yang teramati pengguna, bukan kode internal.

Seluruh 30 skenario dijalankan dan 30 lulus. Delapan skenario kunci pada tabel berikut mencakup jalur berhasil, penolakan masukan, dan kegagalan layanan.

: Delapan skenario black box kunci

| Skenario | Hasil diharapkan | Hasil aktual | Status |
| --- | --- | --- | --- |
| Login dengan kredensial benar | Sesi aktif, dasbor terbuka | Sesi aktif, dasbor terbuka | Lulus |
| Akses halaman tanpa sesi | Dialihkan ke halaman masuk | Dialihkan ke halaman masuk | Lulus |
| Kirim keluhan valid | Tersimpan, status Baru | Tersimpan, status Baru | Lulus |
| Klasifikasi tanpa kunci layanan | Tersimpan sebagai Perlu Ditinjau | Perlu Ditinjau, Duty Manager | Lulus |
| Uraian keluhan kosong | Ditolak, tidak tersimpan | Ditolak, pesan kesalahan | Lulus |
| Uraian melebihi batas panjang | Ditolak, tidak tersimpan | Ditolak, pesan batas panjang | Lulus |
| Lompat status Baru ke Selesai | Ditolak, status tetap | Ditolak, status tetap Baru | Lulus |
| Koreksi tanpa alasan memadai | Ditolak, kategori tetap | Ditolak, kategori tetap | Lulus |

Temuan terpenting terletak pada konsistensi perilaku ketika komponen pendamping gagal, dan seluruh 30 skenario yang lulus memperkuat temuan itu. Saat layanan model tidak tersedia, keluhan tetap tersimpan dan tetap dapat ditindaklanjuti; saat masukan tidak valid, tidak ada baris data yang terbentuk. Keduanya menunjukkan bahwa titik kendali sistem berada pada validasi dan penyimpanan, bukan pada keberhasilan model.

## Hasil Evaluasi Klasifikasi

Evaluasi memakai 100 keluhan sintetis, 20 untuk setiap kategori. Sebanyak 24 keluhan dinilai ambigu, 56 jelas atau mengandung salah ketik, dan 5 berupa pujian semu. Label mengikuti tindakan yang paling tepat, bukan kata benda yang disebut. Sistem tidak dilatih, sehingga seluruh 100 keluhan dipakai sebagai data uji dengan prompt yang dibekukan.

Dari 100 keluhan, 89 diprediksi benar sehingga akurasi 89,00% dan macro-F1 0,8889. Abstain operasional 3,75%, yaitu 3 dari 80 keluhan non-perlu_ditinjau yang dialihkan ke antrean manual. Latensi p50 888 ms dan p95 1.295 ms, masih di bawah batas tunggu.

: Ringkasan metrik evaluasi klasifikasi

| Metrik | Nilai |
| --- | --- |
| Jumlah keluhan | 100 (20 per kategori) |
| Akurasi | 89,00% (89/100) |
| Macro-F1 | 0,8889 |
| Abstain operasional | 3,75% (3/80) |
| Latensi p50 | 888 ms |
| Latensi p95 | 1.295 ms |
| Panggilan berhasil | 100 dari 100 |

Kebersihan mencapai F1 tertinggi 0,9500. Teknisi memperoleh recall sempurna 1,0000 dengan precision 0,8696 karena tiga keluhan kategori lain ikut diprediksi sebagai teknisi. fnb berada di antaranya dengan F1 0,9231, sedangkan resepsionis dan perlu_ditinjau sama-sama 0,8205, titik terlemah.

: Metrik per kategori

| Kategori | Support | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| kebersihan | 20 | 0,9500 | 0,9500 | 0,9500 |
| teknisi | 20 | 0,8696 | 1,0000 | 0,9302 |
| fnb | 20 | 0,9474 | 0,9000 | 0,9231 |
| resepsionis | 20 | 0,8421 | 0,8000 | 0,8205 |
| perlu_ditinjau | 20 | 0,8421 | 0,8000 | 0,8205 |

: Confusion matrix klasifikasi keluhan

| Aktual \ Prediksi | kebersihan | teknisi | fnb | resepsionis | perlu_ditinjau |
| --- | ---: | ---: | ---: | ---: | ---: |
| kebersihan | 19 | 0 | 0 | 0 | 1 |
| teknisi | 0 | 20 | 0 | 0 | 0 |
| fnb | 1 | 0 | 18 | 0 | 1 |
| resepsionis | 0 | 2 | 1 | 16 | 1 |
| perlu_ditinjau | 0 | 1 | 0 | 3 | 16 |

Confusion matrix pada tabel di atas menunjukkan kesalahan terkonsentrasi pada batas antarkategori, bukan pada pengenalan bahasa. Baris teknisi seluruhnya benar; kesalahan terbesar ada pada baris perlu_ditinjau (tiga ke resepsionis, satu ke teknisi) dan baris resepsionis (dua ke teknisi).

Sebelas keluhan salah. Tujuh di antaranya berada pada 24 keluhan ambigu sehingga hanya 17 yang benar, dan empat sisanya adalah keluhan berlabel perlu_ditinjau yang diprediksi masuk departemen tertentu. Lima prediksi dengan keyakinan minimal 0,85 tetap salah. Sebaliknya, 56 keluhan jelas atau salah ketik dan 5 pujian semu semuanya benar, sehingga kelemahan bukan pada ejaan atau ragam bahasa.

: Analisis kesalahan klasifikasi

| Jenis kesalahan | Jumlah | Penjelasan |
| --- | ---: | --- |
| Salah pada keluhan ambigu | 7 | Dari 24 keluhan ambigu, 17 benar; kesalahan muncul saat satu keluhan menyentuh beberapa departemen. |
| Perlu Ditinjau diprediksi ke departemen | 4 | Keluhan lintas departemen dipetakan ke departemen yang paling dekat secara harfiah. |
| Keyakinan tinggi tetapi salah | 5 | Prediksi dengan keyakinan minimal 0,85 tetap salah; baris ini tumpang tindih dengan dua baris di atas. |

Pola ini menjelaskan mengapa verifikasi petugas tetap diperlukan. Literatur adopsi AI di perhotelan menempatkan rasa kendali dan kejelasan peran sebagai penentu penerimaan petugas [@kumawat2025]; karena itu rekomendasi model diperlakukan sebagai usulan yang dapat dikoreksi, sedangkan keputusan akhir dipegang petugas. Dari sisi tata kelola risiko, kesalahan yang tersisa perlu dipetakan, diukur, dan dikelola, sehingga angka akurasi saja tidak memadai [@tabassi2023]. SmartGuest sudah menerjemahkan sebagian prinsip itu: kegagalan layanan menjadi antrean Perlu Ditinjau, koreksi tercatat beserta alasannya, dan keluhan berisiko tinggi tetap menuju Duty Manager. Pembatasan laju permintaan dan pengujian pada data nyata belum tertangani, dan keduanya dicatat sebagai keterbatasan.

# PENUTUP

## Kesimpulan

Pertama, SmartGuest Complaint berhasil diimplementasikan sebagai aplikasi web yang menyatukan jalur tamu melalui QR dan jalur petugas, dengan kategori serta departemen terisi otomatis dan tiga status yang konsisten. Pengujian black box menjalankan 30 skenario dan seluruhnya lulus, termasuk penolakan masukan, pembatasan perpindahan status, dan kegagalan layanan model.

Kedua, klasifikasi mencapai akurasi 89,00% atau 89 dari 100 keluhan dengan macro-F1 0,8889, abstain operasional 3,75%, latensi p50 888 ms, dan p95 1.295 ms. Kinerja terbaik ada pada kebersihan dengan F1 0,9500, sedangkan resepsionis dan perlu_ditinjau berada di 0,8205. Sebelas kesalahan yang tersisa terkonsentrasi pada keluhan ambigu dan pada batas antara perlu_ditinjau dan departemen.

Ketiga, kegagalan klasifikasi tidak menghilangkan keluhan karena setiap kegagalan berakhir sebagai Perlu Ditinjau menuju Duty Manager. Koreksi petugas tercatat beserta alasannya, sehingga tanggung jawab akhir tetap berada pada manusia dan setiap perubahan kategori dapat ditelusuri.

## Keterbatasan

- Dataset berisi 100 keluhan sintetis dengan label dari satu penulis dan tanpa anotator kedua, sehingga sebagian label pada item ambigu dapat diperdebatkan dan hasilnya belum mewakili populasi keluhan nyata.
- Belum ada pembatasan laju permintaan pada login, pencatatan, maupun klasifikasi, sehingga permintaan berulang masih dapat diterima tanpa hambatan.
- Pengujian berjalan pada satu mesin dan satu basis data, tanpa uji beban maupun konkurensi, dan tampilan belum diuji pada perangkat mobile fisik atau hasil cetak QR.
- Tingkat keyakinan model bukan probabilitas terkalibrasi, sehingga nilai tinggi tidak dapat dipakai sebagai ambang untuk melewati verifikasi petugas.

## Saran

- Memakai data keluhan nyata dengan anotator ganda dan ukuran kesepakatan, agar angka evaluasi lebih representatif dan dapat dibandingkan antarsubtipe keluhan.
- Menambahkan contoh kasus batas pada prompt, khususnya untuk keluhan lintas departemen, agar kesalahan di sekitar resepsionis, teknisi, dan perlu_ditinjau berkurang.
- Menambahkan pembatasan laju, kebijakan retensi data pribadi, serta pengujian beban sebelum aplikasi dipublikasikan, dan menguji pemindaian QR pada perangkat fisik.

<!-- section: back -->
