# Test Scenario — NFR-KZKS-005: Keandalan dan Ketersediaan

- **Acuan Requirement:** [NFR-KZKS-005-KEANDALAN-DAN-KETERSEDIAAN/nfr.md](../../../01-requirements/non-functional/NFR-KZKS-005-KEANDALAN-DAN-KETERSEDIAAN/nfr.md)
- **Alat Bantu:** Uptime monitoring probe, prosedur backup/restore basis data, fault injection

## Daftar Skenario Pengujian

| ID Uji | NFR Terkait | Metode | Langkah Pengujian | Kriteria Lulus (Pass Criteria) |
|---|---|---|---|---|
| `TS-R1` | `NFR-R1` | `T` | Pantau ketersediaan endpoint aplikasi melalui *uptime probe* setiap 1 menit selama periode evaluasi/staging. | Persentase ketersediaan &ge; 99% (total waktu henti tidak melebihi batas SLA). |
| `TS-R2` | `NFR-R2` | `D` | Lakukan simulasi penghapusan data uji, lalu jalankan prosedur pemulihan dari cadangan otomatis harian terakhir. | Pemulihan selesai dalam waktu &le; 4 jam (RTO) dan data kembali sesuai titik cadangan &le; 24 jam (RPO). |
| `TS-R3` | `NFR-R3` *(Usulan)* | `T` | Hentikan layanan basis data sementara, lalu akses kalkulator dan halaman riwayat dari peramban. | Sistem menampilkan pesan gangguan ramah pengguna tanpa *stack trace* dan mencatat error pada log server. |
