# HorizonX Portfolio

Website portofolio statis milik **HorizonX** — Creative Full-Stack Web Developer.
Dibangun dengan HTML, CSS, dan JavaScript murni (tanpa framework dan tanpa proses build).

- Live: <https://horizon-x-dev.github.io/portofolio/>
- Repositori: <https://github.com/Horizon-X-DEV/portofolio>

## Struktur file

```text
.
├── index.html                  # struktur dan konten
├── style.css                   # seluruh tampilan (mobile-first)
├── script.js                   # navbar mobile, smooth scroll, scrollspy, reveal, tombol ke atas
├── assets/
│   ├── logo.png                # logo HorizonX (500×500)
│   ├── favicon.png             # ikon 64×64
│   ├── apple-touch-icon.png    # ikon 180×180
│   ├── fonts/                  # Poppins latin 400/500/600/700 (woff2) + lisensi OFL
│   └── icons/                  # Boxicons 2.1.4 lokal (CSS + woff2/woff) + lisensi
├── .gitignore
└── README.md
```

## Menjalankan secara lokal

Tidak ada langkah build. Cukup jalankan server statis dari folder proyek:

```bash
python -m http.server 8765
```

Lalu buka <http://localhost:8765/>. Server statis ini paling mendekati kondisi GitHub Pages.
Membuka `index.html` langsung lewat `file://` tetap berfungsi (font dan ikon termuat),
tetapi beberapa browser dapat membatasi fitur tertentu pada protokol `file://`.

## Catatan teknis

- **Tanpa backend.** Kontak memakai tautan WhatsApp dan email; tidak ada form yang
  membutuhkan server. GitHub Pages hanya melayani file statis.
- **Mobile-first.** Breakpoint utama: 600px, 640px, 720px (navbar penuh), 768px, dan 960px.
- **Aset lokal.** Font dan ikon di-host sendiri di `assets/` sehingga tidak bergantung CDN.
  Semua path relatif agar tetap berjalan di subfolder GitHub Pages (`/portofolio/`).
- **Aksesibilitas.** HTML semantik, skip link, fokus keyboard yang terlihat, kontras warna
  terjaga, dukungan `prefers-reduced-motion`, dan konten tetap tampil tanpa JavaScript.
- **Publikasi.** GitHub Pages diatur dari branch `main`, folder root (`/`).

## Kredit & lisensi

- Font [Poppins](https://fonts.google.com/specimen/Poppins) — SIL Open Font License 1.1
  (lihat `assets/fonts/OFL.txt`).
- Ikon [Boxicons](https://boxicons.com) 2.1.4 — font SIL OFL 1.1, kode MIT
  (lihat `assets/icons/LICENSE-boxicons.txt` dan `assets/icons/README.txt`).
- Proyek yang ditampilkan di bagian Projects adalah karya publik HorizonX di GitHub.
