# Dokumentasi Natal 2026

Direktori folder Google Drive per tanggal dan fotografer. Tidak perlu database,
framework, atau API key. Foto tetap tersimpan di Drive.

## Isi folder
Edit `public/folders.js` dan tambahkan baris berikut untuk setiap folder.
Ganti nama, deskripsi dan URL dengan informasi sebenarnya.
```js
window.PHOTO_FOLDERS = [
  { date: "2026-12-23", photographer: "Nama fotografer", label: "Foto ibadah", url: "https://drive.google.com/drive/folders/ID_ASLI" },
  { date: "2026-12-24", photographer: "Nama fotografer", label: "Foto ibadah", url: "https://drive.google.com/drive/folders/ID_ASLI_LAIN" }
];
```
Gunakan tanggal ISO YYYY-MM-DD. Beberapa folder boleh memiliki fotografer sama.

## Preview
Buka public/index.html di browser; tidak perlu install dependency.

## Vercel
1. Masukkan folder proyek ini ke repo GitHub baru (private disarankan).
2. Di Vercel, Add New > Project, import repo.
3. Framework Preset: Other. Build Command: kosong. Output Directory: public.
4. Deploy. Untuk memperbarui link, commit perubahan folders.js ke repo.

Dokumentasi pengaturan build: https://vercel.com/docs/builds/configure-a-build

Vercel deployment tanpa proteksi akses bisa dilihat siapa saja yang memiliki URL,
termasuk link Drive di source website. Tag noindex bukan kontrol akses.
Jangan tambahkan link yang belum disetujui untuk audiens situs. Gunakan proteksi
deployment atau akses yang sesuai jika direktori hanya untuk panitia. Izin Google
Drive asli tetap berlaku; tidak ada perubahan permission otomatis.
