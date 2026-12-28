## Orbit Desktop 1.0.0

Buka tab **Portofolio** di samping Watchlist, lalu pilih **+ Transaksi** untuk mulai mencatat pembelian dan penjualan.

- **Portofolio lintas pasar** menampilkan nilai dalam rupiah dan dolar, komposisi aset, serta laba/rugi harian dan sejak awal.
- **Riwayat transaksi** mendukung input jumlah unit atau nominal. Orbit mencari harga dan kurs historis sesuai tanggal jika tersedia. Periksa harga eksekusi sebelum menyimpan.
- **Penanda di chart** menunjukkan pembelian, penjualan, dan garis harga rata-rata. Masing-masing tampilan bisa disembunyikan.
- **Pembaruan harga** mengambil NAB reksa dana dan kurs tanpa perlu membuka chart satu per satu. Chart cadangan BTCUSD diberi label Offline saat koneksi terputus.

Catatan transaksi disimpan lokal di perangkat. Harga dan kurs bergantung pada ketersediaan sumber data.

### Windows x64

Unduh `Orbit.Setup.1.0.0.exe`. Installer belum ditandatangani secara digital. Jalankan perintah berikut di PowerShell dan cocokkan hasilnya sebelum memasang.

~~~powershell
Get-FileHash "$HOME\Downloads\Orbit.Setup.1.0.0.exe" -Algorithm SHA256
~~~

SHA-256

~~~text
C1924C9D800A31B6A180FB1F273C4FFA927AA5294D6EC7BF3630F2CF98BC4AC4
~~~
