# Administrasi-Guru
kebutuhan adminitrasi guru

# Panduan: GitHub Pages (tampilan) + Supabase (database dan login)

File: `index.html` (aplikasi), `supabase-schema.sql` (tabel dan keamanan).

## Bagian 1 - Siapkan Supabase

1. Daftar/masuk di https://supabase.com, klik **New project**. Catat kata sandi database, pilih region terdekat (mis. Singapore).
2. Buka **SQL Editor > New query**, tempel seluruh isi `supabase-schema.sql`, klik **Run**. Pastikan muncul "Success". Ini membuat 12 tabel, mengaktifkan Row Level Security, dan menutup akses untuk pengguna yang belum login.
3. Buat akun wali kelas: **Authentication > Users > Add user > Create new user**, isi email dan kata sandi kuat, centang **Auto Confirm User**.
4. **Matikan pendaftaran bebas** supaya orang lain tidak bisa membuat akun: **Authentication > Sign In / Providers > Email**, matikan **Allow new users to sign up**.
5. Ambil kunci: **Project Settings > API**. Salin **Project URL** dan kunci **anon / publishable**.
   - Kunci anon/publishable aman ditaruh di halaman web karena data dilindungi login dan RLS.
   - **Jangan pernah** memakai atau mengunggah kunci `service_role` atau `secret`.

## Bagian 2 - Isi konfigurasi

Buka `index.html` dengan editor teks, cari baris:

```
const SB={URL:'',KEY:''};
```

Ubah menjadi:

```
const SB={URL:'https://xxxx.supabase.co',KEY:'kunci-anon-anda'};
```

Jika kosong, aplikasi tetap berjalan tetapi menyimpan data hanya di browser perangkat itu.

## Bagian 3 - Unggah ke GitHub Pages

1. Di https://github.com klik **New repository**, beri nama (mis. `administrasi-kelas`). Repository publik dapat dipakai GitHub Pages gratis. Isinya hanya kode, tidak ada data siswa.
2. Klik **Add file > Upload files**, unggah `index.html`, lalu **Commit changes**.
3. Buka **Settings > Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit. Alamatnya: `https://NAMA-GITHUB.github.io/administrasi-kelas/`
5. Kembali ke Supabase: **Authentication > URL Configuration**, isi **Site URL** dengan alamat di atas.
6. Buka alamat tersebut, masuk dengan email dan kata sandi dari Bagian 1 langkah 3. Setelah itu simpan sebagai bookmark atau "Tambahkan ke layar utama" di HP.

### Domain sendiri (opsional)
**Settings > Pages > Custom domain**, isi domain Anda, lalu tambahkan rekor DNS `CNAME` ke `NAMA-GITHUB.github.io` di penyedia domain. Aktifkan **Enforce HTTPS**.

## Cara kerja dan batasan

- Setiap perubahan dikirim ke Supabase otomatis. Status tampil di pojok kanan atas ("☁ Tersimpan di Supabase").
- Data tiap akun terpisah oleh RLS, sehingga akun lain tidak bisa membaca data Anda.
- Satu akun dipakai satu orang. Jika dibuka di dua perangkat sekaligus, muat ulang halaman sebelum mengedit agar tidak menimpa perubahan.
- Paket gratis Supabase menjeda proyek yang tidak aktif sekitar 7 hari. Buka aplikasi secara berkala atau aktifkan kembali dari dashboard.
- Cadangan: menu **Cadangan Data** di aplikasi, atau **Database > Backups** di Supabase.
- Perbarui aplikasi dengan mengunggah ulang `index.html` ke repository (pastikan konfigurasi `SB` tetap terisi).

## Pemecahan masalah

| Masalah | Solusi |
|---|---|
| "Gagal masuk: Invalid login credentials" | Email/kata sandi salah, atau pengguna belum dibuat/belum Auto Confirm. |
| "Gagal memuat data: relation ... does not exist" | `supabase-schema.sql` belum dijalankan. |
| "new row violates row-level security policy" | Anda belum login, atau skema SQL tidak dijalankan sampai selesai. |
| Halaman tidak berubah setelah upload | Tunggu 1-2 menit lalu muat ulang paksa (Ctrl+F5). |
| Hanya muncul data di perangkat itu | `SB.URL` dan `SB.KEY` belum diisi. |
