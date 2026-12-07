# Isiin Markets

Dashboard token ISI untuk tugas Blockchain Business Design, Group 5, Telkom University. Tampilan terinspirasi halaman aset CoinMarketCap dengan identitas Isiin.

## Fitur

- Dashboard responsif dengan tema gelap.
- Grafik harga dan FDV simulasi dengan pilihan rentang waktu.
- Watchlist tersimpan di browser.
- Tokenomics dan roadmap sesuai whitepaper.
- Simulator escrow: 70% responden, 30% platform, refund jawaban gagal.
- Koneksi MetaMask opsional untuk menampilkan alamat publik; tanpa transaksi.
- Profil tim dan PDF whitepaper serta business design.

## Jalankan lokal

Tidak membutuhkan instalasi dependency atau proses build.

```bash
python -m http.server 3000 --directory public
```

Buka http://localhost:3000. Jika memakai Node.js, cek sintaks dengan:

```bash
npm run check
```

## Push ke GitHub

1. Ekstrak ZIP, lalu buka terminal di folder `isiin-github` (folder yang berisi README ini).
2. Buat repository kosong di GitHub dengan nama `isiin-markets`. Jangan tambahkan README, license, atau gitignore di GitHub karena file lokal sudah tersedia.
3. Jalankan perintah berikut. Ganti `USERNAME` dengan username GitHub kamu.

```bash
git init -b main
git add .
git commit -m "Initial Isiin Markets website"
git remote add origin https://github.com/USERNAME/isiin-markets.git
git push -u origin main
```

Jika Git meminta identitas, atur nama dan email GitHub kamu dengan `git config user.name` dan `git config user.email`, lalu ulangi commit. Autentikasi push mengikuti GitHub credential manager di komputermu; jangan masukkan token ke source code.

## Deploy ke Vercel

1. Pilih Add New → Project di Vercel dan import repository `isiin-markets`.
2. Gunakan pengaturan berikut:

| Pengaturan | Nilai |
| --- | --- |
| Framework Preset | Other |
| Root Directory | `./` |
| Build Command | Kosong / tidak perlu build |
| Output Directory | `public` |
| Environment Variables | Tidak diperlukan |

3. Klik Deploy. Vercel akan menyediakan alamat `.vercel.app`; nama akhir bergantung pada ketersediaan dan konfigurasi proyek.

`vercel.json` sudah mengatur output directory dan clean URLs. Push berikutnya ke branch production akan memicu deployment melalui integrasi GitHub–Vercel.

## Struktur

- `public/index.html`: struktur dan styling dashboard.
- `public/app.js`: grafik, watchlist, simulator, dan koneksi wallet.
- `public/whitepaper.pdf`: whitepaper yang diberikan tim.
- `public/business-design.pdf`: business design yang diberikan tim.
- `vercel.json`: konfigurasi deploy.

## Status data dan verifikasi

Prototipe akademik, bukan penawaran token live. Grafik memakai data simulasi; Rp100 adalah harga ilustratif. Supply 100 juta ISI dan rate 330.000 ISI/ETH merupakan rancangan whitepaper. Tidak ada kontrak ISI atau escrow terdeploy yang diklaim oleh website ini.

Sintaks JavaScript, grafik desktop, pergantian rentang/FDV, hasil simulator, dan validasi input telah diperiksa. CSS mobile tersedia, tetapi pengujian browser mobile belum dilakukan.

## Tim

- Naishilla Suci Rahmadita
- Devina Sofie Nadifah
- Najla Rihhadatul Amir
- M Zayyan Ash Shadiqi

S1 ICT Business Management · Telkom University · December 2026.
