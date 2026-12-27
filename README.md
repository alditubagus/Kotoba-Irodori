# Irodori — Nyuumon, Tingkat Dasar 1, Tingkat Dasar 2

Aplikasi web (PWA) untuk menghafal kosakata Irodori Tingkat Dasar 2 (18 bab): mode hafalan, kuis pilihan ganda, daftar kata, dan progres. Tampilan gelap.

## Struktur

- `index.html` — aplikasi (HTML, CSS, JS dalam satu file)
- `data/kotoba.json` — data kata per hari
- `sw.js` — service worker (bisa dipakai offline)
- `manifest.json`, `icon.svg` — agar bisa di-install di HP

## Format data `data/kotoba.json`

```json
{
  "sets": [{ "set": 1, "total": 1000 }],
  "days": [
    {
      "day": 1,
      "set": 1,
      "words": [
        { "kanji": "穴", "kana": "あな", "arti": "lubang" }
      ]
    }
  ]
}
```

- Setiap entri `days` adalah satu bab yang berisi seluruh kata di bab tersebut (18 bab).
- Pengecoh untuk soal dibuat otomatis dari kata lain dengan panjang yang mirip.
- Semua bab selalu bisa dibuka.

## Publikasi ke GitHub Pages

1. Jalankan di folder proyek:
   ```bash
   git init
   git add .
   git commit -m "Versi awal Nihongodayo"
   git branch -M main
   git remote add origin https://github.com/alditubagus/Nihongodayo.git
   git push -u origin main
   ```
   Jika repo sudah berisi file, lakukan `git pull origin main --rebase` sebelum `push`.
2. Di GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
3. Aplikasi terbuka di `https://alditubagus.github.io/Nihongodayo/`.

## Install di HP

- **Android (Chrome):** buka link → menu ⋮ → *Install app* / *Tambahkan ke layar utama*.
- **iPhone (Safari):** buka link → tombol Share → *Add to Home Screen*.

## Update materi atau fitur

Edit file, lalu:
```bash
git add .
git commit -m "Tambah kotoba hari 2"
git push
```
Buka ulang aplikasi; data terbaru akan muncul saat online.

## Membuka hari

Semua hari terbuka sejak awal, dan bisa dikerjakan dalam urutan apa pun.

## Buku

- Irodori Nyuumon: 18 bab, 1065 kata
- Irodori Tingkat Dasar 1: 18 bab, 1008 kata
- Irodori Tingkat Dasar 2: 18 bab, 1697 kata

Setiap bab berisi seluruh kata dalam bab itu. Dropdown dikelompokkan per buku.
