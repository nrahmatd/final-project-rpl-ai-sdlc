# Spec: Nota digital

- **Intent:** [intent.md](intent.md)
- **Status:** contoh. Keputusan di bawah hanya untuk menunjukkan cara mengisinya.

## Rujukan rancangan

| Jenis | Gambar | Bagian yang dipakai |
|---|---|---|
| Use case | [use-case.jpg](../../design/use-case/use-case.jpg) | Pembayaran, Nota, Laporan |
| Architecture | [architecture.png](../../design/architecture/architecture.png) | Semua lapis |
| ERD | [erd.png](../../design/erd/erd.png) | `transaction_group`, `transaction`, `product`, `customer`, `user` |
| Sequence | [16-kelola-transaksi.jpg](../../design/sequence/16-kelola-transaksi.jpg) | Pesan 7 sampai 9 |
| Mockup | [14-nota.png](../../design/mockup/14-nota.png) | Seluruh dialog |

## Alur utama

1. Pembayaran berhasil disimpan.
2. Aplikasi meminta data nota ke Web API.
3. Aplikasi menampilkan nota.
4. Pengguna memilih **Cetak PDF** atau **Kirim Nota**.
5. Untuk transaksi lama, pengguna memilih transaksi di Laporan, lalu nota yang sama tampil.

## Alur gagal

- PDF gagal dibuat: muncul pesan error. Transaksi tetap tersimpan, dan nota bisa dibuka lagi dari Laporan.
- Web API tidak bisa dihubungi: muncul pesan gagal dengan tombol coba lagi.

## Data

| Isian di layar | Tabel dan kolom | Aturan |
|---|---|---|
| Tanggal | `transaction_group.transaction_date` | |
| Nota | `transaction_group.code` | |
| Nama produk | `product.name`, lewat `transaction.idproduct` | satu baris per barang |
| Harga | `transaction.sell_price` | rupiah |
| Bayar | `transaction_group.total_cash` | |
| Diskon | `transaction_group.total_discount` | |
| Kembali | `transaction_group.total_change` | |
| Customer | `customer.name`, lewat `transaction_group.idcustomer` | tanda `-` kalau kosong |
| Kasir | `user.name`, lewat `transaction_group.iduser` | |

## Kriteria penerimaan

| Kode | Kondisi atau aksi | Hasil yang diharapkan |
|---|---|---|
| AC-1 | Pembayaran berhasil | Nota tampil dengan data transaksi itu |
| AC-2 | Total 95.000, diskon 10.000, tunai 90.000 | Nota menampilkan bayar 90.000, diskon 10.000, kembali 5.000 |
| AC-3 | Transaksi berisi tiga jenis barang | Ketiganya tampil di nota |
| AC-4 | Tekan Cetak PDF | File PDF tersimpan, isinya sama dengan yang di layar |
| AC-5 | Tekan Kirim Nota | Pilihan aplikasi untuk mengirim terbuka, dengan PDF terlampir |
| AC-6 | Pilih transaksi lama di Laporan | Nota yang sama tampil |
| AC-7 | Transaksi dengan customer | Nama customer dan nama kasir tampil, bukan id-nya |
| AC-8 | Transaksi tanpa customer | Bagian customer berisi `-` |
| AC-9 | Meminta data nota tanpa login | Web API menolak |

## Perlu perhatian

| Masalah | Keputusan | Diputuskan oleh |
|---|---|---|
| Di sequence 16, "Cetak Struk" dikirim langsung dari basis data ke layar. Architecture mengharuskan lewat Web API | Ikuti architecture | contoh |
| Mockup nota hanya memuat satu nama produk, sedangkan di ERD satu `transaction_group` bisa punya banyak `transaction` | Tampilkan semua barang | contoh |
| Tabel `customer` tidak punya kolom email | Tidak menambah kolom. Pakai fitur berbagi di ponsel | contoh |

## Jawaban untuk pertanyaan terbuka di intent

1. Alamat tidak disimpan. Kasir memilih aplikasi dan penerimanya saat mengirim.
2. Bagian customer berisi `-`, sesuai mockup.
