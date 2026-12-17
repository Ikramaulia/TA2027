# MW 2027 · Nusantara Regas — aplikasi

Bingkai aplikasi (PWA) untuk dashboard Maintenance Window 2027. Dashboard dan datanya tetap di Google Apps Script; folder ini hanya berisi ikon, nama aplikasi dan layar pembuka.

- `index.html` — membuka dashboard layar penuh. Link dashboard ada di baris `DASHBOARD_URL`.
- `manifest.webmanifest` — nama, warna dan ikon aplikasi.
- `sw.js` — menyimpan bingkai aplikasi di perangkat supaya cepat terbuka.
- `icons/` — ikon aplikasi dan logo.

Bila deployment Apps Script diganti dengan link `/exec` baru, ubah `DASHBOARD_URL` di `index.html`.
