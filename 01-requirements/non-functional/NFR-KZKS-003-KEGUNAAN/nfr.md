# NFR-KZKS-003: Kegunaan dan Aksesibilitas

## Informasi Umum

| Atribut | Keterangan |
|---|---|
| ID Kelompok | `NFR-KZKS-003` |
| Kategori | Kegunaan (Usability) & Aksesibilitas (Accessibility) |
| Prioritas | Must (`NFR-U1`, `NFR-U2`), Should (`NFR-U3`, `NFR-U4`) |
| Business Requirement | `BR-01`, `BR-03` |
| FR Terkait | `FR-KZKS-01` s.d. `FR-KZKS-10` |
| Standar Acuan | `STD-03` (WCAG 2.1 Level AA) |

---

## Daftar Kebutuhan (Dari SRS v1.0)

| ID SRS | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-U1` | Usability | Antarmuka dapat dipakai pada layar telepon dan laptop | Tampilan tetap utuh pada lebar layar minimal 360 px tanpa gulir horizontal (*horizontal scroll*) | Uji & Demonstrasi (`T, D`) | `DRAF` |
| `NFR-U2` | Usability | Pesan galat menjelaskan cara memperbaiki masukan | Setiap penolakan validasi menyebut nama kolom yang salah dan alasan/format yang diharapkan | Uji (`T`) | `USULAN` |
| `NFR-U3` | Usability | Pengguna baru menyelesaikan satu perhitungan tanpa bantuan | Maksimal 2 menit pada pengujian UAT dengan 5 pengguna representatif | Demonstrasi (`D`) | `USULAN` |
| `NFR-U4` | Aksesibilitas | Antarmuka memenuhi pedoman aksesibilitas | Memenuhi WCAG 2.1 Level AA untuk rasio kontras warna, label kolom formulir, dan navigasi papan ketik (*keyboard*) | Inspeksi & Uji (`I, T`) | `USULAN` |
