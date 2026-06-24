# 🎉 Birthday Surprise — Website Ucapan Ulang Tahun Interaktif

Website satu halaman yang membawa pengunjung lewat sebuah "perjalanan" ulang
tahun: loading → konfirmasi → ucapan dengan typing effect → galeri foto →
surat digital (flipbook) → tiup lilin → kembang api finale.

## Cara Menjalankan

Tidak perlu instalasi atau build tool apa pun.

1. Buka file `index.html` langsung di browser (double click), **atau**
2. Jalankan local server sederhana agar semua fitur (terutama audio) berjalan mulus:
   ```
   cd birthday-website
   python3 -m http.server 8000
   ```
   lalu buka `http://localhost:8000` di browser.

## Struktur Folder

```
birthday-website/
├── index.html          → semua konten & struktur 7 babak
├── css/
│   └── style.css       → semua styling, tema warna, animasi
├── js/
│   └── script.js       → logika perpindahan babak, confetti,
│                          typing effect, flipbook, lilin, fireworks
├── assets/
│   ├── music.mp3       → (opsional) letakkan musik instrumental di sini
│   └── photos/         → letakkan foto asli untuk galeri di sini
└── README.md
```

## Bagian yang Mudah Diganti

| Yang ingin diganti                         | Lokasi                                                              |
|---------------------------------------------|----------------------------------------------------------------------|
| Nama penerima (typing effect)               | `js/script.js` → konstanta `RECIPIENT_NAME`                         |
| Nama penerima (judul finale)                | `index.html` → `<h2 class="finale__title">`                         |
| Jumlah lilin                                | `js/script.js` → konstanta `TOTAL_CANDLES`                          |
| Foto galeri                                 | Ganti `background` gradient placeholder `.ph-1`…`.ph-6` di `css/style.css` dengan `background-image: url('../assets/photos/namafile.jpg')`, atau tambahkan `<img>` di dalam `.polaroid__photo` pada `index.html` |
| Caption foto                                | `index.html` → tiap `<figcaption>` di bagian galeri                  |
| Isi surat (4 halaman)                       | `index.html` → bagian "SURAT DIGITAL", tiap `.page__content`        |
| Musik latar (opsional)                      | Letakkan file di `assets/music.mp3`                                  |
| Warna tema                                  | `css/style.css` → bagian `:root { ... }`                             |

## Catatan Teknis

- Tidak ada dependency eksternal selain Google Fonts (butuh koneksi internet
  untuk tampilan font terbaik; jika offline, browser otomatis memakai font
  fallback serif/sans).
- Sepenuhnya responsif: diuji untuk lebar mobile (≈360px) hingga desktop lebar.
- Menghormati preferensi `prefers-reduced-motion` pengguna.
- Semua animasi (confetti, fireworks, lilin, flipbook, typing) ditulis native
  dengan CSS + Canvas API, tanpa library tambahan.
