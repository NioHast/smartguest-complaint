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
