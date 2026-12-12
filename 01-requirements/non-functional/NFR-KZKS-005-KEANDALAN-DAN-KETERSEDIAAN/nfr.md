# NFR-KZKS-005: Keandalan dan Ketersediaan

## Informasi Umum

| Atribut | Keterangan |
|---|---|
| ID Kelompok | `NFR-KZKS-005` |
| Kategori | Ketersediaan (Availability) & Keandalan (Reliability) |
| Prioritas | Should |
| Business Requirement | `BR-01`, `BR-02` |
| FR Terkait | Seluruh layanan inti kalkulator dan penyimpanan riwayat |

---

## Daftar Kebutuhan (Dari SRS v1.0)

| ID SRS | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-R1` | Ketersediaan | Layanan tersedia untuk diakses pengguna | *Uptime* minimal 99% per bulan (maksimal sekitar 7,2 jam waktu henti per bulan) | Uji / Pemantauan (`T`) | `DRAF` |
| `NFR-R2` | Keandalan | Pencadangan (*backup*) dan pemulihan data | Cadangan otomatis harian; RPO (*Recovery Point Objective*) maksimal 24 jam; RTO (*Recovery Time Objective*) maksimal 4 jam | Demonstrasi (`D`) | `USULAN` |

---

## Kebutuhan Tambahan (Usulan Penguatan)

| ID Usulan | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-R3` | Toleransi Kesalahan | Penanganan galat terstruktur tanpa membocorkan detail internal | Jika basis data atau layanan internal mengalami gangguan, sistem menampilkan pesan galat ramah pengguna (bukan *stack trace* mentah) dan mencatat insiden di log server | Uji (`T`) | `USULAN BARU` |
