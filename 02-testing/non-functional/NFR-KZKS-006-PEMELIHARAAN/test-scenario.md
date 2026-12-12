# Test Scenario — NFR-KZKS-006: Pemeliharaan dan Observabilitas

- **Acuan Requirement:** [NFR-KZKS-006-PEMELIHARAAN/nfr.md](../../../01-requirements/non-functional/NFR-KZKS-006-PEMELIHARAAN/nfr.md)
- **Alat Bantu:** Lingkungan bersih (VM/container), laporan coverage CI, inspeksi log &amp; endpoint `/health`

## Daftar Skenario Pengujian

| ID Uji | NFR Terkait | Metode | Langkah Pengujian | Kriteria Lulus (Pass Criteria) |
|---|---|---|---|---|
| `TS-M1` | `NFR-M1` | `T` | Ubah harga emas melalui panel Admin (`FR-KZKS-03`), lalu langsung lakukan perhitungan baru tanpa me-restart atau men-deploy ulang aplikasi. | Perhitungan baru langsung menggunakan nilai harga emas yang baru. |
| `TS-M2` | `NFR-M2` | `D` | Minta penguji di luar tim pengembang melakukan kloning repository dan instalasi pada mesin bersih hanya berpanduan `README`. | Aplikasi berhasil dijalankan dan diakses tanpa bantuan lisan tim pengembang. |
| `TS-M3` | `NFR-M3` *(Usulan)* | `I, T` | Akses endpoint `/health` pada kondisi normal dan saat basis data mati; periksa berkas log setelah registrasi dan perhitungan. | `/health` mengembalikan status akurat; log bebas dari kata sandi, token, maupun data finansial PII. |
| `TS-M4` | `NFR-M4` *(Usulan)* | `I, T` | Jalankan perintah *test coverage* pada pipeline CI untuk modul layanan perhitungan zakat dan ketaatan syariah. | Cakupan baris/cabang pada modul rumus &ge; 95% dan seluruh pengujian lulus. |
