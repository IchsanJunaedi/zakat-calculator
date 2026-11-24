---
title: "Software Requirement Specification (SRS)"
subtitle: "Kalkulator Zakat dan Ketaatan Syariah"
author: "Business Analyst"
date: "Oktober 2026"
---

# 1. Pendahuluan

## 1.1 Tujuan

Dokumen ini menjelaskan kebutuhan perangkat lunak Kalkulator Zakat dan Ketaatan Syariah secara rinci sebagai acuan tim desain, pengembangan, dan pengujian. Dokumen ini diturunkan dari BRS (`01-BRS.md`).

## 1.2 Ruang Lingkup

Aplikasi menghitung zakat penghasilan dan zakat maal, mengecek kepatuhan syariah, dan menampilkan dasar hukum. Detail scope mengacu ke BRS bagian 4.

## 1.3 Definisi dan Istilah

| Istilah | Arti |
|---|---|
| Muzaki | Orang yang wajib membayar zakat |
| Mustahik | Penerima zakat |
| Nisab | Batas minimum harta yang wajib dizakati |
| Haul | Kepemilikan harta selama satu tahun hijriah |
| Zakat maal | Zakat atas harta (tabungan, emas, perdagangan, dll) |
| Zakat penghasilan | Zakat atas pendapatan/profesi |
| BRS | Business Requirement Specification |
| SRS | Software Requirement Specification |

## 1.4 Referensi

- Business Requirement Specification: `docs/01-BRS.md`
- Ketentuan BAZNAS tentang nisab dan tarif zakat (verifikasi nilai terbaru di situs resmi BAZNAS)
- Fatwa MUI terkait zakat penghasilan
- IEEE 29148 (Requirements Engineering)

# 2. Deskripsi Umum

## 2.1 Perspektif Produk

Aplikasi berbasis web yang responsif (mobile dan desktop) dengan modul kalkulator, modul ketaatan syariah, dan modul administrasi parameter.

## 2.2 Pengguna dan Peran

| Peran | Hak akses |
|---|---|
| Muzaki | Menghitung zakat, melihat dasar hukum, cek kepatuhan, riwayat (jika login) |
| Admin | Mengelola nisab, harga emas, dan konten dasar hukum |
| Ahli syariah | Mereview aturan dan rumus (di luar sistem atau akses baca) |

## 2.3 Asumsi dan Ketergantungan

- Nilai syariah (nisab setara 85 gram emas, tarif 2,5%, haul 1 tahun) disimpan sebagai parameter dan **wajib diverifikasi** ke sumber resmi sebelum rilis.
- Harga emas diinput admin.

# 3. Functional Requirements

| ID | Requirement | Prioritas | Acceptance Criteria | Ref BR |
|---|---|---|---|---|
| FR-001 | Sistem menghitung zakat penghasilan | High | Input penghasilan dan pengeluaran pokok menghasilkan nominal zakat 2,5% jika mencapai nisab | BR-01 |
| FR-002 | Sistem menghitung zakat maal (tabungan, emas, perak, investasi, perdagangan) | High | Hanya dihitung jika harta >= nisab **dan** sudah haul 1 tahun | BR-01 |
| FR-003 | Admin dapat memperbarui nisab dan harga emas | High | Perubahan langsung dipakai pada perhitungan berikutnya dan tercatat tanggal berlakunya | BR-04 |
| FR-004 | Sistem menampilkan dasar hukum pada tiap hasil | Medium | Setiap hasil menyertakan keterangan dalil/sumber | BR-05 |
| FR-005 | Sistem menyimpan riwayat perhitungan | Low | Pengguna login dapat melihat daftar perhitungan sebelumnya | BR-01 |
| FR-006 | Sistem menjalankan cek ketaatan syariah | High | Sistem memvalidasi nisab, haul, jenis harta, dan tarif, lalu menampilkan status Sesuai / Perlu Ditinjau beserta alasannya | BR-02, BR-03 |
| FR-007 | Sistem menampilkan checklist kepatuhan dan panduan penyaluran | Medium | Pengguna melihat checklist (hitung, bayar, salurkan ke lembaga resmi) dan dapat menandai selesai | BR-03 |

## 3.1 Alur Proses

### Activity Diagram: Perhitungan Zakat Maal

![Activity Diagram Hitung Zakat Maal](../diagrams/activity-hitung-zakat-maal.png)

### BPMN (notasi swimlane): Alur Perhitungan dan Kepatuhan Zakat

![BPMN Pembayaran Zakat](../diagrams/bpmn-pembayaran-zakat.png)

# 4. Non-functional Requirements

| ID | Kategori | Requirement | Ref BR |
|---|---|---|---|
| NFR-001 | Akurasi | Hasil perhitungan sesuai rumus yang disahkan ahli syariah | BR-02 |
| NFR-002 | Performance | Hasil tampil maksimal 2 detik | BR-01 |
| NFR-003 | Usability | Responsif di mobile dan desktop | BR-01 |
| NFR-004 | Security | Data keuangan pengguna dienkripsi dan tidak dibagikan ke pihak ketiga | BR-02 |
| NFR-005 | Maintainability | Parameter (nisab, tarif, haul) dapat diubah tanpa mengubah kode | BR-04 |
| NFR-006 | Availability | Uptime minimal 99% | BR-01 |

# 5. Kebutuhan Antarmuka

- **Antarmuka pengguna:** halaman kalkulator, halaman hasil dengan dasar hukum, halaman checklist kepatuhan, halaman riwayat, halaman admin parameter.
- **Antarmuka sistem:** tidak ada integrasi eksternal pada versi awal (harga emas diinput manual). Integrasi API harga emas dapat dipertimbangkan kemudian.

# 6. Lampiran: Traceability Matrix

| BR | Functional | Non-functional |
|---|---|---|
| BR-01 | FR-001, FR-002, FR-005 | NFR-002, NFR-003, NFR-006 |
| BR-02 | FR-006 | NFR-001, NFR-004 |
| BR-03 | FR-006, FR-007 | |
| BR-04 | FR-003 | NFR-005 |
| BR-05 | FR-004 | |

Daftar requirement dalam bentuk tabel juga tersedia di `data/requirements.json` dan dihasilkan menjadi `output/requirements.xlsx`.
