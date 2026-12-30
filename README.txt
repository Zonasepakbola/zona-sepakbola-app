ZONA SEPAK BOLA — PWA STARTER TERHUBUNG KE BLOGGER

Yang sudah ada:
- Membaca feed publik Blogger melalui JSONP (menghindari kendala CORS pada fetch biasa).
- Menampilkan judul, kategori, tanggal, thumbnail, dan isi artikel.
- Kategori Persib, Liga Indonesia, Liga Inggris, Lainnya.
- Pencarian artikel.
- Halaman detail dengan tautan ke artikel asli.
- PWA manifest dan service worker dasar agar dapat dipasang dari Chrome setelah di-host melalui HTTPS.

PENTING:
- Ini paket awal untuk diuji; tidak mengganti atau mengubah website Blogger yang sudah ada.
- Feed yang digunakan: https://www.zonasepakbola.online/feeds/posts/default
- Pastikan feed Blogger diatur agar posting dapat dibaca publik.
- Data hanya memuat maksimal 40 artikel terbaru; ubah max-results pada index.html bila perlu.
- Area iklan hanyalah placeholder. Belum ada kode AdSense/AdMob.
- Jangan menyalin foto/video yang tidak memiliki izin. Pastikan artikel dan sumber berita akurat.
- Uji feed di browser setelah hosting. Jika feed gagal karena pengaturan blog atau pembatasan browser, perlu penyesuaian.
- Untuk PWA: upload semua file ke hosting HTTPS (misalnya GitHub Pages atau Firebase Hosting), lalu buka URL hosting di Chrome Android > menu ⋮ > Tambahkan ke layar utama / Install app.
- Hosting gratis memiliki batas pemakaian dan syarat masing-masing. Hindari mengaktifkan layanan berbayar tanpa memahami biayanya.
- Google Play Store bukan bagian dari paket ini. Publikasi Android native di Play Store membutuhkan akun developer dan biaya pendaftaran.
