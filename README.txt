PANDUAN DEPLOY SEO RISZKI YUDA

Isi paket:
- index.html: halaman portofolio yang sudah ditambahkan metadata SEO dan structured data.
- robots.txt: mengizinkan crawler mengakses halaman publik dan menunjuk sitemap.
- sitemap.xml: daftar URL utama untuk ditemukan crawler.

CARA MEMASANG DI VERCEL
1. Buat salinan/backup project yang saat ini dipakai.
2. Di folder yang menjadi Root Directory project Vercel, ganti file halaman utama lama dengan index.html dari paket ini.
3. Letakkan robots.txt dan sitemap.xml pada folder publik/root yang sama dengan index.html untuk project static HTML biasa.
4. Jika project memakai framework (misalnya Next.js), jangan menimpa struktur framework: pindahkan metadata ke app/layout atau pages/_document sesuai struktur project, dan letakkan robots.txt serta sitemap.xml di folder public.
5. Commit dan push ke Git, atau deploy ulang melalui Vercel.
6. Setelah deploy, cek alamat berikut di browser:
   https://riszkiyuda.vercel.app/robots.txt
   https://riszkiyuda.vercel.app/sitemap.xml
7. Tambahkan https://riszkiyuda.vercel.app/ sebagai URL-prefix property di Google Search Console dan selesaikan verifikasi kepemilikan.
8. Di Search Console > Sitemaps, kirim: sitemap.xml
9. Di URL Inspection, periksa https://riszkiyuda.vercel.app/ lalu klik Request indexing.

CATATAN
- Paket ini tidak dapat mengirimkan situs ke Search Console atas nama pemilik. Verifikasi Google harus dilakukan dari akun Google pemilik website.
- Pengiriman sitemap dan Request indexing tidak menjamin website langsung masuk Google atau mendapat peringkat tertentu.
- Jika Root Directory project bukan folder yang sama dengan file index.html, letakkan file di direktori publik yang benar sesuai konfigurasi project.
