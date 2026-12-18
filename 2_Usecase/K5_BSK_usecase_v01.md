# Use Case Diagram Sistem Pemesanan Tiket Bioskop (BSK)

```text
ID artefak        : K5-02
Judul             : Use Case Diagram Sistem Pemesanan Tiket Bioskop
Kelompok          : 5
Sumber skenario   : 1_Deskripsi/K5_BSK_deskripsi_sistem_v01.md
Jenis/status      : Use case diagram / belum divalidasi
Kakas             : draw.io
Pembuat           : Kelompok 5
Versi dan tanggal : V01 / 15-12-2026
Asumsi/pertanyaan : Login dan registrasi akun di luar cakupan (prasyarat, bukan use case)
Pemeriksaan       : -
Riwayat revisi    : -
```

| Berkas | Keterangan |
|---|---|
| `K5_BSK_usecase_v01.drawio` | Berkas sumber yang dapat disunting di draw.io |
| `K5_BSK_usecase_v01.png` | Hasil ekspor dari berkas sumber versi yang sama |

![Use case diagram BSK](K5_BSK_usecase_v01.png)

## Ringkasan isi diagram

| Unsur | Jumlah | Isi |
|---|---|---|
| Aktor | 6 | Pengunjung, Pelanggan, Kasir, Admin Bioskop, Manajer Bioskop, Layanan Pembayaran |
| Use case | 15 | BSK-UC01 sampai BSK-UC15 |
| Collaboration | 2 | BSK-CO01 Pesan Tiket, BSK-CO02 Bayar Pesanan |
| Hubungan | 21 | 12 association, 2 «include», 1 «extend», 1 generalization aktor, 3 generalization use case, 2 realization |

## Daftar hubungan

| No | Sumber | Hubungan | Tujuan |
|---|---|---|---|
| 1 | Pengunjung | Association | BSK-UC01 Lihat Daftar Film |
| 2 | Pengunjung | Association | BSK-UC02 Lihat Jadwal Tayang |
| 3 | Pelanggan | Generalization (segitiga kosong menunjuk aktor umum) | Pengunjung |
| 4 | Pelanggan | Association | BSK-UC03 Pesan Tiket |
| 5 | Pelanggan | Association | BSK-UC05 Bayar Pesanan |
| 6 | Pelanggan | Association | BSK-UC06 Gunakan Kode Promo |
| 7 | Pelanggan | Association | BSK-UC07 Lihat Riwayat Pemesanan |
| 8 | Layanan Pembayaran | Association | BSK-UC05 Bayar Pesanan |
| 9 | Kasir | Association | BSK-UC08 Jual Tiket di Loket |
| 10 | Kasir | Association | BSK-UC09 Validasi E-Tiket |
| 11 | Admin Bioskop | Association | BSK-UC10 Kelola Data Film |
| 12 | Admin Bioskop | Association | BSK-UC11 Kelola Jadwal Tayang |
| 13 | Manajer Bioskop | Association | BSK-UC15 Lihat Laporan Penjualan |
| 14 | BSK-UC03 Pesan Tiket | «include» | BSK-UC04 Periksa Ketersediaan Kursi |
| 15 | BSK-UC08 Jual Tiket di Loket | «include» | BSK-UC04 Periksa Ketersediaan Kursi |
| 16 | BSK-UC06 Gunakan Kode Promo | «extend» [pelanggan memasukkan kode promo], extension point *Rincian tagihan tampil* | BSK-UC05 Bayar Pesanan |
| 17 | BSK-UC12 Tambah Jadwal Tayang | Generalization → | BSK-UC11 Kelola Jadwal Tayang |
| 18 | BSK-UC13 Ubah Jadwal Tayang | Generalization → | BSK-UC11 Kelola Jadwal Tayang |
| 19 | BSK-UC14 Hapus Jadwal Tayang | Generalization → | BSK-UC11 Kelola Jadwal Tayang |
| 20 | BSK-CO01 Pesan Tiket (collaboration) | Realization → | BSK-UC03 Pesan Tiket |
| 21 | BSK-CO02 Bayar Pesanan (collaboration) | Realization → | BSK-UC05 Bayar Pesanan |

## Notasi yang dipakai

- **Association**: garis lurus tanpa kepala panah.
- **«include»**: garis putus-putus berkepala panah terbuka, menunjuk use case yang disertakan (BSK-UC04).
- **«extend»**: garis putus-putus berkepala panah terbuka, menunjuk use case dasar (BSK-UC05).
  Extension point ditulis pada kompartemen *extension points* di BSK-UC05; kondisinya
  ditulis pada catatan (note) yang dikaitkan ke panah extend.
- **Generalization**: garis utuh dengan segitiga kosong yang menunjuk unsur umum
  (Pengunjung dan BSK-UC11).
- **Realization**: garis putus-putus dengan segitiga kosong yang menunjuk use case yang
  direalisasikan; collaboration digambar sebagai elips putus-putus.
- Asosiasi warisan tidak digambar ulang: Pelanggan tidak dihubungkan langsung ke
  BSK-UC01 dan BSK-UC02, dan Admin Bioskop tidak dihubungkan langsung ke BSK-UC12
  sampai BSK-UC14.
- Aktor primer di sisi kiri dan kanan batas sistem; aktor sekunder (Layanan Pembayaran)
  di sisi kanan.

Jika diagram diubah di draw.io, ekspor ulang PNG (File → Export as → PNG) agar gambar
tetap sesuai dengan berkas sumber.
