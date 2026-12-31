IPI MAGHFIRAH V4 — GITHUB PAGES + SUPABASE
1. Buat project di https://supabase.com/dashboard.
2. Buka SQL Editor > New query. Salin seluruh setup-supabase.sql dan Run. Jangan upload SQL ini ke repository publik: berisi kunci jawaban dan kode awal.
3. Project Settings > API Keys: salin Project URL dan anon legacy key (bukan service_role atau secret key). Isi config.js, contoh: window.PRETEST_CONFIG = {url: 'https://abc.supabase.co', key: 'ey...'};
4. Buat repository GitHub. Upload index.html, app.js, config.js, folder assets dan .nojekyll. Jangan upload setup-supabase.sql atau README.txt.
5. Settings > Pages > Deploy from a branch > main > / (root) > Save. Buka URL yang ditampilkan.
6. Kode peserta IPI-ENGLISH; admin IPI-ADM-7K9M26. Ganti kode admin sebelum publikasi lewat SQL Editor:
update pretest_private.codes set hash=extensions.crypt('GANTI_DENGAN_KODE_RAHASIA_PANJANG',extensions.gen_salt('bf')) where role='admin';
7. Uji peserta dan admin di browser berbeda. Peserta tidak diberi akses daftar hasil. Sesi tersimpan per tab; jangan tutup tab saat ujian. Hasil tersimpan di Supabase.
Catatan: SQL belum diuji pada project Supabase aktif. Kode bersama belum membatasi satu ujian per NIM; untuk produksi tambahkan pembatasan percobaan login dan akun admin individual. Jangan simpan service_role key di GitHub.
