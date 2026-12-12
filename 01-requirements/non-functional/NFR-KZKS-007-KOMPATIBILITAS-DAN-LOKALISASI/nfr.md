# NFR-KZKS-007: Kompatibilitas dan Lokalisasi

## Informasi Umum

| Atribut | Keterangan |
|---|---|
| ID Kelompok | `NFR-KZKS-007` |
| Kategori | Kompatibilitas (Compatibility) & Lokalisasi (Localization) |
| Prioritas | Must (`NFR-L1`), Should (`NFR-C1`) |
| Business Requirement | `BR-01` |
| FR Terkait | Seluruh antarmuka web pengguna dan admin |

---

## Daftar Kebutuhan (Dari SRS v1.0)

| ID SRS | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-C1` | Kompatibilitas | Aplikasi berjalan baik di peramban (*browser*) modern | Seluruh fitur inti berfungsi tanpa error tata letak maupun fungsional pada **dua versi terbaru** Chrome, Edge, Firefox, dan Safari | Uji (`T`) | `USULAN` |
| `NFR-L1` | Lokalisasi | Bahasa antarmuka dan format mata uang | Seluruh antarmuka menggunakan Bahasa Indonesia; mata uang Rupiah (IDR); format angka menggunakan pemisah ribuan titik (`.`) | Inspeksi (`I`) | `USULAN` |
