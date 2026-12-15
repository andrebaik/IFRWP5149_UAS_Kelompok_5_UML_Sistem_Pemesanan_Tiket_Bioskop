# Deskripsi Sistem Pemesanan Tiket Bioskop (BSK)

```text
ID artefak        : K5-01
Judul             : Deskripsi Sistem Pemesanan Tiket Bioskop
Kelompok          : 5
Sumber skenario   : Disusun kelompok
Jenis/status      : Deskripsi kasus / belum divalidasi
Kakas             : Markdown
Pembuat           : Kelompok 5
Versi dan tanggal : V01 / 15-12-2026
Asumsi/pertanyaan : Autentikasi dan registrasi akun di luar cakupan; aturan lain lihat Bagian 3
Pemeriksaan       : -
Riwayat revisi    : -
```

## 1. Deskripsi Kasus

Sistem Pemesanan Tiket Bioskop (BSK) digunakan oleh sebuah bioskop yang memiliki
beberapa studio untuk menjual tiket film, baik secara daring maupun melalui loket.

Pengunjung dapat melihat daftar film yang sedang tayang beserta detailnya, serta
melihat jadwal tayang setiap film, tanpa harus masuk ke akun. Pelanggan adalah
pengunjung yang telah memiliki akun dan terautentikasi, selain dapat melihat film
dan jadwal tayang, pelanggan dapat memesan tiket.

Untuk memesan tiket, pelanggan memilih jadwal tayang lalu memilih kursi pada denah
studio. Sistem memeriksa ketersediaan kursi sebelum menyimpan pemesanan. Jika semua
kursi yang dipilih masih tersedia, sistem menyimpan pemesanan berstatus Menunggu
Pembayaran dan menahan kursi tersebut selama 15 menit. Pelanggan kemudian membayar
pesanan melalui Layanan Pembayaran pihak ketiga. Pada rincian tagihan, pelanggan
dapat memasukkan kode promo untuk mendapatkan potongan harga. Jika pembayaran
berhasil, status pemesanan menjadi Lunas dan sistem menerbitkan e-tiket berisi kode
pemesanan. Jika batas waktu terlewati sebelum pembayaran berhasil, pemesanan menjadi
Kedaluwarsa dan kursinya dilepas kembali. Pelanggan dapat melihat riwayat pemesanan
beserta e-tiketnya.

Kasir melayani pembeli yang datang langsung ke loket. Kasir memilih jadwal tayang
dan kursi sesuai permintaan pembeli, sistem memeriksa ketersediaan kursi, lalu kasir
menerima pembayaran tunai atau kartu debit; sistem mencatat penjualan dan mencetak
tiket. Sebelum pelanggan daring memasuki studio, kasir memvalidasi e-tiket
berdasarkan kode pemesanan; e-tiket yang sudah divalidasi tidak dapat digunakan lagi.

Admin bioskop mengelola data film dan jadwal tayang. Pengelolaan jadwal tayang
terdiri atas tiga bentuk khusus: menambah, mengubah, dan menghapus jadwal tayang.
Manajer bioskop melihat laporan penjualan tiket per periode. Dua use case utama,
Pesan Tiket dan Bayar Pesanan, ditunjukkan realisasinya oleh collaboration yang
bersesuaian.

## 2. Kebutuhan

| ID | Kebutuhan |
|---|---|
| BSK-R01 | Pengunjung dapat melihat daftar film yang sedang tayang beserta detailnya. |
| BSK-R02 | Pengunjung dapat melihat jadwal tayang film beserta studio, harga, dan jumlah kursi tersedia. |
| BSK-R03 | Pelanggan, sebagai Pengunjung yang telah memiliki akun, juga dapat melihat daftar film dan jadwal tayang. |
| BSK-R04 | Pelanggan dapat memesan tiket dengan memilih jadwal tayang dan kursi; sistem memeriksa ketersediaan kursi sebelum menyimpan pemesanan. |
| BSK-R05 | Pelanggan dapat membayar pesanan melalui Layanan Pembayaran; pembayaran yang berhasil menerbitkan e-tiket. |
| BSK-R06 | Pelanggan dapat menggunakan kode promo pada rincian tagihan jika memilihnya. |
| BSK-R07 | Pelanggan dapat melihat riwayat pemesanan beserta e-tiketnya. |
| BSK-R08 | Kasir dapat menjual tiket kepada pembeli di loket; sistem memeriksa ketersediaan kursi sebelum mencatat penjualan. |
| BSK-R09 | Kasir dapat memvalidasi e-tiket pelanggan sebelum pelanggan memasuki studio. |
| BSK-R10 | Admin bioskop dapat mengelola data film. |
| BSK-R11 | Admin bioskop mengelola jadwal tayang dalam tiga bentuk khusus: tambah, ubah, dan hapus jadwal tayang. |
| BSK-R12 | Manajer bioskop dapat melihat laporan penjualan tiket per periode. |
| BSK-R13 | Model menunjukkan collaboration yang merealisasikan Pesan Tiket dan Bayar Pesanan. |

## 3. Batas Sistem dan Aturan

### Batas sistem
- Sistem melayani satu bioskop yang memiliki beberapa studio; setiap studio memiliki
  denah kursi tetap.
- Sistem mencatat dan menyediakan informasi. Pemrosesan dana dilakukan oleh Layanan
  Pembayaran; sistem hanya mengirim permintaan pembayaran dan mencatat hasilnya.
- Selain Pengunjung, setiap pengguna telah terautentikasi dan memiliki hak akses
  sesuai peran. Login dan registrasi akun tidak dimodelkan sebagai use case.
- Perubahan status pemesanan menjadi Kedaluwarsa dijalankan otomatis oleh sistem
  berdasarkan waktu, sehingga tidak dimodelkan sebagai use case.
- Di luar cakupan: registrasi akun, pembatalan pesanan dan pengembalian dana
  (refund), penjualan makanan/minuman, pengelolaan studio dan denah kursi,
  pengelolaan kode promo, serta pengelolaan akun pegawai. Data studio, kursi, dan
  kode promo dianggap sudah tersedia.

### Aturan pemesanan dan pembayaran
- Satu pemesanan berlaku untuk satu jadwal tayang dan memuat 1 sampai 6 kursi.
- Pemesanan dan penjualan hanya dapat dilakukan untuk jadwal tayang yang belum dimulai.
- Kursi dinyatakan tersedia jika belum dimiliki tiket yang sudah terbit dan tidak
  sedang ditahan pemesanan lain yang berstatus Menunggu Pembayaran.
- Pemesanan daring yang berhasil disimpan berstatus Menunggu Pembayaran, bukan
  langsung Lunas. Kursinya ditahan selama 15 menit sejak pemesanan disimpan.
- Jika batas waktu 15 menit terlewati sebelum pembayaran berhasil, sistem mengubah
  status pemesanan menjadi Kedaluwarsa dan melepas kursinya.
- Pembayaran yang gagal tidak mengubah status pemesanan; pelanggan dapat mencoba
  lagi selama batas waktu belum terlewati.
- E-tiket terbit hanya setelah pembayaran berhasil.
- Kode promo hanya berlaku untuk pemesanan daring, maksimal satu kode per
  pemesanan, dan tidak menjadi syarat keberhasilan pembayaran. Kode yang tidak sah
  (tidak dikenal, masa berlakunya habis, atau kuotanya habis) ditolak tanpa
  membatalkan pembayaran.
- Penjualan di loket dibayar langsung secara tunai atau kartu debit, dicatat Lunas
  tanpa masa tahan kursi, dan tiketnya dicetak.

### Aturan validasi e-tiket
- E-tiket divalidasi dengan kode pemesanan, hanya pada tanggal jadwal tayangnya, dan
  hanya satu kali. Setelah divalidasi, seluruh tiket pada pemesanan tersebut
  berstatus Sudah Digunakan.

### Aturan pengelolaan data
- Jadwal tayang hanya dapat dibuat untuk film berstatus Sedang Tayang.
- Jadwal tayang tidak boleh bentrok dengan jadwal lain di studio yang sama; jam
  selesai dihitung dari jam mulai ditambah durasi film.
- Jadwal tayang yang sudah memiliki pemesanan (Menunggu Pembayaran atau Lunas) tidak
  dapat diubah maupun dihapus.
- Data film yang sudah memiliki jadwal tayang tidak dapat dihapus; film yang sudah
  tidak diputar cukup diubah statusnya menjadi Tidak Tayang.
- Laporan penjualan hanya menghitung pemesanan berstatus Lunas.

## 4. Identifikasi Aktor

| Aktor | Jenis | Kedudukan | Tujuan terhadap sistem |
|---|---|---|---|
| Pengunjung | Primer | Aktor umum | Melihat daftar film dan jadwal tayang tanpa akun. |
| Pelanggan | Primer | Aktor khusus dari Pengunjung | Memesan tiket, membayar pesanan (dengan atau tanpa kode promo), serta melihat riwayat pemesanan dan e-tiket; mewarisi kemampuan Pengunjung. |
| Kasir | Primer | Aktor tersendiri | Menjual tiket di loket dan memvalidasi e-tiket. |
| Admin Bioskop | Primer | Aktor tersendiri | Mengelola data film dan jadwal tayang. |
| Manajer Bioskop | Primer | Aktor tersendiri | Melihat laporan penjualan tiket. |
| Layanan Pembayaran | Sekunder (sistem eksternal) | Aktor tersendiri | Memproses pembayaran daring dan mengirimkan hasilnya ke sistem. |

Catatan: pembeli yang datang ke loket tidak dijadikan aktor karena tidak
berinteraksi langsung dengan sistem; interaksinya dijalankan oleh Kasir.

## 5. Katalog Use Case

| ID | Nama use case | Aktor terkait | Kebutuhan | Peran dalam model |
|---|---|---|---|---|
| BSK-UC01 | Lihat Daftar Film | Pengunjung (diwarisi Pelanggan) | BSK-R01, BSK-R03 | Fungsi utama pengunjung |
| BSK-UC02 | Lihat Jadwal Tayang | Pengunjung (diwarisi Pelanggan) | BSK-R02, BSK-R03 | Fungsi utama pengunjung |
| BSK-UC03 | Pesan Tiket | Pelanggan | BSK-R04 | Fungsi utama pelanggan; direalisasikan BSK-CO01 |
| BSK-UC04 | Periksa Ketersediaan Kursi | - (disertakan UC03 dan UC08) | BSK-R04, BSK-R08 | Perilaku yang disertakan UC03 dan UC08 |
| BSK-UC05 | Bayar Pesanan | Pelanggan; Layanan Pembayaran | BSK-R05 | Fungsi utama pelanggan; direalisasikan BSK-CO02 |
| BSK-UC06 | Gunakan Kode Promo | Pelanggan | BSK-R06 | Tambahan bersyarat pada UC05 |
| BSK-UC07 | Lihat Riwayat Pemesanan | Pelanggan | BSK-R07 | Fungsi utama pelanggan |
| BSK-UC08 | Jual Tiket di Loket | Kasir | BSK-R08 | Fungsi utama kasir |
| BSK-UC09 | Validasi E-Tiket | Kasir | BSK-R09 | Fungsi utama kasir |
| BSK-UC10 | Kelola Data Film | Admin Bioskop | BSK-R10 | Fungsi utama admin |
| BSK-UC11 | Kelola Jadwal Tayang | Admin Bioskop | BSK-R11 | Use case umum |
| BSK-UC12 | Tambah Jadwal Tayang | Admin Bioskop (melalui UC11) | BSK-R11 | Use case khusus dari UC11 |
| BSK-UC13 | Ubah Jadwal Tayang | Admin Bioskop (melalui UC11) | BSK-R11 | Use case khusus dari UC11 |
| BSK-UC14 | Hapus Jadwal Tayang | Admin Bioskop (melalui UC11) | BSK-R11 | Use case khusus dari UC11 |
| BSK-UC15 | Lihat Laporan Penjualan | Manajer Bioskop | BSK-R12 | Fungsi utama manajer |

## 6. Relasi pada Model

### Asosiasi aktor
| Aktor | Use case yang terhubung langsung |
|---|---|
| Pengunjung | BSK-UC01, BSK-UC02 |
| Pelanggan | BSK-UC03, BSK-UC05, BSK-UC06, BSK-UC07 |
| Layanan Pembayaran | BSK-UC05 |
| Kasir | BSK-UC08, BSK-UC09 |
| Admin Bioskop | BSK-UC10, BSK-UC11 |
| Manajer Bioskop | BSK-UC15 |

### Include
- BSK-UC03 Pesan Tiket «include» BSK-UC04 Periksa Ketersediaan Kursi
- BSK-UC08 Jual Tiket di Loket «include» BSK-UC04 Periksa Ketersediaan Kursi

Alasan: pemeriksaan kursi selalu dijalankan sebagai bagian validasi pemesanan maupun
penjualan, dan perilaku yang sama dipakai oleh dua use case sehingga cukup
didefinisikan sekali.

### Extend
- BSK-UC06 Gunakan Kode Promo «extend» BSK-UC05 Bayar Pesanan
- Extension point: Rincian tagihan tampil.
- Kondisi: [pelanggan memasukkan kode promo].
- Alasan: pembayaran tetap dapat berhasil tanpa kode promo.

### Generalization aktor
Pengunjung adalah aktor umum; Pelanggan adalah aktor khusus yang mewarisi kemampuan
melihat daftar film dan jadwal tayang. Asosiasi ke BSK-UC01 dan BSK-UC02 digambar
satu kali dari Pengunjung dan tidak digambar ulang dari Pelanggan. Garis
generalization ditarik dari Pelanggan dengan segitiga kosong menunjuk Pengunjung.

### Generalization use case
BSK-UC11 Kelola Jadwal Tayang adalah use case umum dengan tiga use case khusus:

| ID | Use case khusus | Perilaku pembeda |
|---|---|---|
| BSK-UC12 | Tambah Jadwal Tayang | Menghasilkan jadwal tayang **baru**; tidak boleh bentrok dengan jadwal lain di studio yang sama. |
| BSK-UC13 | Ubah Jadwal Tayang | Menghasilkan jadwal tayang yang **berubah**; hanya untuk jadwal tanpa pemesanan dan perubahan tidak boleh menimbulkan bentrok. |
| BSK-UC14 | Hapus Jadwal Tayang | Menghasilkan jadwal tayang yang **terhapus**; hanya untuk jadwal tanpa pemesanan. |

Panah generalization dari UC12, UC13, dan UC14 mengarah ke UC11 dengan segitiga
kosong di sisi UC11. Admin Bioskop hanya dihubungkan ke UC11.

### Collaboration
| ID | Nama collaboration | Use case yang direalisasikan |
|---|---|---|
| BSK-CO01 | Pesan Tiket | BSK-UC03 Pesan Tiket |
| BSK-CO02 | Bayar Pesanan | BSK-UC05 Bayar Pesanan |

## 7. Status Data Utama

| Data | Status | Arti |
|---|---|---|
| Pemesanan | Menunggu Pembayaran | Pemesanan daring tersimpan; kursi ditahan maksimal 15 menit. |
| Pemesanan | Lunas | Pembayaran daring berhasil atau penjualan loket tercatat; tiket terbit. |
| Pemesanan | Kedaluwarsa | Batas waktu pembayaran terlewati; kursi dilepas. |
| Tiket | Aktif | Tiket sudah terbit dan belum digunakan. |
| Tiket | Sudah Digunakan | E-tiket telah divalidasi kasir. |
| Film | Sedang Tayang | Tampil pada daftar film dan dapat dibuatkan jadwal tayang. |
| Film | Tidak Tayang | Tidak tampil pada daftar film dan tidak dapat dibuatkan jadwal tayang baru. |

Perubahan status pemesanan daring: Menunggu Pembayaran → Lunas (pembayaran berhasil)
atau Menunggu Pembayaran → Kedaluwarsa (batas waktu terlewati). Penjualan di loket
langsung tercatat Lunas.
