# WeatherNow

Aplikasi web untuk melihat informasi cuaca, dibangun dengan Next.js sebagai luaran Praktikum Pemrograman Web (IFRWP5151).

**Live Demo:** https://skycast-id.vercel.app/

## Fitur Utama
- Pencarian cuaca berdasarkan nama kota dan tombol lokasi saat ini
- Cuaca saat ini: suhu, kondisi, suhu terasa, kelembapan, kecepatan angin, dan waktu pembaruan
- Grafik interaktif prakiraan 24 jam beserta peluang hujan
- Prakiraan 7 hari dengan suhu minimum dan maksimum
- Pilihan satuan suhu °C atau °F
- Antarmuka responsif dengan animasi

## Tech Stack
- **Framework:** Next.js 16.4.6, React 19.3.0, TypeScript
- **Styling & UI:** Tailwind CSS 4.3.3, shadcn/ui, Lucide React
- **Animasi:** Motion
- **Sumber data cuaca:** [Isi nama API]
- **Deployment:** Vercel

## Instalasi Lokal
Membutuhkan Node.js versi 20.9 atau lebih baru.

1. Clone repositori dan masuk ke folder proyek:
   ```bash
   git clone https://github.com/USERNAME/NAMA_REPO.git
   cd NAMA_REPO
   ```
2. Instal dependensi:
   ```bash
   npm install
   ```
3. Jika API cuaca memakai API key, buat berkas `.env.local` berisi variabel yang dipakai di kode.
4. Jalankan server, lalu buka http://localhost:3000
   ```bash
   npm run dev
   ```

## Dokumentasi
- [Laporan Pengujian](TESTING.md)
- [Panduan Pengguna](docs/USER_MANUAL.md)

## Batasan Sistem
- Membutuhkan koneksi internet untuk mengambil data cuaca.
- Ketersediaan data bergantung pada penyedia API.