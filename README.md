# News Bot

News Bot adalah sebuah bot otomatis yang dirancang untuk memantau berita harian, merangkumnya, dan mengirimkan ringkasan tersebut ke Telegram. Aplikasi ini berfungsi sebagai asisten pribadi yang memberikan intisari informasi dari berbagai sumber, sehingga Anda dapat tetap up-to-date tanpa harus membaca setiap artikel satu per satu.

# Fitur Utama

- Otomasi Terjadwal: Menggunakan cron job untuk secara otomatis menjalankan proses pengambilan berita pada waktu yang telah ditentukan.

- Pengambilan Berita: Mengambil 10 berita teratas dan terkini dari CNN Indonesia.

- Analisis Berita dengan AI: Mengirimkan data berita ke Gemini AI untuk dianalisis dan dirangkum.

- Intisari Pintar: Gemini akan mengidentifikasi jenis berita yang paling dominan dan memberikan dua contoh berita teratas yang relevan.

- Notifikasi Telegram: Mengirimkan hasil rangkuman berupa pesan yang rapi ke Telegram melalui Telegram Bot API.

# Teknologi yang Digunakan

| Kategori              | Teknologi          | Deskripsi                                                                        |
| --------------------- | ------------------ | -------------------------------------------------------------------------------- |
| **Platform Otomasi**  | `n8n`              | Digunakan sebagai engine utama untuk mengatur alur kerja dan menjadwalkan tugas. |
| **Pemicu**            | `Cron`             | Modul yang berfungsi untuk menjalankan alur kerja secara otomatis sesuai jadwal. |
| **Sumber Data**       | `CNN Indonesia`    | Sumber berita utama yang diakses.                                                |
| **Kecerdasan Buatan** | `Gemini API`       | Digunakan untuk melakukan analisis dan merangkum isi berita.                     |
| **Destinasi**         | `Telegram Bot API` | Digunakan untuk mengirimkan hasil rangkuman ke pengguna di Telegram.             |

# Cara Kerja

Bot ini beroperasi melalui alur kerja yang terotomasi penuh di dalam n8n. Berikut adalah langkah-langkah yang dijalankan secara berurutan:

1. Pemicu Cron: Pada waktu yang telah dijadwalkan (misalnya, setiap pagi pukul 08:00), workflow akan dimulai.
2. Pengambilan Berita: Workflow akan terhubung ke situs web CNN Indonesia dan mengambil data 10 berita teratas.
3. Analisis Gemini: Data berita tersebut kemudian dikirimkan ke Gemini API dengan perintah spesifik untuk menganalisis dan merangkum:

- "Berita-berita ini kebanyakan tentang jenis apa?"
- "Berikan 2 contoh berita teratas dari data tersebut."

4. Pengiriman ke Telegram: Hasil rangkuman dari Gemini, yang berisi jenis berita dominan dan dua contoh berita, akan diformat menjadi sebuah pesan.
5. Notifikasi: Pesan yang sudah diformat akan dikirimkan ke Telegram Bot API dan diteruskan ke chat yang sudah ditentukan.

# Instalasi & Konfigurasi

Untuk menjalankan bot ini, Anda memerlukan instance n8n (bisa di-hosting sendiri atau menggunakan layanan cloud).

1. Siapkan Kredensial: Dapatkan token dan kunci API yang diperlukan:

- Gemini API Key: Token dari Google AI Studio.
- Telegram Bot Token: Buat bot baru di Telegram melalui BotFather.
- Telegram Chat ID: ID dari grup atau pengguna tempat bot akan mengirim pesan.

2. Konfigurasi di n8n: Di dalam instance n8n Anda:

- Buat kredensial baru untuk Gemini dan Telegram.
- Impor workflow bot ini (file .json dari alur kerja).
- Masukkan semua kredensial yang sudah Anda siapkan ke dalam workflow yang baru diimpor.

3. Jalankan: Atur jadwal pemicu Cron sesuai keinginan Anda dan aktifkan workflow untuk menjalankannya.
