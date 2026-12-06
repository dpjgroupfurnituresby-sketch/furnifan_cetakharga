# Furnifan PWA – GitHub Pages

## Isi paket
- `index.html` – shell PWA yang memuat aplikasi Google Apps Script Furnifan.
- `manifest.json` – metadata instalasi Android/desktop.
- `sw.js` – cache shell agar halaman pembungkus dapat dibuka; tidak menyimpan data Google.
- `icon-192.png` dan `icon-512.png` – ikon aplikasi.
- `Code.gs` – perubahan kecil `doGet()` agar aplikasi Google Apps Script boleh dimuat di iframe PWA.

## 1. Perbarui Google Apps Script terlebih dahulu
1. Buka proyek Apps Script yang menghasilkan URL `/exec` di dalam `index.html`.
2. Ganti fungsi `doGet()` di `Code.gs` dengan versi pada file `Code.gs` paket ini (atau tambahkan `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` pada hasil `HtmlService.createHtmlOutputFromFile("Index")`).
3. Simpan, lalu **Deploy > Manage deployments > Edit > New version > Deploy**.
4. Pastikan akses deployment sesuai kebutuhan pengguna aplikasi (misalnya siapa saja yang memang berhak menggunakan aplikasi).

## 2. Upload ke GitHub
1. Buat repository baru, misalnya `furnifan-pwa`.
2. Upload `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, dan `icon-512.png` ke root repository.
3. Aktifkan **Settings > Pages** lalu pilih deploy dari branch `main`, folder `/ (root)`.
4. Tunggu sampai GitHub Pages memberikan alamat HTTPS, misalnya `https://USERNAME.github.io/furnifan-pwa/`.

`Code.gs` tidak perlu diunggah ke GitHub; file itu dipasang di editor Google Apps Script.

## 3. Instal di HP dan PC
- Android: buka alamat GitHub Pages melalui Chrome, lalu pilih **Install app** atau **Tambahkan ke layar utama**.
- PC: buka alamat GitHub Pages melalui Chrome atau Edge, lalu klik ikon instal di sisi kanan address bar atau pilih **Install this site as an app** dari menu browser.

## Catatan penting
- GitHub Pages harus menggunakan HTTPS agar manifest dan service worker aktif.
- Data tetap dibaca/disimpan melalui Google Apps Script dan memerlukan internet. Service worker hanya menyimpan file shell/ikon, bukan database, halaman login, atau data barang.
- Browser tertentu dapat membatasi cookie atau fitur cetak saat aplikasi berada di iframe. Jika setelah pemasangan login/cetak tidak berfungsi normal, buka URL `/exec` langsung di browser untuk pembanding; kemungkinan perlu pendekatan hosting/proxy yang berbeda.
- `ALLOWALL` memungkinkan halaman Apps Script dimuat di iframe oleh situs lain. Gunakan hanya pada deployment yang memang ingin Anda tampilkan melalui PWA dan tetap lindungi akses melalui sistem login aplikasi.
