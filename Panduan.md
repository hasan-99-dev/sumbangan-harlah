# Sumbangan Harlah — panduan pemasangan

**Demo:** buka `index.html` bersama `config.js` dalam folder yang sama. Kata sandi demo: `admin123`. Data contoh tersimpan di browser jika diizinkan. Jangan gunakan mode demo untuk mencatat uang sungguhan. Data demo tidak dipindahkan ke Google Sheets.

## 1. Buat database privat

1. Masuk ke akun Google panitia dan buat [spreadsheet kosong](https://sheets.new). Beri nama **Sumbangan Harlah**. Biarkan akses file **Dibatasi**.
2. Pilih **Ekstensi → Apps Script**. Hapus isi editor, salin seluruh isi `Code.gs` ke editor dan simpan.
3. Di **Setelan project** (ikon roda gigi), cari **Properti skrip / Script properties**. Tambahkan `ADMIN_PASSWORD` dengan nilai kata sandi panjang dan unik (minimal 12 karakter). Simpan. Jangan memasukkan kata sandi ke GitHub atau spreadsheet. Batasi editor spreadsheet dan skrip hanya untuk pengurus tepercaya.
4. Kembali ke editor, pilih fungsi **siapkan** di bilah atas lalu klik **Jalankan**. Tinjau dan izinkan akses menggunakan akun pemilik. Pastikan tab `Sumbangan` dan `Pengaturan` muncul. Jangan menjalankan `doPost` secara manual.
5. Klik **Deploy / Terapkan → New deployment / Deployment baru**, pilih jenis **Web app / Aplikasi web**. Jalankan sebagai **Saya** dan beri akses **Siapa saja / Anyone**, termasuk pengunjung tanpa login. Klik **Deploy**. Jika pilihan ini tidak tersedia, gunakan akun yang mengizinkan akses publik.
6. Salin **URL aplikasi web** yang berakhir `/exec` (bukan `/dev`). URL menerima permintaan POST dari aplikasi, bukan halaman untuk dibuka langsung. Jika mengubah kode kemudian, pilih Kelola deployment → Edit → Versi baru → Deploy.

## 2. Hubungkan tampilan ke database

Buka `config.js` dengan editor teks, lalu masukkan URL tadi di antara tanda kutip, contoh:

```js
window.SHEETS_URL = "https://script.google.com/macros/s/ID_DEPLOYMENT_ANDA/exec";
```

Simpan. Jika URL diisi, aplikasi tidak menggunakan kata sandi atau data demo. Database baru dimulai dari Rp 0. Nama dan logo bisa diatur setelah masuk.

## 3. Terbitkan melalui GitHub Pages

1. Ekstrak ZIP. Di [GitHub](https://github.com/new), buat repositori publik misalnya `sumbangan-harlah`. Jangan unggah ZIP, kata sandi, atau file spreadsheet.
2. Pilih **Add file → Upload files**. Unggah `index.html`, `config.js` yang sudah diisi, `Lucide-LICENSE.txt` dan `Jakarta-LICENSE.txt` langsung di direktori utama. Klik **Commit changes**.
3. Di repositori buka **Settings → Pages**. Pilih **Deploy from a branch**, cabang **main**, folder **/(root)**, lalu **Save**.
4. Tunggu proses penerbitan selesai, lalu buka tautan di halaman Pages. Biasanya berbentuk `https://namaakun.github.io/sumbangan-harlah/`.

## 4. Periksa sebelum membagikan link

- Pastikan tulisan **Mode demo** sudah hilang. Klik **Login Admin** dengan kata sandi yang disimpan pada properti skrip. Klik ikon roda gigi untuk mengatur lembaga dan logo. Gunakan gambar persegi PNG atau JPG.
- Tambah satu sumbangan percobaan. Isi nominal dalam rupiah tanpa desimal. Pastikan baris muncul di spreadsheet. Buka link dari HP lain dan cek totalnya. Uji edit lalu hapus data percobaan. Klik **Keluar**.
- Pengunjung melihat data terbaru saat membuka atau memuat ulang halaman. Total mencakup seluruh sumbangan meski pencarian aktif. Jumlah penyumbang menghitung baris, bukan nama unik. Sesi admin berlaku maksimal dua jam dan perlu login ulang setelah memuat ulang.
- **Privasi:** nama, alamat dan nominal dapat dibaca siapa saja melalui halaman dan API. Minta izin penyumbang. Gunakan nama samaran bila perlu dan cukup tulis desa/kecamatan, bukan alamat rumah. Jangan menaruh informasi pribadi lain di kolom publik.
- Masukkan dan ubah data lewat panel admin, jangan mengubah struktur tab atau ID secara manual. Buat salinan cadangan berkala. Jika koneksi terputus saat menyimpan, cek spreadsheet sebelum mengulang agar tidak terjadi duplikasi.
- Jika gagal memuat, periksa URL `/exec`, akses **Anyone**, izin pemilik, dan apakah fungsi `siapkan` sudah dijalankan. Aplikasi ini ditujukan untuk kegiatan berskala kecil dan menggunakan kuota Google Apps Script.
