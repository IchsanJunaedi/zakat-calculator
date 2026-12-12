# Test Scenario — NFR-KZKS-003: Kegunaan dan Aksesibilitas

- **Acuan Requirement:** [NFR-KZKS-003-KEGUNAAN/nfr.md](../../../01-requirements/non-functional/NFR-KZKS-003-KEGUNAAN/nfr.md)
- **Alat Bantu:** Browser DevTools (viewport 360 px &amp; 1366 px), `axe-core` / Lighthouse Accessibility, sesi UAT

## Daftar Skenario Pengujian

| ID Uji | NFR Terkait | Metode | Langkah Pengujian | Kriteria Lulus (Pass Criteria) |
|---|---|---|---|---|
| `TS-U1` | `NFR-U1` | `T, D` | Buka seluruh halaman aplikasi di DevTools pada lebar layar 360 px (ponsel) dan 1366 px (laptop). | Tidak ada gulir horizontal (*horizontal scroll*); seluruh tombol, form, dan tabel terbaca utuh. |
| `TS-U2` | `NFR-U2` | `T` | Masukkan nilai kosong, huruf pada kolom nominal, dan angka negatif pada formulir kalkulator zakat. | Setiap pesan galat menyebut nama kolom terkait dan alasan/format yang diharapkan. |
| `TS-U3` | `NFR-U3` | `D` | Lakukan UAT bersama 5 pengguna baru untuk menyelesaikan 1 perhitungan zakat dari halaman awal hingga hasil tampil tanpa bantuan lisan. | Seluruh 5 pengguna menyelesaikan perhitungan dalam waktu &le; 2 menit. |
| `TS-U4` | `NFR-U4` | `I, T` | Jalankan audit `axe-core`/Lighthouse Accessibility; lakukan navigasi penuh seluruh formulir hanya memakai tombol `Tab`, `Enter`, dan `Space`. | 0 pelanggaran kritis/serius WCAG 2.1 Level AA; seluruh kontrol dapat diakses lewat papan ketik. |
