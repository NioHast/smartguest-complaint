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
