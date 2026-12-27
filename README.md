# Orbit Desktop

**Seluruh pasar, dalam satu pandangan.**

Orbit adalah aplikasi charting untuk Windows. Susun watchlist lintas pasar, bandingkan saham dengan indeks acuannya, lalu tandai level harga yang perlu dipantau.

[**Unduh Orbit untuk Windows x64**](https://github.com/SuryaAssistant/orbit-desktop/releases/latest) · [Catatan rilis](https://github.com/SuryaAssistant/orbit-desktop/releases) · [Laporkan masalah](https://github.com/SuryaAssistant/orbit-desktop/issues)

![Orbit Midnight menampilkan IHSG, indikator dan watchlist](ihsg.png)

*Contoh tampilan Orbit Midnight. Angka dalam gambar bukan data terkini.*

## Orbit Desktop v0.1.4

- Toolbar memenuhi lebar layar saat masuk fullscreen melalui tombol atau F11. Saat keluar, ruang untuk kontrol jendela kembali seperti semula.
- Jika pemeriksaan pembaruan terkena batas API GitHub (HTTP 403), Orbit mencoba halaman rilis publik. Jika halaman rilis terbuka, pilih installer di bagian **Assets**.

Pengguna v0.1.3 yang mengalami HTTP 403 dapat [mengunduh installer v0.1.4 langsung](https://github.com/SuryaAssistant/orbit-desktop/releases/download/v0.1.4/Orbit.Setup.0.1.4.exe). Tutup Orbit sebelum memasang pembaruan.

## Instalasi

1. Buka [rilis terbaru](https://github.com/SuryaAssistant/orbit-desktop/releases/latest) dan unduh installer Orbit Setup berformat .exe.
2. Periksa SHA-256 file dengan PowerShell. Sesuaikan nama file jika versi berubah.

   ~~~powershell
   Get-FileHash "$HOME\Downloads\Orbit.Setup.0.1.4.exe" -Algorithm SHA256
   ~~~

3. Cocokkan hasilnya dengan [catatan rilis v0.1.4](https://github.com/SuryaAssistant/orbit-desktop/releases/tag/v0.1.4). Versi 0.1.4 belum ditandatangani secara digital. Jangan jalankan file jika nilainya berbeda.
4. Jalankan installer dan ikuti petunjuknya. Python dan Node.js sudah disertakan.

Gunakan Windows x64 dengan koneksi internet untuk harga, berita, dan pemeriksaan pembaruan.

## Mulai dalam lima langkah

1. **Pilih pasar.** Klik ticker di kiri atas, cari simbol seperti IHSG, BBCA, AAPL atau BTCUSDT, lalu pilih penyedia data.
2. **Susun watchlist.** Klik tanda plus pada hasil pencarian. Seret simbol untuk mengubah urutan.
3. **Bandingkan tren.** Gunakan Series Compare untuk melihat pergerakan dua aset. [Lihat contoh AAPL dan S&P 500](compare.png).
4. **Tandai chart.** Pilih alat gambar di kiri. Tahan Ctrl untuk menempelkan titik ke harga OHLC. Klik indikator terpasang untuk mengubah pengaturan atau gunakan ikon mata untuk menyembunyikannya.
5. **Pasang alert.** Pilih kondisi dan harga. Biarkan Orbit terbuka agar pemantauan berjalan.

Tema Orbit Midnight, Original, dan Daylight dapat dipilih dari bar atas. Preferensi dan gambar tersimpan lokal di profil aplikasi.

## Data dan batasan

- Ketersediaan data, keterlambatan, dan riwayat harga berbeda menurut penyedia. Periksa status di dekat ticker.
- Beberapa indikator dapat ditumpuk pada chart harga. Satu panel osilator aktif dalam satu waktu.
- BTC.D dan USDT.D menggunakan data berkala. USDT.D dihitung dari estimasi rasio kapitalisasi USDT terhadap total pasar kripto.

## Pembaruan dan bantuan

Orbit memeriksa GitHub Releases saat dibuka dan setiap enam jam. Klik nomor versi di samping logo untuk memeriksa secara manual. Jika versi baru tersedia, unduh installer dan tutup Orbit sebelum memasang pembaruan.

Saat membuat [laporan bug](https://github.com/SuryaAssistant/orbit-desktop/issues/new), cantumkan versi Orbit, versi Windows, simbol, sumber data, timeframe, serta langkah untuk mengulangi masalah. Jangan sertakan token, kredensial, atau informasi pribadi.

Repositori ini berisi halaman produk, dokumentasi publik, dan distribusi installer Orbit Desktop.
