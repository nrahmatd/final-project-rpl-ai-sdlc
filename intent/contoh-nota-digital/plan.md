# Plan: Nota digital

- **Dibuat dari:** [intent.md](intent.md) dan [spec.md](spec.md)
- **Status:** contoh. Nama file hanya ilustrasi, sesuaikan dengan teknologi kalian.
- **Prasyarat:** fitur Transaksi dan Laporan sudah selesai.

## File yang berubah

| File | Baru atau diubah | Isinya |
|---|---|---|
| `api/Controllers/NotaController.cs` | baru | Mengirim data nota berdasarkan id transaksi |
| `api/Tests/NotaTests.cs` | baru | Test untuk AC-2, AC-3, AC-7, AC-8, AC-9 |
| `android/nota/NotaScreen.kt` | baru | Dialog nota sesuai mockup |
| `android/nota/NotaPdf.kt` | baru | Membuat PDF dan membuka pilihan berbagi |
| `android/transaksi/PembayaranScreen.kt` | diubah | Membuka nota setelah pembayaran berhasil |
| `android/laporan/LaporanScreen.kt` | diubah | Membuka nota saat transaksi dipilih |

## Urutan kerja

1. Tulis test Web API dan pastikan gagal.
2. Buat endpoint nota sampai test lulus.
3. Buat dialog nota, lalu sambungkan ke pembayaran dan laporan.
4. Tambahkan pembuatan PDF, lalu tombol kirim.

## Risiko

| Risiko | Cara mengatasinya |
|---|---|
| Nota dihitung ulang dari harga produk saat ini, sehingga nota lama ikut berubah | Pakai harga yang tersimpan di `transaction`, bukan `product.price` |
| Mengambil barang satu per satu membuat nota lambat | Ambil transaksi beserta barangnya dalam satu query ORM |
| Nota dengan banyak barang terpotong di PDF | Uji dengan 30 barang |

## Bukti

| Kriteria | Bukti |
|---|---|
| AC-2, AC-3, AC-7, AC-8, AC-9 | Test Web API |
| AC-1, AC-6 | Screenshot, dibandingkan dengan `design/mockup/14-nota.png` |
| AC-4 | File PDF hasil uji |
| AC-5 | Uji manual di ponsel, screenshot pilihan aplikasi |
