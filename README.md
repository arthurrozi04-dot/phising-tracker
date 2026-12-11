# Link Phishing Tracker

Live Demo: https://arthurrozi04-dot.github.io/phising-tracker/

# Penjelasan Aplikasi
<img width="1917" height="1038" alt="image" src="https://github.com/user-attachments/assets/abea9c82-97a5-48e3-a785-87ee6747069b" />
*foto contoh tampilan aplikasinya 

-
Link Phishing Tracker adalah aplikasi web untuk mengecek keamanan sebuah tautan (URL) sebelum diklik. Aplikasi ini memadukan pengecekan teknis struktur URL di sisi web dengan analisis kecerdasan buatan (DeepSeek AI) melalui otomatisasi workflow n8n serta penyimpanan riwayat ke database Supabase.

# Fitur Utama
1. Auto-Connect Webhook: Langsung terhubung ke server n8n tanpa perlu konfigurasi manual.
2. Pemeriksaan 6 Parameter URL: Mengecek protokol HTTPS, ekstensi domain, kedalaman subdomain atau shortlink, pola typo-squatting, kata kunci sensitif pada path, serta penggunaan IP mentah atau port tidak standar.
3. Analisis DeepSeek AI: Memberikan evaluasi risiko dan rekomendasi keamanan tautan secara otomatis.
4. Skor & Klasifikasi Risiko: Menampilkan status Aman, Mencurigakan, atau Phishing Berbahaya beserta skor 0–100.
5. Riwayat & Ekspor Data: Menyimpan log pengecekan ke Supabase dan browser, lengkap dengan fitur pencarian, filter status, dan unduh CSV.

# Manfaat
1. Mencegah pencurian data dan kredensial dari situs phishing sebelum tautan dibuka.
2. Membantu pengguna mengenali ciri teknis tautan berbahaya dengan cepat.
3. Mendokumentasikan riwayat tautan yang pernah diperiksa secara otomatis untuk kebutuhan audit atau laporan.

# Workflow Sistem
1. Web Frontend (GitHub Pages): Pengguna memasukkan URL, sistem memeriksa 6 parameter teknis dan mengirim request GET ke n8n.
2. n8n Webhook: Menerima URL dari web dan meneruskannya ke AI Agent.
3. DeepSeek AI Agent: Menganalisis pola domain serta tingkat risiko phishing dari tautan.
4. Supabase: Menyimpan data URL, hasil analisis, dan waktu pengecekan ke database.
5. Respond to Webhook: Mengirim hasil analisis kembali ke tampilan web.

# Teknologi
Frontend: HTML5, Tailwind CSS, JavaScript (GitHub Pages)
Automation & AI: n8n, DeepSeek AI
Database: Supabase (PostgreSQL)
<img width="1917" height="970" alt="image" src="https://github.com/user-attachments/assets/9049c270-3640-40e3-b297-1f7c9d1eab25" />
*foto tabel database di supabase


