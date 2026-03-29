# Kalkulator MBG (Makan Bergizi Gratis) 🍽️

Sebuah aplikasi web sederhana yang berfungsi untuk mengonversi jumlah nominal uang (Rupiah) ke dalam satuan durasi waktu operasional program **Makan Bergizi Gratis (MBG)**. 

Aplikasi ini bertujuan untuk memberikan gambaran kasarnya tentang berapa lama suatu nominal uang dapat membiayai program tersebut, berdasarkan sebuah acuan ketetapan:
**Rp 1,2 Triliun = 1 Hari MBG**.

---

## 🚀 Fitur Utama

- **Konversi Otomatis / Real-Time**: Hasil perhitungan otomatis muncul seketika saat pengguna mengetik angka tanpa perlu menekan tombol submit.
- **Pemisah Ribuan Rupiah**: Ketik angka dengan mudah, aplikasi secara cerdas memisahkannya dengan titik (`Rp 3.500.000` otomatis terformat).
- **Rincian Waktu Presisi**: Menguraikan hasil dalam satuan:
  - Hari MBG
  - Jam
  - Menit
  - Detik
- **UI/UX Modern dan Dinamis**: Menggunakan desain *glassmorphism* elegan layaknya widget kalkulator premium dengan layout berorientasi *mobile*. 

## 🛠️ Teknologi yang Digunakan
Karena ini merupakan aplikasi ringan, aplikasi ini murni dibangun menggunakan:
- **HTML5** (Struktur)
- **Vanilla CSS3** (Styling, Animasi Blur/Glow, Layout)
- **Vanilla JavaScript** (Logika Matematis dan DOM Manipulation)

Tanpa perlu menginstal *library/Framework* tambahan (React, TailwindCDD, dll) apapun, sehingga dapat berjalan sangat ringan di perangkat apa pun.

## ⚙️ Logika Perhitungan Matematis

Program ini menggunakan rumus konversi sederhana di bawah ini:

1. **Hari** = `Input Rupiah` ÷ `1.200.000.000.000`
2. **Jam** = `Hari` × `24`
3. **Menit** = `Jam` × `60`
4. **Detik** = `Menit` × `60`

Sebagai contoh, untuk **Rp 3.500.000**:
- 3.500.000 ÷ 1.2 Triliun = `0,0000029167 Hari`
- Setara dengan `0,25 Detik`.

## 💻 Cara Menjalankan Aplikasi

1. *Clone* repositori ini atau *Download* file zip-nya.
2. Ekstrak folder (jika di-download berformat `.zip`).
3. Temukan file bernama `index.html`.
4. Buka file `index.html` tersebut di Browser favorit Anda (Google Chrome, Firefox, Safari, Microsoft Edge, dll).
5. Aplikasi siap digunakan!
6. Atau Kunjungi https://kalkulator-mbg.vercel.app/

---
*Didesain dan dikembangkan sebagai referensi simpel perbandingan anggaran biaya MBG.*
