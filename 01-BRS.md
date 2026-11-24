---
title: "Business Requirement Specification (BRS)"
subtitle: "Kalkulator Zakat dan Ketaatan Syariah"
author: "Business Analyst"
date: "Oktober 2026"
---

# 1. Informasi Dokumen

| Item | Keterangan |
|---|---|
| Nama proyek | Kalkulator Zakat dan Ketaatan Syariah |
| Versi dokumen | 0.1 (Draft) |
| Penyusun | Business Analyst |
| Status | Draft, menunggu review stakeholder |

# 2. Latar Belakang

Banyak muzaki (pembayar zakat) kesulitan menentukan apakah hartanya sudah wajib dizakati, jenis zakat apa yang berlaku, dan berapa nominal yang harus dibayarkan. Kesulitan umumnya muncul pada pemahaman nisab, haul, perubahan harga emas, serta perbedaan jenis harta (penghasilan, tabungan, emas, perdagangan, dan lainnya).

Selain perhitungan, muzaki juga membutuhkan kepastian bahwa pelaksanaan zakatnya sudah sesuai ketentuan syariah (ketaatan syariah).

# 3. Tujuan Bisnis

1. Membantu pengguna menghitung zakat secara akurat dan cepat.
2. Memberikan pengecekan kepatuhan syariah atas perhitungan dan pelaksanaan zakat.
3. Meningkatkan literasi zakat melalui penjelasan dasar hukum pada setiap hasil.
4. Mempermudah pengelola memperbarui parameter (nisab, harga emas) tanpa perubahan kode.

# 4. Ruang Lingkup (Scope)

## 4.1 Dalam lingkup (In-scope)

- Perhitungan zakat penghasilan (profesi).
- Perhitungan zakat maal: tabungan/uang, emas dan perak, perdagangan, investasi.
- Pengecekan ketaatan syariah, yaitu validasi nisab, haul, jenis harta, dan tarif, serta checklist kepatuhan zakat.
- Penjelasan dasar hukum pada setiap hasil.
- Pengelolaan parameter oleh admin (nisab, harga emas).
- Riwayat perhitungan pengguna.

## 4.2 Di luar lingkup (Out-of-scope)

- Pembayaran zakat langsung (payment gateway).
- Fatwa atau penetapan hukum baru. Sistem hanya menerapkan aturan yang sudah disahkan ahli syariah.
- Zakat fitrah, zakat pertanian, dan zakat peternakan (dapat dipertimbangkan pada fase berikutnya).

> **Asumsi scope "ketaatan syariah":** dalam proyek ini diartikan sebagai (a) validasi bahwa perhitungan sesuai kaidah fiqih zakat dan (b) checklist kepatuhan pelaksanaan zakat. Pengecekan kehalalan sumber harta tidak dicakup. *Perlu dikonfirmasi ke dosen/stakeholder.*

# 5. Stakeholder

| Stakeholder | Peran | Kepentingan |
|---|---|---|
| Muzaki (pengguna) | Pengguna utama | Mengetahui kewajiban dan nominal zakat |
| Admin | Pengelola sistem | Memperbarui nisab, harga emas, dan konten |
| Ahli syariah / dewan pengawas | Validator | Memastikan aturan dan rumus sesuai syariah |
| Lembaga amil (BAZNAS/LAZ) | Pihak eksternal | Acuan aturan dan potensi penyaluran |

# 6. Kebutuhan Bisnis (Business Requirements)

| ID | Kebutuhan Bisnis | Prioritas |
|---|---|---|
| BR-01 | Pengguna dapat mengetahui kewajiban zakatnya secara otomatis | High |
| BR-02 | Perhitungan sesuai kaidah fiqih zakat dan dapat dipertanggungjawabkan | High |
| BR-03 | Pengguna dapat mengecek kepatuhan syariah atas perhitungannya | High |
| BR-04 | Parameter zakat dapat diperbarui mengikuti perubahan harga emas | Medium |
| BR-05 | Hasil disertai penjelasan dasar hukum agar edukatif | Medium |

# 7. Asumsi, Batasan, dan Risiko

**Asumsi**

- Ahli syariah tersedia untuk mereview aturan dan rumus.
- Harga emas diinput manual oleh admin (belum otomatis dari sumber eksternal).

**Batasan**

- Mengikuti ketentuan resmi (misalnya BAZNAS dan fatwa MUI) sebagai rujukan utama.

**Risiko**

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Perbedaan pendapat antar mazhab | Hasil dianggap tidak sesuai | Tetapkan satu rujukan resmi, cantumkan sumbernya |
| Nisab berubah mengikuti harga emas | Hasil tidak akurat | Parameter dikelola admin dan diberi tanggal berlaku |
| Data keuangan pengguna bocor | Hilangnya kepercayaan | Enkripsi dan kebijakan privasi |

# 8. Kriteria Sukses

- Hasil perhitungan 100% sesuai rumus yang disahkan ahli syariah pada seluruh kasus uji.
- Pengguna dapat menyelesaikan perhitungan kurang dari 3 menit.
- Seluruh requirement berstatus disetujui stakeholder.

# 9. Persetujuan

| Nama | Peran | Tanda tangan / Tanggal |
|---|---|---|
| | Stakeholder bisnis | |
| | Ahli syariah | |
| | Dosen/Pembimbing | |
