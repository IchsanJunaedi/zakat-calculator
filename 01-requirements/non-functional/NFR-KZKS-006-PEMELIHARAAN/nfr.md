# NFR-KZKS-006: Pemeliharaan dan Observabilitas

## Informasi Umum

| Atribut | Keterangan |
|---|---|
| ID Kelompok | `NFR-KZKS-006` |
| Kategori | Pemeliharaan (Maintainability), Observabilitas, dan Kemudahan Uji |
| Prioritas | Must (`NFR-M1`), Should (`NFR-M2`) |
| Business Requirement | `BR-04` |
| FR Terkait | `FR-KZKS-03`, `FR-KZKS-09`, `FR-KZKS-12` |
| Batasan Desain | `DC-02` (Parameter dan rujukan disimpan di basis data, bukan konstanta kode), `DC-05` (Pengembangan memakai data sintetis) |

---

## Daftar Kebutuhan (Dari SRS v1.0)

| ID SRS | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-M1` | Pemeliharaan | Parameter syariah dapat diubah tanpa mengubah kode atau menerapkan ulang aplikasi | Perubahan harga emas, nisab, atau tarif oleh Admin berlaku langsung tanpa proses *deploy* | Uji (`T`) | `DRAF` |
| `NFR-M2` | Pemeliharaan | Aplikasi dapat dijalankan dari repository hanya dengan mengikuti dokumentasi | Instalasi dan eksekusi awal berhasil dilakukan oleh orang di luar tim pengembang hanya berpanduan `README` | Demonstrasi (`D`) | `USULAN` |

---

## Kebutuhan Tambahan (Usulan Penguatan)

| ID Usulan | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-M3` | Observabilitas | Pencatatan log aplikasi dan endpoint pemeriksaan kesehatan (*health check*) | Tersedia endpoint `/health` yang mengembalikan status aplikasi & koneksi basis data; log error aplikasi terstruktur dan bebas dari data sensitif/PII pengguna | Inspeksi & Uji (`I, T`) | `USULAN BARU` |
| `NFR-M4` | Kemudahan Uji | Cakupan pengujian otomatis pada modul perhitungan syariah | *Unit test* pada layanan perhitungan zakat dan pengecekan ketaatan syariah mencapai cakupan (*coverage*) minimal 95% dan wajib lulus di pipeline CI | Inspeksi & Uji (`I, T`) | `USULAN BARU` |
