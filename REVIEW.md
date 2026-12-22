# Aturan review

Review dilakukan dalam tiga putaran.

1. **Bug:** hasil yang salah, alur gagal yang tidak ditangani, data yang tampak tersimpan padahal tidak.
2. **Keamanan:** hak akses tidak diperiksa di Web API, password tersimpan sebagai teks biasa, SQL dirangkai dari input, rahasia ikut ter-commit.
3. **Kesesuaian:** setiap kriteria di `spec.md` terpenuhi, dan perubahan sesuai dengan `plan.md` serta mockup.

## Tingkat temuan

- **Penting:** hasil salah, data rusak, celah keamanan, atau kriteria tidak terpenuhi. Harus diperbaiki sebelum merge.
- **Minor:** penamaan dan kerapian. Laporkan paling banyak lima, sisanya cukup jumlahnya.

## Jangan dilaporkan

- File hasil generate dan folder build
- Hal yang sudah diperiksa otomatis oleh formatter atau linter

## Format

| Tingkat | Putaran | File dan baris | Masalah | Saran |
|---|---|---|---|---|

Hasil review ini tidak menyetujui pull request. Persetujuan tetap dari anggota tim yang tidak menulis perubahan itu.
