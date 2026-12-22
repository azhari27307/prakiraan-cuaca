# Laporan Pengujian Black-Box: WeatherNow

- **Metode:** Black-Box Testing (pengujian positif dan negatif)
- **Lingkungan:** Server lokal (`npm run dev`)
- **Versi online:** https://skycast-id.vercel.app/
- **Penguji:** Azhari Ahmad Fauzani/2406107
- **Tanggal pengujian:** 22/12/2026

## Tabel Hasil Pengujian

| ID | Fitur Diuji | Jenis | Skenario & Data Uji | Hasil Diharapkan | Hasil Aktual | Status |
|----|-------------|-------|---------------------|------------------|--------------|--------|
| TC-01 | Halaman Utama | Positif | Membuka aplikasi | Halaman tampil tanpa error | Sesuai harapan | PASS |
| TC-02 | Cari Kota Valid | Positif | Mencari "Bandung" | Data cuaca Bandung tampil | Sesuai harapan | PASS |
| TC-03 | Kota Tidak Ditemukan | Negatif | Mencari "xyzabc123" | Muncul pesan kota tidak ditemukan | Sesuai harapan | PASS |
| TC-04 | Input Kosong | Negatif | Menekan cari tanpa mengisi kota | Muncul peringatan atau pencarian tidak diproses | Sesuai harapan | PASS |
| TC-05 | Tanpa Internet | Negatif | Memutus jaringan lewat DevTools (Offline), lalu mencari kota | Muncul pesan error, aplikasi tidak crash | Sesuai harapan | PASS |
| TC-06 | Responsivitas | Positif | Membuka tampilan ukuran ponsel (lebar 375 px) | Tata letak rapi tanpa geser ke samping | Sesuai harapan | PASS |
| TC-07 | Satuan Suhu | Positif | Menekan °F lalu °C | Angka suhu berubah sesuai satuan | Sesuai harapan | PASS |
| TC-08 | Lokasi Saat Ini | Positif | Menekan tombol lokasi dan mengizinkan akses | Cuaca lokasi pengguna tampil | Sesuai harapan | PASS |
| TC-09 | Izin Lokasi Ditolak | Negatif | Menekan tombol lokasi lalu menolak akses | Muncul pesan, aplikasi tidak crash | Sesuai harapan | PASS |
| TC-10 | Grafik 24 Jam | Positif | Menggeser atau mengetuk titik pada grafik | Jam, suhu, dan peluang hujan tampil | Sesuai harapan | PASS |
| TC-11 | Prakiraan 7 Hari | Positif | Membuka salah satu baris hari | Detail hari tersebut tampil | Sesuai harapan | PASS |

## Kesimpulan

| Total Skenario | PASS | FAIL | Persentase Keberhasilan |
|----------------|------|------|-------------------------|
| 11 | [isi] | [isi] | [PASS / 11 x 100%] |

## Catatan Perbaikan Bug

Tidak ditemukan bug pada pengujian di server lokal.