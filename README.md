# JWS Wedding — GitHub Pages

Website statis HTML, CSS, dan JavaScript untuk GitHub Pages. Tidak membutuhkan Node.js, npm, build command, atau server backend.

## Isi project
- `index.html` — halaman utama
- `tentang.html` — tentang JWS Wedding
- `journey.html` — informasi Journey by JWS
- `artikel/` — halaman artikel SEO
- `privacy.html` — kerangka kebijakan privasi (wajib ditinjau sebelum publikasi)
- `assets/style.css` — desain responsif
- `assets/main.js` — navigasi mobile dan tahun otomatis
- `robots.txt`, `sitemap.xml`, `404.html`, `.nojekyll`

## Cara upload ke GitHub
1. Buat repository baru, misalnya `jws-wedding-website`.
2. Extract ZIP ini di komputer.
3. Upload **isi folder project** (bukan folder pembungkus ZIP) ke root repository.
4. Pastikan `index.html` terlihat langsung di halaman utama repository.
5. Buka **Settings → Pages**.
6. Pada **Build and deployment**, pilih **Deploy from a branch**.
7. Branch pilih `main`, folder pilih `/ (root)`, lalu Save.
8. Tunggu proses deployment selesai. Buka URL Pages yang diberikan GitHub.

## Jika memakai repository project
URL biasanya berbentuk `https://USERNAME.github.io/NAMA-REPOSITORY/`.
Semua link internal project ini menggunakan path relatif agar dapat bekerja pada URL tersebut.

## Penting sebelum website dipublikasikan
- Ganti visual gradasi portofolio dengan dokumentasi asli milik JWS. Jangan gunakan foto yang belum mendapat izin.
- Verifikasi ulang statistik, cakupan kru, detail layanan, area layanan, jam operasional, dan semua informasi komersial.
- Pastikan nomor WhatsApp, alamat, email, serta tautan sosial media benar.
- Tinjau legalitas teks kebijakan privasi dan kontrak/ketentuan yang disebutkan.
- Tambahkan foto ke `assets/images/` dan sesuaikan CSS atau HTML.
- Perbarui canonical URL jika website dipasang pada alamat GitHub Pages, bukan domain `jwswedding.com`.
- Sitemap dan canonical saat ini memakai domain utama `jwswedding.com`; ubah jika deployment hanya untuk review di GitHub Pages.
- Website ini tidak memiliki CMS/admin, database, formulir lead tersimpan, atau integrasi analytics.

## Review lokal
Bisa dibuka langsung dengan klik `index.html`, atau gunakan ekstensi Live Server di VS Code. Tidak ada langkah build.

## Catatan SEO
Title, meta description, heading, canonical, Open Graph, JSON-LD WeddingPlanner, robots.txt, dan sitemap.xml sudah disediakan sebagai fondasi. SEO bukan jaminan peringkat; lakukan verifikasi Search Console setelah domain produksi aktif.
