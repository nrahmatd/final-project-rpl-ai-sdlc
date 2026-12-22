# POS Toko Hard Ground

Template repo untuk membangun aplikasi kasir Android bersama Antigravity. Gambar rancangannya sudah tersedia di `design/`. Tugas kalian mengisi file `.md` untuk setiap fitur, lalu membangunnya.

Alurnya mengikuti [The AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook). Rancangannya berasal dari skripsi Nur Rahmat Dwi Riyanto, STMIK AMIKOM Purwokerto, 2018.

## Isi repo

| Lokasi | Isi |
|---|---|
| [`design/`](design/README.md) | Use case, architecture, ERD, sequence, dan mockup |
| [`intent/_template/`](intent/_template) | `intent.md`, `spec.md`, dan `plan.md` kosong beserta petunjuk pengisian |
| [`intent/contoh-nota-digital/`](intent/contoh-nota-digital) | Contoh yang sudah diisi |
| [`AGENTS.md`](AGENTS.md) | Aturan proyek yang otomatis dibaca Antigravity |
| [`REVIEW.md`](REVIEW.md) | Aturan review kode |
| [`lessons.md`](lessons.md) | Catatan bug dan pelajarannya |

## Yang diisi untuk setiap fitur

Salin folder `intent/_template/` menjadi `intent/nama-fitur/`, lalu kerjakan berurutan. Petunjuk pengisiannya ada di dalam file sebagai komentar `<!-- -->`, jadi buka lewat editor, bukan pratinjau.

| Urutan | File | Pertanyaan yang dijawab | Ditulis oleh | Disetujui oleh |
|---|---|---|---|---|
| 1 | `intent.md` | Apa masalahnya, dan hasil apa yang diinginkan? | Mahasiswa, dibantu agent | Product owner |
| 2 | `spec.md` | Sistem harus berperilaku seperti apa? | Agent, dari `intent.md` dan `design/` | Product owner |
| 3 | `plan.md` | File apa yang berubah, dan bagaimana membuktikannya? | Agent, dikoreksi programmer | Programmer |
| 4 | Test dan kode | Apakah kriteria di spec terpenuhi? | Agent, diawasi programmer | Test harus lulus |
| 5 | Pull request | Ada bug, celah keamanan, atau yang tidak sesuai spec? | Agent memakai `REVIEW.md` | Teman satu tim |

Product owner adalah anggota tim yang mewakili kebutuhan toko. Perannya boleh bergantian per fitur.

**Commit setiap file setelah disetujui, sebelum lanjut ke langkah berikutnya.** Riwayat commit menunjukkan apa yang dibuat agent dan apa yang kalian koreksi.

Yang diisi sekali di awal: bagian bertanda `(isi)` di `AGENTS.md`. Yang diisi saat ada bug: `lessons.md`.

## Prompt untuk setiap langkah

Ganti `nama-fitur` dengan nama folder kalian.

**1. Intent**

```text
Bantu aku menyusun intent/nama-fitur/intent.md. Ajukan pertanyaan satu per satu
tentang masalah, pengguna, hasil yang diinginkan, batasan, dan ukuran suksesnya.
Jangan menulis file sebelum pertanyaanmu selesai kujawab. Jangan membahas cara membuat kodenya.
```

**2. Spec**

```text
Baca intent/nama-fitur/intent.md dan gambar yang terkait di design/.
Tulis intent/nama-fitur/spec.md mengikuti bagian yang ada di file itu.
Kalau gambar saling bertentangan atau ada yang tidak jelas, tulis di "Perlu perhatian".
Jangan menebak dan jangan menulis kode.
```

**3. Plan**

```text
/plan Baca intent.md dan spec.md di intent/nama-fitur/. Buat rencana berisi file yang berubah,
urutan kerja, risiko, dan bukti. Setelah kusetujui, simpan ke intent/nama-fitur/plan.md.
```

**4. Test dan kode**

```text
Kerjakan intent/nama-fitur/plan.md. Tulis test dari kriteria penerimaan di spec.md lebih dulu,
pastikan gagal, lalu tulis kodenya sampai lulus. Jangan mengubah test supaya lulus.
```

**5. Review**

```text
Review perubahan di branch ini mengikuti REVIEW.md. Jangan mengubah kode.
```
