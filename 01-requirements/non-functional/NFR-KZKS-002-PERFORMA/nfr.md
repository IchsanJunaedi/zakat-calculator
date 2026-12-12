# NFR-KZKS-002: Performa dan Kapasitas

## Informasi Umum

| Atribut | Keterangan |
|---|---|
| ID Kelompok | `NFR-KZKS-002` |
| Kategori | Kinerja (Performance) & Kapasitas (Capacity) |
| Prioritas | Must (`NFR-P1`), Should (`NFR-P2`) |
| Business Requirement | `BR-01` |
| FR Terkait | `FR-KZKS-01`, `FR-KZKS-02`, `FR-KZKS-05`, `FR-KZKS-11` |

---

## Daftar Kebutuhan (Dari SRS v1.0)

| ID SRS | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-P1` | Kinerja | Hasil perhitungan zakat tampil cepat | Maksimal 2 detik pada persentil ke-95 (p95) dengan beban 50 pengguna bersamaan | Uji (`T`) | `DRAF` |
| `NFR-P2` | Kapasitas | Kapasitas pengguna dan data sistem | Dirancang untuk 10.000 akun dan 100 pengguna bersamaan *(angka menunggu konfirmasi stakeholder)* | Uji (`T`) | `USULAN` |

---

## Kebutuhan Tambahan (Usulan Penguatan)

| ID Usulan | Kategori | Kebutuhan | Ukuran / Kriteria Terukur | Metode Verifikasi | Status |
|---|---|---|---|---|---|
| `NFR-P3` | Kinerja | Waktu muat halaman awal dan daftar riwayat/audit | Muat halaman awal (LCP) ≤ 2,5 detik pada jaringan 4G standar; query daftar riwayat (`FR-KZKS-05`) dan log audit (`FR-KZKS-11`) mendukung paginasi dengan waktu respons API p95 ≤ 1 detik | Uji (`T`) | `USULAN BARU` |
| `NFR-P4` | Skalabilitas | Ketahanan terhadap lonjakan trafik musiman (Ramadan & akhir tahun) | Sistem mampu menangani lonjakan minimal 2× kapasitas normal (200 pengguna bersamaan) selama 15 menit tanpa tingkat galat (HTTP 5xx) melebihi 1% | Uji (`T`) | `USULAN BARU` |
