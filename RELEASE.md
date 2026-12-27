## Orbit Desktop v0.1.5 untuk Windows x64

Unduh **Orbit.Setup.0.1.5.exe** di bagian Assets. Tutup Orbit sebelum memasang pembaruan.

### Satu agenda untuk seluruh daftar pantau

- **Orbit Agenda** menyatukan jadwal aset dalam daftar pantau. Buka penanda di chart untuk melihat detail, sumber, dan pilihan pengingat. Pengingat berjalan selama Orbit terbuka.
- **Kalender sesuai aset** menampilkan jadwal dividen dan estimasi laporan emiten, rapat BI, FOMC untuk saham AS dan kripto, serta pendanaan kontrak dan jatuh tempo opsi kripto jika tersedia.
- **Berita** kini punya tab tersendiri dengan estimasi nada judul. Label Bullish, Bearish, dan Netral berbasis kata kunci dan tidak memprediksi pergerakan harga.
- **IHSG** bisa dicari dengan IDX:COMPOSITE. Pilihan harian dari ANCI beralih ke Yahoo Finance.
- Orbit menampilkan ikon pembaruan di samping versi. Pilih ikon untuk memeriksa rilis terbaru.

Agenda memeriksa pembaruan setiap lima menit saat aktif. Cakupan dan waktu publikasi berbeda untuk tiap sumber. Periksa kembali jadwal pada tautan sumber.

### Verifikasi installer

Installer belum ditandatangani secara digital. Ukuran file 133,077,448 byte. Jalankan di PowerShell dari folder unduhan.

~~~powershell
Get-FileHash .\Orbit.Setup.0.1.5.exe -Algorithm SHA256
~~~

SHA-256 yang diharapkan

~~~text
F05CC25540234B68B036C6317610D32991D30BD437FD1E14D6BC709BF7B5E020
~~~

Jangan jalankan installer jika hasilnya berbeda.
