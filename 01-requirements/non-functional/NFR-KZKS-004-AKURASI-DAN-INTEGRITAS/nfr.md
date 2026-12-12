# NFR-KZKS-004: Akurasi dan Integritas Perhitungan

## Informasi Umum

| Atribut | Keterangan |
|---|---|
| ID Kelompok | `NFR-KZKS-004` |
| Kategori | Akurasi (Accuracy) & Integritas Data (Data Integrity) |
| Prioritas | Must |
| Business Requirement | `BR-02`, `BR-03`, `BR-04` |
| FR Terkait | `FR-KZKS-01`, `FR-KZKS-02`, `FR-KZKS-03`, `FR-KZKS-06`, `FR-KZKS-12` |
| Standar Acuan | `STD-02` (UU No. 23 Tahun 2011 dan ketentuan MUI serta BAZNAS — *perlu diverifikasi*) |
| Batasan Desain | `DC-01` (Aturan perhitungan hanya di *service* server), `DC-03` (Nilai uang memakai bilangan bulat atau desimal tepat, bukan *binary float*) |

---

## Daftar Kebutuhan (Dari SRS v1.0)

| ID SRS | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-A1` | Akurasi | Hasil perhitungan sesuai rumus yang disahkan ahli syariah | 100% kasus uji rumus lulus; selisih nominal **Rp0** terhadap perhitungan acuan ahli syariah | Uji (`T`) | `DRAF` |

---

## Kebutuhan Tambahan (Usulan Penguatan)

| ID Usulan | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-A2` | Integritas Data | Konsistensi atomik parameter dan versi rumus saat perhitungan | Satu transaksi perhitungan wajib menggunakan pasangan parameter dan versi rumus yang aktif pada satu *snapshot* waktu yang sama (tidak boleh tercampur antara parameter lama dan baru saat Admin memperbarui `FR-KZKS-03`) | Uji (`T`) | `USULAN BARU` |
| `NFR-A3` | Integritas Data | Konsistensi zona waktu untuk tanggal berlaku parameter dan haul | Seluruh pencatatan tanggal berlaku parameter (`FR-KZKS-03`), log audit (`FR-KZKS-11`), dan validasi batas haul (354 hari) menggunakan acuan zona waktu tunggal yang konsisten (WIB / `Asia/Jakarta` atau UTC terstandar) | Inspeksi & Uji (`I, T`) | `USULAN BARU` |
