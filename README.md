# 👻 Game Ocong

Game Ocong adalah game berbasis web 2D interaktif bertema horor-komedi yang dikembangkan menggunakan **Phaser 3 (Arcade Physics)**. Game ini dibuat untuk memenuhi tugas **PJBL (Project Based Learning) Kelas 11 Genap**.

Pemain mengendalikan karakter Ocong untuk menghindari berbagai rintangan yang datang secara acak dengan melakukan klik/tap agar karakter tetap melayang dan tidak jatuh atau menabrak rintangan.

---

## 🎮 Cara Bermain
1. **Mulai Game**: Klik tombol **Play** pada menu utama.
2. **Kontrol**: Klik kiri mouse atau ketuk layar (tap) untuk membuat Ocong melompat/terbang ke atas.
3. **Mekanisme**: 
   - Karakter secara otomatis akan turun ke bawah karena efek gravitasi buatan.
   - Klik/tap akan menaikkan posisi karakter sebesar `200px`.
   - Hindari menabrak rintangan (`obstc`) yang muncul dari sebelah kanan.
   - Jangan biarkan karakter terbang terlalu tinggi melewati batas layar atas (`y < 50`).
4. **Skor**: Setiap rintangan yang berhasil dilewati akan menambah skor Anda sebesar `1`.
5. **High Score**: Skor tertinggi Anda akan disimpan secara otomatis di penyimpanan lokal penjelajah web (*Local Storage*).

---

## 🚀 Fitur Utama
* **Menu Utama Dinamis**: Dilengkapi dengan animasi masuk (Bounce/Elastic tweens) untuk logo dan tombol, efek transisi suara, serta animasi jalan karakter Mummy menggunakan *spritesheet*.
* **Sistem Parallax Background**: Latar belakang bergerak berlapis (`fg_loop_back` dan `fg_loop`) dengan kecepatan berbeda untuk menciptakan efek kedalaman (parallax 2D).
* **Rintangan Acak**: Rintangan muncul pada posisi tinggi (`y`) dan kecepatan bergerak yang berbeda secara dinamis.
* **Audio Interaktif**:
  - Musik latar belakang (*Ambience*) yang berputar terus-menerus (*loop*).
  - Efek suara klik acak (3 variasi klik suara berbeda) saat melompat.
  - Efek suara kematian/game over.
* **Papan Skor & High Score**: Integrasi dengan `localStorage` untuk mencatat skor terbaik.

---

## 🛠️ Teknologi yang Digunakan
* **Engine Game**: [Phaser 3](https://phaser.io/) (v3.60.0 Arcade Physics)
* **Bahasa Pemrograman**: HTML5, Vanilla JavaScript (ES6)
* **Pengelola Dependensi**: npm

---

## 📂 Struktur Proyek
```text
Game Ocong/
├── assets/                 # Aset gambar, audio, dan sprite
│   ├── audio/              # File efek suara dan BGM (.mp3)
│   ├── images/             # File gambar (background, tombol, karakter, rintangan)
│   └── sprite/             # Spritesheet animasi karakter (.png)
├── index.html              # Entry point utama game & konfigurasi Phaser
├── sceneMenu.js            # Logika menu utama dan animasi
├── scenePlay.js            # Logika utama gameplay, rintangan, dan skor
├── package.json            # Pengelola dependensi npm
└── README.md               # Dokumentasi proyek (file ini)
```

---

## 💻 Cara Menjalankan Secara Lokal

### Prasyarat
Pastikan Anda sudah menginstal [Node.js](https://nodejs.org/) di komputer Anda.

### Langkah-langkah
1. **Clone atau Unduh** repositori proyek ini.
2. Buka terminal atau Command Prompt (CMD) di direktori `Game-Ocong` tempat file ini berada.
3. Jalankan server lokal untuk menghindari isu CORS pada aset game (karena browser membatasi pemuatan file lokal `file://`):
   * Menggunakan ekstensi VS Code seperti **Live Server**.
   * Atau menggunakan server HTTP sederhana melalui Node.js / Python:
     ```bash
     # Jika menggunakan npx
     npx serve
     ```
4. Buka peramban (browser) dan akses alamat yang disediakan oleh server lokal tersebut (biasanya `http://localhost:3000` atau `http://127.0.0.1:5500`).
