Aplikasi web Sistem Informasi & Manajemen Wisata untuk Alby Tour and Travel yang melayani paket wisata area Jawa Timur dan sekitarnya (Malang & Batu, Gunung Bromo, Banyuwangi, Kediri & Blitar, Pacitan & Jogjakarta, serta Wisata Religi / Ziarah Wali). Aplikasi ini menyediakan halaman publik untuk pelanggan dan dashboard admin terproteksi kata sandi dengan dukungan penyimpanan lokal (localStorage) maupun integrasi Google Sheets melalui Google Apps Script.
Fitur Utama

1. Portal Publik (Pelanggan)

Hero & Pencarian Cepat: Filter paket wisata berdasarkan wilayah destinasi, durasi perjalanan (1 Hari, 2H1M, 3H2M), dan kata kunci obyek wisata.

Katalog Paket Wisata & Rundown: Menampilkan foto destinasi, nama paket, jadwal keberangkatan, fasilitas, harga per pax, detail rundown lengkap, serta akses cepat ke formulir pemesanan.

Formulir Pemesanan Online: Menghitung estimasi total biaya secara otomatis (Harga per Pax × Jumlah Pax), menerbitkan kode booking unik (format ALBY-XXXX), dan menyediakan tombol konfirmasi otomatis ke WhatsApp admin.

Galeri Dokumentasi & Testimoni: Menampilkan momen perjalanan dan ulasan pelanggan.

2. Dashboard Admin (Terproteksi Kata Sandi)

Ringkasan KPI: Menampilkan total pesanan, pesanan terkonfirmasi/lunas, total peserta (Pax), dan total omzet pendapatan.

Manajemen Pemesanan & Dokumen: Pencarian dan filter status (Pending, DP / Uang Muka, Lunas, Selesai, Dibatalkan), pembaruan status, serta pratinjau dan unduh Invoice / Kwitansi dan Surat Jalan / E-Ticket berformat A4 PDF.

CRUD Paket Wisata: Menambah, mengubah, dan menghapus paket wisata beserta harga, fasilitas, foto, dan rundown.

Laporan Keuangan & Laba Rugi: Filter periode (Semua Waktu, Hari Ini, Bulan Berjalan, Tahun Berjalan, Rentang Tanggal Kustom) dan paket wisata, pencatatan biaya operasional (BBM & Tol, Sewa Armada, Tiket Wisata, Konsumsi & Hotel, Fee Driver & Guide), perhitungan laba bersih, grafik Chart.js, serta ekspor ke Excel (.xlsx) dan PDF.

Social Media Publisher: Generator poster/flyer promosi berbasis HTML5 <canvas> dengan watermark Alby Tour & Travel, publikasi ke galeri web, generator caption & hashtag otomatis, penyalinan teks, serta tombol berbagi ke WhatsApp, Facebook, Telegram, X, Instagram, dan TikTok.

Struktur Berkas

index.html — Antarmuka web lengkap (HTML, Tailwind CSS, JavaScript, Chart.js, SheetJS/XLSX, dan html2pdf.js).

Code.gs — Skrip backend Google Apps Script untuk menghubungkan aplikasi dengan Google Sheets.

README.md — Dokumentasi penggunaan dan panduan instalasi.

Cara Menjalankan & Instalasi

Mode Lokal (Tanpa Backend)

Tempatkan index.html di direktori utama (root) repositori atau folder lokal Anda (misalnya di GitHub Pages agar dapat diakses melalui tautan seperti https://nyo0707.github.io/ALBYTRAVEL/).

Buka index.html melalui browser atau tautan situs yang sudah aktif. Data awal tersimpan otomatis di localStorage browser.

Untuk mengakses Dashboard Admin, klik Admin Login pada bilah navigasi dan masukkan kata sandi bawaan: alby2026.

Integrasi Database Google Sheets (Code.gs)

Buat Google Spreadsheet baru di Google Drive Anda.

Buka Ekstensi (Extensions) → Apps Script, hapus kode bawaan, lalu salin seluruh isi Code.gs dan simpan.

Jalankan fungsi setupSheets sekali untuk membuat empat tab secara otomatis:

Paket_Wisata

Data_Pesanan

Biaya_Operasional

Galeri_Sosmed

Klik Terapkan (Deploy) → Deployment baru (New deployment), pilih tipe Aplikasi Web (Web app), atur Who has access menjadi Siapa saja (Anyone), lalu terapkan dan salin URL Web App.

Di Dashboard Admin aplikasi web, klik Koneksi Google Sheets, tempelkan URL Web App tersebut, lalu klik Simpan & Hubungkan.

Catatan Keamanan & Konfigurasi

Kata sandi admin (ADMIN_PASS), nomor WhatsApp tujuan (ADMIN_WA_NUMBER), serta informasi kontak dan rekening pada index.html dapat disesuaikan langsung di bagian konfigurasi skrip sebelum dipublikasikan ke 
