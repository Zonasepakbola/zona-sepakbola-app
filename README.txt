ZONA SEPAK BOLA 2.0 — PETUNJUK PEMASANGAN

Paket ini adalah upgrade untuk repository GitHub Pages yang sudah dipakai.

CARA UPDATE DARI HP ANDROID:
1. Ekstrak ZIP ini.
2. Buka repository GitHub kamu: zona-sepakbola-app.
3. Hapus/ganti file lama index.html, manifest.json, sw.js, dan icon.svg dengan file baru dari ZIP.
4. Upload file baru ke root repository (jangan upload folder ZIP).
5. Tekan Commit changes.
6. Tunggu GitHub Pages selesai deploy.
7. Buka website, lalu di Chrome pilih muat ulang. Jika tampilan lama masih tersimpan, tutup aplikasi dan buka lagi; service worker akan memperbarui cache.

CATATAN PENTING:
- Berita otomatis diambil dari Blogger: https://www.zonasepakbola.online/feeds/posts/default
- Jadwal dan klasemen Liga Indonesia belum diisi angka rekaan. Feed Blogger belum menyediakan data jadwal/klasemen terstruktur. Butuh API/sumber resmi yang stabil untuk otomatisasi.
- Notifikasi versi ini memeriksa feed setiap 5 menit saat halaman aplikasi sedang terbuka dan izin notifikasi diberikan. Ini bukan push notification server yang berjalan terus di latar belakang.
- Slot iklan yang terlihat hanya placeholder. PWA/website memakai Google AdSense, bukan AdMob. AdMob untuk aplikasi Android native. Iklan baru aktif setelah akun disetujui dan kode publisher/unit iklan resmi dipasang. Jangan menaruh ID iklan palsu.
