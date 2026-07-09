# Permainan Tebak Angka '123'

Proyek pembelajaran sederhana untuk pemula dalam membangun Front-End Web menggunakan **HTML, CSS, dan JavaScript (Vanilla)** dengan penerapan **Web Storage (Local Storage & Session Storage)**.

## 🚀 Fitur Utama
- **Permainan Tebak Angka '123'**: Tebak kombinasi 3 angka acak dengan petunjuk interaktif.
- **Sesi & Statistik Lokal**: Menyimpan jumlah tebakan salah dalam satu sesi (`sessionStorage`) dan rekor kemenangan terbanyak serta kesalahan terbanyak sepanjang masa (`localStorage`).
- **Dashboard JSON User List**: Menambahkan user baru dan menyimpannya dalam format objek JSON yang kompleks di dalam `localStorage`.
- **Desain Modern (Glassmorphism)**: Tampilan visual bertema gelap (*Dark Mode*) dengan transisi halus dan efek kaca transparan menggunakan CSS modern.
- **Struktur Rapi**: Pemisahan berkas kode berdasarkan tipe ekstensi (`css/` untuk gaya tampilan, dan `js/` untuk fungsionalitas logika).

## 📂 Struktur Folder
```text
├── css/
│   ├── style.css           # Styling untuk halaman game
│   └── user-storage.css    # Styling untuk halaman form user
├── js/
│   ├── game.js             # Logika logika game & storage
│   └── user-storage.js     # Logika form user & JSON storage
├── index.html              # Halaman utama game
├── user-storage.html       # Halaman manajemen user
└── README.md               # Dokumentasi proyek
```

## 🛠️ Cara Menjalankan
1. Klon repositori ini atau unduh file zip-nya.
2. Buka berkas `index.html` langsung di browser pilihan Anda (Chrome, Firefox, Edge, dll.).
3. Selamat bermain dan bereksperimen!
