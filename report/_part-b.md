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
