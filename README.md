# Scrape Studio

Aplikasi web React + Express untuk mengekstrak metadata, heading, teks, dan tautan dari halaman HTML publik yang diizinkan; dibekali asisten Google Gemini dan panel console/devtools persisten.

## Fitur
- Scrape URL HTTP/HTTPS: judul, deskripsi, heading, teks, tautan (maksimum 500 ditampilkan/tautan), teks dibatasi 50.000 karakter.
- Pencarian tautan, tampilan hasil, ekspor JSON. Batas ukuran halaman 5 MB dan timeout 15 detik.
- Gemini: daftar model diambil dari Gemini API bila API key tersedia; fallback model umum saat belum tersedia. AI menganalisis konteks hasil dan memberi saran.
- Console internal mempertahankan log selama sesi; pilihan buka/tutup devtools disimpan di localStorage sehingga bertahan setelah refresh. Ini panel console aplikasi (bukan akses DevTools browser ataupun injeksi Eruda ke situs eksternal).
- API key hanya disimpan server-side lewat `.env`, tidak dimasukkan ke kode frontend.

## Jalankan lokal
1. Pasang Node.js 20+ dan npm.
2. `npm install`
3. Salin `.env.example` menjadi `.env`, lalu isi `GEMINI_API_KEY` dari Google AI Studio. Tanpa key, fitur scrape tetap berfungsi dan AI menampilkan instruksi konfigurasi.
4. Terminal A: `npm run dev`
5. Terminal B: `npm run api` (skrip ini perlu ditambahkan di package.json; gunakan `node server.js` jika belum ada).
6. Buka alamat Vite yang dicetak terminal.

## Deploy di GitHub Pages (tanpa Codespaces)
1. Buat repository GitHub, unggah semua file proyek **termasuk** `.github/workflows/deploy.yml`, lalu push ke branch `main`. Jangan unggah `.env` atau API key.
2. Di GitHub buka **Settings → Pages → Build and deployment → Source**, pilih **GitHub Actions**.
3. Untuk fitur scrape dan Gemini, deploy `server.js` ke host Node.js publik (mis. Render/Railway) dan atur `GEMINI_API_KEY` sebagai secret di sana. GitHub Pages hanya menyajikan frontend; tidak dapat menjalankan Express.
4. Di repository, buka **Settings → Secrets and variables → Actions → Variables → New repository variable**. Tambahkan `VITE_API_BASE_URL` dengan URL backend HTTPS, misalnya `https://nama-layanan.onrender.com` (tanpa garis miring di akhir).
5. Push perubahan atau jalankan workflow **Actions → Deploy Scrape Studio ke GitHub Pages → Run workflow**. Setelah sukses, alamat situs ada di **Settings → Pages**.

Jika `VITE_API_BASE_URL` tidak diatur, workflow tetap menerbitkan situs, tetapi permintaan API tidak akan berfungsi di GitHub Pages. Backend harus mengizinkan CORS untuk domain GitHub Pages dan tetap menjaga `GEMINI_API_KEY` sebagai environment secret.

## Batasan & keselamatan
Scrape hanya konten publik yang Anda miliki/diizinkan. Hormati robots.txt, syarat layanan, hak cipta, rate limit, dan hukum setempat. Tidak melewati login, paywall, CAPTCHA, atau proteksi akses. Beberapa situs memblokir request server atau membuat konten via JavaScript. Endpoint demo ini ditujukan penggunaan lokal; sebelum membuka ke publik, tambahkan autentikasi, pembatasan request, serta proteksi SSRF yang lebih kuat.
