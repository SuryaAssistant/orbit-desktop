## Orbit Desktop untuk Windows x64

Unduh **Orbit.Setup.0.1.4.exe** di bagian Assets. Python dan Node.js sudah disertakan.

### Perbaikan di v0.1.4

- **Fullscreen.** Toolbar memenuhi lebar jendela tanpa celah di sebelah kanan saat memakai tombol layar penuh atau F11. Kontrol Windows kembali saat keluar dari fullscreen.
- **Pemeriksaan pembaruan.** Jika API GitHub menolak permintaan atau kuotanya habis (HTTP 403), Orbit mencoba membaca versi dari halaman rilis publik. Pada jalur ini, pilih installer di bagian Assets untuk mengunduh.

Jika v0.1.3 menampilkan HTTP 403, unduh installer dari rilis ini secara manual lalu tutup Orbit sebelum memasangnya.

### Verifikasi installer

Installer belum ditandatangani secara digital. Ukuran file 133.034.539 byte. Jalankan perintah ini di PowerShell dari folder unduhan.

~~~powershell
Get-FileHash .\Orbit.Setup.0.1.4.exe -Algorithm SHA256
~~~

SHA-256 yang diharapkan

~~~text
443FE3D817E74025A47242AA647B388BA155B47F29A6B29DE052EB94EC01AED7
~~~

Jika hasilnya berbeda, jangan jalankan file. Untuk pembaruan, tutup Orbit terlebih dahulu. Koneksi internet diperlukan untuk data pasar. Frekuensi pembaruan bergantung pada penyedia.
