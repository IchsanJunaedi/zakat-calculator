# Test Scenario — NFR-KZKS-002: Performa dan Kapasitas

- **Acuan Requirement:** [NFR-KZKS-002-PERFORMA/nfr.md](../../../01-requirements/non-functional/NFR-KZKS-002-PERFORMA/nfr.md)
- **Alat Bantu:** `k6` / JMeter, Lighthouse (throttling 4G)

## Daftar Skenario Pengujian

| ID Uji | NFR Terkait | Metode | Langkah Pengujian | Kriteria Lulus (Pass Criteria) |
|---|---|---|---|---|
| `TS-P1` | `NFR-P1` | `T` | Jalankan skrip beban `k6` dengan 50 *virtual users* bersamaan mengirim perhitungan zakat penghasilan dan zakat maal selama 5 menit. | Waktu respons persentil ke-95 (p95) &le; 2,0 detik; tingkat galat 0%. |
| `TS-P2` | `NFR-P2` | `T` | Isi basis data dengan 10.000 akun sintetis beserta riwayat; jalankan uji beban 100 pengguna bersamaan selama 10 menit. | Sistem stabil tanpa kehabisan memori/koneksi; p95 tetap memenuhi target yang disepakati. |
| `TS-P3` | `NFR-P3` *(Usulan)* | `T` | Ukur LCP halaman utama menggunakan Lighthouse (simulasi jaringan 4G); uji endpoint riwayat &amp; log audit dengan 1.000 baris data (paginasi 20 baris). | LCP &le; 2,5 detik; respons paginasi API p95 &le; 1,0 detik. |
| `TS-P4` | `NFR-P4` *(Usulan)* | `T` | Jalankan uji lonjakan (*spike test*) 200 pengguna bersamaan selama 15 menit untuk mensimulasikan puncak trafik Ramadan. | Tingkat galat HTTP 5xx &le; 1% dan latensi pulih ke normal setelah beban turun. |
