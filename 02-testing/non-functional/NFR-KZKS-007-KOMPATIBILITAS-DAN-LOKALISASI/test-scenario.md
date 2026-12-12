# Test Scenario — NFR-KZKS-007: Kompatibilitas dan Lokalisasi

- **Acuan Requirement:** [NFR-KZKS-007-KOMPATIBILITAS-DAN-LOKALISASI/nfr.md](../../../01-requirements/non-functional/NFR-KZKS-007-KOMPATIBILITAS-DAN-LOKALISASI/nfr.md)
- **Alat Bantu:** Chrome, Edge, Firefox, Safari (2 versi terbaru)

## Daftar Skenario Pengujian

| ID Uji | NFR Terkait | Metode | Langkah Pengujian | Kriteria Lulus (Pass Criteria) |
|---|---|---|---|---|
| `TS-C1` | `NFR-C1` | `T` | Jalankan alur utama (kalkulator, hasil, cek ketaatan, login, admin) pada dua versi terbaru Chrome, Edge, Firefox, dan Safari. | Tidak ada error konsol fatal maupun kerusakan tata letak pada seluruh peramban target. |
| `TS-L1` | `NFR-L1` | `I` | Inspeksi seluruh label antarmuka, pesan galat, dan format angka hasil perhitungan pada seluruh halaman aplikasi. | Seluruh teks berbahasa Indonesia; nominal memakai mata uang Rupiah (IDR) dengan pemisah ribuan titik (`.`). |
