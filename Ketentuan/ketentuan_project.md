# [Nama Proyek Kamu]

Deskripsi singkat 2–3 kalimat tentang fungsi utama aplikasi web ini, masalah yang diselesaikan, dan teknologi utamanya (Django, Python, JavaScript, HTML/CSS).

---

## Distinctiveness and Complexity

<!--
CATATAN WAJIB (hapus komentar ini sebelum submit):
- Target panjang keseluruhan README.md: sekitar 1.000–1.500 kata.
- Bagian ini WAJIB ditulis beberapa paragraf lengkap.
- Jangan cuma menulis "proyek ini berbeda dan kompleks".
- Jelaskan secara spesifik kenapa proyek ini:
  1. Berbeda dari Project 0 (Search), Project 1 (Wiki), Project 2 (Commerce), Project 3 (Mail), Project 4 (Network), maupun proyek Pizza CS50W lama.
  2. Bukan jejaring sosial (langsung ditolak) dan bukan e-commerce (sangat dicurigai sama dengan Project 2 kecuali dijelaskan dengan sangat jelas).
  3. Lebih kompleks secara arsitektur, alur data, model database, API backend, atau interaksi JavaScript di frontend.
-->

[Paragraf 1: Jelaskan latar belakang aplikasi, tujuan utama, dan masalah yang dipecahkan.]

[Paragraf 2: Bandingkan secara langsung kenapa aplikasi ini berbeda dari kelima proyek CS50W sebelumnya.]

[Paragraf 3: Jelaskan kompleksitas teknisnya—misalnya relasi antar model Django, validasi data, endpoint API, manipulasi DOM dengan JavaScript, serta desain yang mobile-responsive.]

---

## File Structure

<!-- Jelaskan isi dan fungsi setiap file penting yang kamu buat -->

* `manage.py` — Utilitas bawaan Django untuk menjalankan server, migrasi database, dan perintah administratif lainnya.
* `requirements.txt` — Daftar seluruh package Python tambahan yang wajib diinstal agar aplikasi bisa berjalan.
* `[nama_project]/` — Folder konfigurasi utama proyek Django.
  * `settings.py` — Konfigurasi proyek, daftar aplikasi terinstal, database, dan file statis/media.
  * `urls.py` — Pemetaan URL utama ke masing-masing aplikasi.
* `[nama_app]/` — Folder aplikasi utama.
  * `models.py` — Definisi struktur tabel dan relasi database (minimal satu model Django).
  * `views.py` — Logika backend, pemrosesan request, dan endpoint API.
  * `urls.py` — Daftar rute URL khusus untuk aplikasi ini.
  * `admin.py` — Registrasi model agar bisa dikelola melalui Django Admin.
  * `templates/[nama_app]/` — File HTML untuk antarmuka pengguna (termasuk layout responsif).
  * `static/[nama_app]/` — File CSS dan JavaScript untuk styling serta interaktivitas di sisi client.
* `README.md` — Dokumentasi lengkap proyek ini.

---

## How to Run the Application

1. Pastikan **Python** sudah terinstal di perangkatmu.
2. Instal semua dependensi yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
