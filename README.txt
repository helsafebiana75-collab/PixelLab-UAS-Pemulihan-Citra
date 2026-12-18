# PixelLab — UAS Pengolahan Citra Digital

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka folder `uas_pemulihan_citra`.
3. Klik dua kali `index.html` atau buka melalui Chrome/Edge/Firefox.
4. Unggah citra utama (JPG/PNG/WEBP).
5. Pilih tab fitur, lalu klik operasi yang ingin dijalankan.
6. Untuk operasi dua citra (aritmetika, logika, histogram matching), unggah juga citra kedua.
7. Klik `Unduh Hasil PNG` untuk menyimpan hasil.

Aplikasi berjalan lokal di browser; tidak memerlukan instalasi Python atau server.

## Fitur yang tersedia
- Konversi warna: Grayscale, Biner, visualisasi komponen Hue HSV, visualisasi kanal YCbCr.
- Operasi piksel: tambah, kurang, kali, bagi; AND, OR, NOT, XOR; brightness, contrast, negative; global dan adaptive threshold.
- Histogram: grayscale, RGB, normalisasi, stretching, matching dengan citra referensi.
- Geometri: translasi, rotasi 90°, scaling 1.5×, flipping horizontal/vertikal.
- Pemulihan citra NPM 8: Salt-and-Pepper Noise, Median Filter, Mean Filter.

## Catatan akademik penting
- HSV dan YCbCr pada aplikasi ini ditampilkan sebagai visualisasi komponen, bukan tampilan tiga panel kanal terpisah.
- Adaptive threshold menggunakan rata-rata lokal lingkungan 11×11 dengan konstanta 5.
- Histogram Matching menggunakan citra kedua sebagai citra referensi.
- Median dan Mean Filter memakai kernel 3×3 atau 5×5.
- Untuk demonstrasi restorasi yang adil, setelah membuat citra noisy, terapkan Median. Untuk membandingkan Mean, kembalikan citra asli, buat noise lagi, lalu terapkan Mean. Karena noise dibuat acak, tingkat noise antar percobaan bisa sedikit berbeda.
- Aplikasi ini merupakan implementasi demonstrasi akademik. Verifikasi hasil dan jelaskan batasan tersebut saat presentasi.
