# Birthday Letter for Tata

Website ulang tahun sederhana berbasis HTML, CSS, dan JavaScript. Tidak membutuhkan framework atau proses build.

## Struktur folder

```text
birthday-letter/
├── index.html
├── assets/
│   ├── music.mp3
│   ├── photo1.jpg
│   ├── photo2.jpg
│   └── photo3.jpg
└── README.md
```

## Menambahkan aset

Masukkan file media milikmu ke folder `assets/` dengan nama persis:

- `music.mp3` untuk musik latar.
- `photo1.jpg`, `photo2.jpg`, dan `photo3.jpg` untuk tiga foto kenangan.

HTML sudah menunjuk ke path lokal tersebut. Jika file belum tersedia, foto menampilkan placeholder dan tombol musik tetap bisa digunakan setelah MP3 ditambahkan.

**Catatan musik:** gunakan MP3 yang kamu miliki atau punya izin untuk digunakan. Tautan YouTube bukan file MP3 dan tidak bisa langsung disimpan sebagai `assets/music.mp3`.

## Menjalankan

1. Ekstrak folder `birthday-letter`.
2. Pastikan seluruh file foto dan musik sudah berada di `assets/`.
3. Buka `index.html` dengan Chrome, atau jalankan Live Server dari VS Code.
4. Klik **Open your letter**. Browser akan mencoba memutar musik setelah interaksi tersebut. Jika belum terdengar, tekan tombol musik di kanan atas.

## Mengubah isi

Buka `index.html`, lalu cari teks yang ingin diubah. Nama penerima, surat, reminder, dan caption foto bisa diedit langsung di HTML.

## Catatan layout

Bagian empat bubble menggunakan CSS Grid dengan posisi baris dan kolom yang ditentukan secara eksplisit. Gift berada di kolom tengah dan membentang dua baris pada desktop. Pada layar kecil, gift berada di baris tengah dan membentang dua kolom. Ini menghindari auto-placement yang sebelumnya membuat kado bergeser.
