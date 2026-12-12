# Test Scenario — NFR-KZKS-004: Akurasi dan Integritas Perhitungan

- **Acuan Requirement:** [NFR-KZKS-004-AKURASI-DAN-INTEGRITAS/nfr.md](../../../01-requirements/non-functional/NFR-KZKS-004-AKURASI-DAN-INTEGRITAS/nfr.md)
- **Alat Bantu:** Unit test runner, lembar kasus uji acuan ahli syariah, skrip uji konkurensi

## Daftar Skenario Pengujian

| ID Uji | NFR Terkait | Metode | Langkah Pengujian | Kriteria Lulus (Pass Criteria) |
|---|---|---|---|---|
| `TS-A1` | `NFR-A1` | `T` | Jalankan paket uji otomatis terhadap seluruh kasus acuan (di bawah nisab, tepat nisab, di atas nisab, dan nilai batas) untuk zakat penghasilan dan zakat maal. | 100% kasus uji lulus; selisih hasil sistem terhadap perhitungan acuan ahli syariah tepat **Rp0**. |
| `TS-A2` | `NFR-A2` *(Usulan)* | `T` | Secara bersamaan, kirim 20 permintaan perhitungan sementara Admin mengubah nilai harga emas/nisab melalui `FR-KZKS-03`. | Setiap hasil perhitungan menggunakan dan menyimpan salinan parameter serta versi rumus yang konsisten (tidak tercampur). |
| `TS-A3` | `NFR-A3` *(Usulan)* | `I, T` | Uji batas *haul* hari ke-353, 354, dan 355 serta parameter dengan tanggal berlaku masa depan pada pergantian hari (23:59 &ndash; 00:01 WIB). | Status wajib zakat dan parameter aktif konsisten mengikuti satu standar zona waktu yang ditetapkan. |
