# RUMAHPLAN — Panduan GitHub dan Render

## Isi paket
Semua file dari ZIP sumber dipertahankan apa adanya. File tambahan:
- `render.yaml`: konfigurasi layanan web Python Flask di Render.
- `DEPLOY_GITHUB_RENDER.md`: panduan singkat deployment.

## Upload ke GitHub
1. Ekstrak ZIP ini.
2. Buka folder `rumahplan_jaringan_cpm_pert_revisi OK/proyek_rumah_flask/`.
3. Upload **isi folder `proyek_rumah_flask`** ke repository GitHub (sehingga `app.py`,
   `requirements.txt`, dan `render.yaml` berada langsung di root repository).
4. Pastikan repository berisi `app.py`, `requirements.txt`, folder `templates`,
   folder `static`, dan `proyek_rumah.db`.

## Deploy di Render
1. Masuk ke https://render.com dan hubungkan akun GitHub.
2. Pilih **New +** → **Blueprint** (atau Web Service jika membuat layanan manual).
3. Pilih repository yang sudah diunggah dan jalankan deployment.
4. Tunggu proses build dan deploy selesai. Render akan memberikan alamat `https://...onrender.com`.

## Catatan penting database
Aplikasi menggunakan SQLite (`proyek_rumah.db`) yang disimpan di folder aplikasi.
Pada layanan Render paket gratis, penyimpanan lokal bersifat sementara dan dapat
di-reset ketika instance diganti atau layanan di-deploy ulang. Artinya, perubahan
data yang dimasukkan melalui website tidak dijamin tersimpan permanen.
Untuk penyimpanan permanen diperlukan persistent disk (paket/fitur berbayar yang
mendukungnya) atau migrasi database ke layanan database terkelola.

## Yang tidak diubah
`app.py`, `proyek_rumah.db`, `requirements.txt`, seluruh template HTML, CSS, dan
JavaScript asli tetap disalin tanpa perubahan. Konfigurasi deployment hanya
ditambahkan sebagai file baru.
