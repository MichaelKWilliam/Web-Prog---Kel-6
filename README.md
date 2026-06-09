# FitFlex Gym — Static Frontend (Vercel-ready)

Website gym FitFlex versi **front-end statis** yang siap di-deploy ke Vercel / GitHub Pages.

## Struktur File

```
fitflex-vercel/
├── index.html          # Halaman utama (homepage)
├── classes.html        # Daftar kelas
├── trainers.html       # Daftar trainer
├── login.html          # Halaman login (demo)
├── register.html       # Halaman pendaftaran (demo)
├── vercel.json         # Konfigurasi Vercel
├── assets/
│   ├── style.css       # CSS utama
│   └── uploads/        # Foto trainer & kelas
├── Main1.jpg
├── bicep.png
├── yoga.jpg
└── sixpack.jpg
```

## Deploy ke Vercel

1. Upload folder ini ke GitHub (repository baru atau existing)
2. Buka [vercel.com](https://vercel.com) → **Add New Project**
3. Import repository GitHub kamu
4. Biarkan semua setting default → klik **Deploy**
5. Selesai! Website langsung bisa diakses.

## Catatan Penting

Versi ini adalah **front-end statis** — cocok untuk demo / presentasi.

Fitur yang **berjalan** di versi ini:
- ✅ Halaman utama, kelas, trainer
- ✅ Navigasi & mobile menu
- ✅ Animasi scroll & hover
- ✅ Tampilan gambar trainer dan kelas

Fitur yang **tidak aktif** (perlu server PHP + MySQL):
- ❌ Login / Register (menyimpan data)
- ❌ Booking kelas
- ❌ Admin panel
- ❌ Upload foto

Untuk versi lengkap dengan backend, gunakan file PHP asli dan deploy ke server yang mendukung PHP + MySQL (misalnya: InfinityFree, 000webhost, Railway, atau VPS).
