# phising-tracker
# Link Phishing Tracker

Link Phishing Tracker adalah aplikasi web untuk memeriksa dan menganalisis potensi ancaman phishing atau tautan berbahaya secara real-time sebelum diklik. Proyek ini menggabungkan antarmuka web ringan dengan alur kerja otomatis berbasis n8n, kecerdasan buatan (AI Agent), serta penyimpanan riwayat pemindaian terpusat di Supabase.

🔗 Live Demo: [https://arthurrozi04-dot.github.io/phising-tracker/](https://arthurrozi04-dot.github.io/phising-tracker/)


## Fitur Utama
- Analisis Tautan Real-Time: Mengevaluasi struktur URL, indikasi typosquatting, domain mencurigakan, dan pola serangan phishing menggunakan AI.
- Skor Risiko & Klasifikasi Otomatis: Mengelompokkan hasil pemindaian ke dalam status Aman, Mencurigakan, atau Berbahaya lengkap dengan persentase tingkat risiko.
- Otomatisasi Workflow (n8n): Memproses permintaan analisis dari frontend ke model AI dan database secara otomatis melalui Webhook.
- Pencatatan Riwayat (Supabase & Local Storage):Menyimpan log setiap tautan yang diperiksa ke database PostgreSQL di Supabase sekaligus menampilkan riwayat cepat di browser beserta fitur pencarian, filter status, dan ekspor CSV.

Cara Penggunaan
1. Buka halaman web Link Phishing Tracker.
2. Tempelkan tautan (URL) yang ingin diperiksa pada kolom input (atau gunakan tombol Paste).
3. Klik Analisis Link dan tunggu beberapa detik hingga hasil evaluasi serta skor keamanan muncul.
4. Klik Detail pada tabel riwayat untuk membaca laporan analisis lengkap atau gunakan tombol CSV untuk mengunduh laporan pemindaian.

