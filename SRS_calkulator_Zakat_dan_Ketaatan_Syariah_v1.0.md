# **Software Requirements Specification (SRS)** 

**Kalkulator Zakat dan Ketaatan Syariah (KZKS)** 

[Nama Penulis], Business Analyst 

25 November 2026 

Table of Contents 

|Riwayat Revisi...............................................................................................................................................................1|
|---|
|1. Pendahuluan..............................................................................................................................................................1|
|1.1 Purpose (Tujuan)...............................................................................................................................................1|
|1.2 Scope (Ruang Lingkup)...................................................................................................................................1|
|1.3 Product perspective (Perspektif Produk).................................................................................................1|
|1.4 Product functions (Fungsi Produk)............................................................................................................1|
|1.5 User characteristics (Karakteristik Pengguna).....................................................................................1|
|1.6 Limitations (Batasan)......................................................................................................................................1|
|1.7 Assumptions and dependencies (Asumsi dan Ketergantungan).....................................................1|
|1.8 Apportioning of requirements (Prioritas Kebutuhan)........................................................................1|
|2. References (Referensi)...........................................................................................................................................1|
|3. Specific requirements (Persyaratan Spesifik)...............................................................................................1|
|3.1 External interfaces (Antarmuka Eksternal)............................................................................................1|
|3.2 Functions (Persyaratan Fungsional).........................................................................................................1|
|3.3 Usability requirements (Persyaratan Kegunaan).................................................................................1|
|3.4 Performance requirements (Persyaratan Kinerja)..............................................................................1|
|3.5 Logical database requirements (Persyaratan Basis Data Logis)......................................................1|
|3.6 Design constraints (Batasan Desain).........................................................................................................1|
|3.7 Standards compliance (Kepatuhan pada Standar)...............................................................................1|
|3.8 Software system attributes (Atribut Sistem Perangkat Lunak)......................................................1|
|3.9 Supporting information (Informasi Pendukung).................................................................................1|
|4. Verification (Verifikasi)........................................................................................................................................1|
|5. Appendices (Lampiran).........................................................................................................................................1|
|5.1 Glosarium istilah domain...............................................................................................................................1|
|5.2 Akronim dan singkatan..................................................................................................................................1|
|5.3 Requirements Traceability Matrix (RTM)..............................................................................................1|



|5.4 Kandidat change request...............................................................................................................................1|
|---|
|5.5 Pemetaan ke ISO/IEC/IEEE 29148..............................................................................................................1|
|5.6 Persetujuan.........................................................................................................................................................1|



|Item|Isi|
|---|---|
|Proyek|Kalkulator Zakat dan Ketaatan Syariah (KZKS)|
|Kelompok|[isi]|
|Standar<br>struktur|ISO/IEC/IEEE 29148:2018, klausul 9.6 (isi SRS); pemetaan bab di 5.5|
|Versi|1.0 (draf)|
|Tanggal<br>dokumen|25 November 2026|
|Penulis|[Nama Penulis] (Business Analyst)|
|Status|DRAF. Belum ada sign-off narasumber. Tag**[DRAF]**= berasal dari SRS awal;<br>**[USULAN]**= tambahan penyempurnaan yang butuh persetujuan;<br>**[DUGAAN]**= butuh konfirmasi ahli syariah atau PIC|
|Sign-off|Belum (lihat 5.6)|



## **Riwayat Revisi** 

|Versi|Tanggal|Sumber|Perubahan|Penulis|
|---|---|---|---|---|
|0.1|Oktober<br>2026|BRS (01-brs.md)|SRS awal: 7 FR, 6 NFR, matriks<br>traceability|[Nama<br>Penulis]|
|1.0|25<br>November<br>2026|Hasil analisis<br>kesenjangan<br>terhadap<br>ISO/IEC/IEEE 29148<br>dan SRS acuan|Restrukturisasi ke kerangka 29148;<br>FR dipecah dan dilengkapi<br>acceptance criteria berangka;<br>ditambah FR-KZKS-08 sampai 12;<br>NFR dibuat terukur; ditambah use<br>case, kamus data, basis data logis,<br>verifikasi, dan RTM; ID dipetakan<br>(5.3)|[Nama<br>Penulis]|



**Urutan sumber yang berlaku.** Bila dua sumber bertentangan: (1) keputusan ahli syariah dan PIC yang tercatat, (2) BRS, (3) dokumen ini, (4) acuan lain. Nilai nisab, tarif, haul, dan harga pada contoh adalah **data sintetis** ; nilai resmi wajib diverifikasi sebelum rilis. 

## **1. Pendahuluan** 

### **1.1 Purpose (Tujuan)** 

Dokumen ini menetapkan kebutuhan perangkat lunak Kalkulator Zakat dan Ketaatan Syariah (KZKS) sebagai acuan tim desain, pengembangan, dan pengujian. Dokumen diturunkan dari BRS (01-inisiasi-dan-perencanaan/kzks/sumber/brs.md). 

|Pembaca|Bagian utama|
|---|---|
|Narasumber dan ahli syariah|1.2, 1.5, 3.2.0, 3.9.1, 5.6|
|Pengembang|3.1, 3.2, 3.5, 3.6, 3.8|
|Penguji dan QC|Acceptance criteria di 3.2.2, Bab 4, 5.3|
|Penulis dokumentasi|1.3, 1.4, 3.9|



### **1.2 Scope (Ruang Lingkup)** 

Nama produk: Kalkulator Zakat dan Ketaatan Syariah (KZKS). Sistem merupakan salah satu proyek pada modul Penghimpunan di SRS gabungan **[DUGAAN, konfirmasi PM]** . 

#### **Dalam lingkup:** 

- Perhitungan zakat penghasilan dan zakat maal (tabungan, emas, perak, investasi, perdagangan). 

- Cek ketaatan syariah atas hasil, checklist kepatuhan, dan panduan penyaluran. 

- Dasar hukum pada tiap hasil beserta pengelolaan kontennya. 

- Pengelolaan parameter (nisab, harga emas dan perak, tarif, haul) beserta log audit dan pengesahan versi rumus. 

- Registrasi, login, dan riwayat perhitungan. 

**Tetap manual (di luar sistem):** pembayaran zakat dan penyaluran ke lembaga resmi dilakukan pengguna sendiri; penentuan harga emas dan perak dilakukan Admin. 

**Di luar lingkup versi 1.0:** pembayaran dan penyaluran dana lewat sistem; zakat fitrah **[DUGAAN]** ; integrasi API harga emas; fatwa atau konsultasi personal; aplikasi native; bahasa selain Indonesia. 

**Manfaat:** hasil zakat yang konsisten, dapat dijelaskan dasar hukumnya, dan mudah diaudit parameternya. 

### **1.3 Product perspective (Perspektif Produk)** 

Aplikasi web responsif (telepon dan laptop) berdiri sendiri tanpa integrasi eksternal pada versi 1.0. Pemilik layar bersama (login, beranda) pada SRS gabungan belum ditetapkan; FR-KZKS-08 mengikuti FR Umum 1 untuk layar login **[DUGAAN]** . 

#### **1.3.1 Proses bisnis: kondisi sekarang (as-is) dan usulan (to-be) [DRAF]** 

Nama peran, urutan rinci, dan jalur pengecualian belum dikonfirmasi pemilik proses. Kondisi sekarang dan usulan digambar dengan **BPMN 2.0** dan _flowchart_ . ID _task_ (T-01 sampai T-08) sama pada seluruh diagram, dipakai di RTM (5.3), dan dipertahankan stabil. 

#### **Kondisi sekarang (as-is), BPMN 2.0:** 



<!-- Start of picture text -->
BPMN 2.0: kondisi sekarang (as-is), DRAF belum dikonfirmasi pemilik proses<br>T-05 Bayar zakat ke<br>T-04 Tanya +<br>dan beri bukti<br>me jeasez e e  e s jury<br><!-- End of picture text -->

#### _BPMN as-is_ 

#### **Usulan (to-be), BPMN 2.0:** 



<!-- Start of picture text -->
BPMN 2.0: usulan (to-be) dengan KZKS, DRAF<br><!-- End of picture text -->



<!-- Start of picture text -->
田<br>X<br>T-08 Sahkan versirumus<br><!-- End of picture text -->

_BPMN to-be_ 

#### **Usulan (to-be), flowchart:** 



<!-- Start of picture text -->
T-01 Isi data dan tekan Hitung<br><!-- End of picture text -->



<!-- Start of picture text -->
T-02 Admin perbarui<br>Input valid?<br>parameter dan rujukan<br>tidak ya<br>T-08 Ahli syariah<br>Tampilkan galat T-03 Hitung dan uji nisab, haul sahkan versi rumus<br>T-04 Cek ketaatan R-01..R-06<br>dan dasar hukum<br>Tampilkan hasil<br>Wajib zakat?<br>ya<br>T-05 Checklist, bayar, salurkan tidak<br>(di luar sistem)<br>Login?<br>ya<br>tidak T-07 Simpan riwayat<br><!-- End of picture text -->

#### _Flowchart usulan_ 

**Activity diagram perhitungan zakat maal:** 



<!-- Start of picture text -->
Isi data harta dan tanggal mulai dimiliki<br>Input valid?<br>tidak<br>ya<br>Ambil parameter aktif dan versi rumus Tampilkan pesan galat<br>Total harta = komponen - utang jatuh tempo<br>Total >= nisab?<br>tidak<br>ya<br>Haul >= 354 hari?<br>Status: Belum nisab<br>tidak<br>ya Zakat Rp0<br>Zakat = 2,5% x total harta Status: Belum haul<br>Status: Wajib zakat Zakat Rp0<br>Cek ketaatan R-01..R-06<br>Tampilkan hasil + dasar hukum + checklist<br>A<br>Login?<br><!-- End of picture text -->

#### _Activity diagram zakat maal_ 

|||Pelaksana<br>(belum||||
|---|---|---|---|---|---|
|ID|Task|dikonfirmasi)|Kondisi sekarang|Usulan|Batas sistem|
|T-<br>01|Menyiapkan<br>dan mengisi<br>data<br>penghasilan<br>atau harta|Muzaki|Mengumpulkan<br>data sendiri|Mengisi<br>formulir<br>kalkulator<br>dengan<br>validasi|Didukung|
|T-<br>02|Menyediakan<br>nisab, tarif, dan<br>harga emas<br>terbaru|Muzaki<br>(sekarang);<br>Admin<br>(usulan)|Mencari di situs<br>atau bertanya|Parameter<br>terpusat<br>dikelola<br>Admin|Didukung|
|T-<br>03|Menghitung<br>zakat|Muzaki; amil|Manual atau<br>kalkulator<br>umum|Otomatis<br>sesuai rumus|Didukung|
|T-<br>04|Memeriksa<br>kesesuaian<br>syariah dan<br>dasar hukum|Muzaki; amil;<br>ahli syariah|Bertanya lisan;<br>rujukan tidak<br>tercatat|Cek R-01<br>sampai R-06;<br>dasar hukum<br>tercatat|Didukung<br>(pengesahan<br>rumus tetap<br>oleh manusia)|
|T-<br>05|Membayar<br>zakat|Muzaki|Bayar langsung<br>ke lembaga|Checklist;<br>pembayaran<br>tetap di luar<br>sistem|**Tetap manual**<br>(checklist saja)|
|T-<br>06|Menerima<br>zakat dan<br>memberi bukti|Lembaga zakat|Dilakukan<br>lembaga|Tidak ada<br>perubahan|**Tetap manual**|
|T-<br>07|Mencatat<br>perhitungan|Muzaki|Tidak tercatat<br>atau catatan<br>pribadi|Riwayat<br>otomatis bagi<br>pengguna<br>login|Didukung|
|T-<br>08|Mengesahkan<br>rumus dan<br>mengelola<br>konten|Ahli syariah;<br>Admin|Tidak ada|Pengesahan<br>versi rumus,<br>rujukan, log<br>audit|Didukung<br>(pendukung<br>sistem)|



Masalah proses yang diketahui dari SRS awal: tidak ada riwayat, nisab dan harga emas dapat usang, dan dasar hukum tidak tercatat. Ukuran waktu siklus belum tersedia. 

#### **1.3.2 Posisi di antara proyek lain** 

Daftar proyek dan peta ketergantungan mengikuti SRS gabungan BMTZ **[DUGAAN]** . KZKS tidak bertukar data dengan proyek lain pada versi 1.0. 

### **1.4 Product functions (Fungsi Produk)** 



<!-- Start of picture text -->
KZKS: Kalkulator Zakat dan Ketaatan Syariah<br>FR-01, FR-02, FR-10M1 Kalkulator M2 Ketaatan syariahFR-06, FR-07, FR-12 M3 Dasar hukumFR-04, FR-09 M4 Parameter dan auditFR-03, FR-11 M5 Akun dan riwayatFR-05, FR-08<br><!-- End of picture text -->

#### _Peta modul_ 

|ID|Modul|Ringkasan fungsi|Kebutuhan|
|---|---|---|---|
|M1|Kalkulator|Hitung zakat penghasilan dan maal dengan<br>validasi|FR-KZKS-01, 02,<br>10|
|M2|Ketaatan syariah|Cek enam aturan, checklist, pengesahan<br>rumus|FR-KZKS-06, 07,<br>12|
|M3|Dasar hukum|Menampilkan dan mengelola rujukan|FR-KZKS-04, 09|
|M<br>4|Parameter dan<br>audit|Nisab, harga, tarif, haul, log perubahan|FR-KZKS-03, 11|
|M5|Akun dan riwayat|Registrasi, login, riwayat|FR-KZKS-05, 08|



### **1.5 User characteristics (Karakteristik Pengguna)** 

|Peran|Tugas|Data yang boleh<br>dibuka|Perkiraan<br>akun|Keahlian<br>teknis|Status|
|---|---|---|---|---|---|
|Muzaki|Menghitung, melihat<br>hasil, dasar hukum,<br>checklist, riwayat|Data dan riwayat<br>miliknya|Ribuan<br>(tanpa login<br>juga boleh)|Awam|DUGAAN|
|Admin|Mengelola<br>parameter, konten<br>dasar hukum, akun,<br>log audit|Parameter,<br>konten, log;<br>bukan riwayat<br>Muzaki|1 sampai 3|Menengah|DUGAAN|
|Ahli<br>syariah|Mengesahkan atau<br>menolak versi rumus|Rumus,<br>parameter acuan|1 sampai 3|Awam<br>teknis|DUGAAN|



### **1.6 Limitations (Batasan)** 

- Nilai syariah (nisab 85 gram emas, tarif 2,5%, haul satu tahun hijriah) disimpan sebagai parameter dan wajib diverifikasi ke sumber resmi sebelum rilis. 

- Data keuangan pengguna termasuk data pribadi (UU No. 27 Tahun 2022). 

- Kredensial produksi tidak boleh masuk repository. 

- Harga emas dan perak diinput manual Admin pada versi 1.0. 

- Seluruh contoh dan pengujian memakai data sintetis. 

### **1.7 Assumptions and dependencies (Asumsi dan Ketergantungan)** 

|ID|Asumsi atau ketergantungan|Pemilik|Tindakan bila tidak<br>terpenuhi|
|---|---|---|---|
|AS-|Nisab setara 85 gram emas, tarif 2,5%,|Ahli syariah|Ubah parameter lewat|
||haul 1 tahun hijriah (354 hari), nisab||FR-KZKS-03; tanpa|



|ID|Asumsi atau ketergantungan|Pemilik|Tindakan bila tidak<br>terpenuhi|
|---|---|---|---|
|01|perak 595 gram||perubahan kode|
|AS-|Harga emas dan perak diinput Admin|Admin|R-05 menandai hasil|
|02|dan diperbarui sesuai batas usia (30<br>hari)||Perlu Ditinjau|
|AS-|Ahli syariah mengesahkan rumus di|PM|FR-KZKS-12 disesuaikan|
|03|dalam sistem atau Admin mencatat<br>pengesahan di luar sistem|||
|AS-|Pengguna memakai ponsel atau laptop|BA|Pencatatan luring|
|04|dengan internet memadai||diajukan sebagai CR|
|AS-|Layar login, beranda, tabel, dan formulir|Tim|Tinjau ulang 3.1 dan FR-|
|05|mengikuti FR Umum 1 sampai 4 SRS<br>gabungan|penggabung<br>SRS|KZKS-08|
|AS-|Pengurangan pengeluaran pokok dan|Ahli syariah|Rumus diubah; uji ulang|
|06|utang diperbolehkan pada perhitungan||NFR-A1|



### **1.8 Apportioning of requirements (Prioritas Kebutuhan)** 

MoSCoW. Pemetaan dari skala awal: High = Must, Medium = Should, Low = Could. 

|Prioritas|Kebutuhan|
|---|---|
|Must|FR-KZKS-01, FR-KZKS-02, FR-KZKS-03, FR-KZKS-06, FR-KZKS-10; NFR-U1,<br>NFR-U2, NFR-P1, NFR-S1, NFR-S2, NFR-S3, NFR-S4, NFR-S5, NFR-S6, NFR-A1,<br>NFR-M1, NFR-L1|
|Should|FR-KZKS-04, FR-KZKS-07, FR-KZKS-08, FR-KZKS-09, FR-KZKS-11, FR-KZKS-12;<br>NFR-U3, NFR-U4, NFR-P2, NFR-M2, NFR-R1, NFR-R2, NFR-C1|
|Could|FR-KZKS-05|
|Won’t (versi<br>1.0)|Integrasi API harga emas; zakat fitrah; pembayaran lewat sistem|



## **2. References (Referensi)** 

|No.|Rujukan|Keterangan|
|---|---|---|
|1|BRS KZKS<br>(01-inisiasi-dan-perencanaan/kzks/sumber/brs.md<br>)|Sumber kebutuhan bisnis<br>BR-01 sampai BR-05|
|2|Pertanyaan lanjutan PIC (.../sumber/pertanyaan-<br>lanjutan-pic.md)|Butir yang menunggu<br>konfirmasi|
|3|ISO/IEC/IEEE 29148:2018|Kerangka isi SRS|
|4|SRS Pendataan dan Verifikasi Penerima Manfaat v1.0|Acuan format dan tingkat<br>detail|



- No. Rujukan Keterangan 5 UU No. 27 Tahun 2022 tentang Pelindungan Data Dasar NFR-S4 Pribadi 

- 6 UU No. 23 Tahun 2011 tentang Pengelolaan Zakat **Verifikasi** relevansi dan pasal 7 Fatwa MUI tentang Zakat Penghasilan (diduga No. 3 **Verifikasi** nomor dan isi Tahun 2003) 

- 8 Ketentuan BAZNAS tentang nisab dan tarif **Verifikasi** nilai terbaru di situs resmi BAZNAS 

- 9 Diagram: 02-kebutuhan-dan-desain/kzks/img/ Dibuat ulang dengan tools/draw.py 

## **3. Specific requirements (Persyaratan Spesifik)** 

### **3.1 External interfaces (Antarmuka Eksternal)** 

#### **3.1.1 Antarmuka pengguna** 

|Peran|Layar utama|Isi|
|---|---|---|
|Muzaki|Kalkulator, hasil, checklist, riwayat,<br>registrasi dan login|Formulir hitung, hasil dengan dasar<br>hukum dan status kepatuhan|
|Admin|Parameter, dasar hukum, log audit,<br>akun|Pengelolaan nilai dan konten|
|Ahli|Versi rumus|Rumus, parameter acuan, tombol sahkan|
|syariah||atau tolak|



#### **3.1.1.1 Tema dan tampilan bersama [USULAN]** 

Seluruh layar memakai kerangka tampilan bersama BMTZ (FR Umum 1 sampai 4): menu samping menurut peran, bilah atas dengan nama dan peran, kolom wajib bertanda bintang, dan pesan galat di bawah kolom. Wireframe tekstual ada di ui-mockup.md. 

#### **3.1.1.2 Kamus data formulir [USULAN]** 

Panjang, rentang, dan format adalah usulan yang menunggu persetujuan. 

|Formulir|Field|Tipe|Rentang|Wajib|Validasi|Pesangalat|
|---|---|---|---|---|---|---|
|Penghasila<br>n|Periode|Pilihan|Bulanan,<br>tahunan|Ya|Salah<br>satu<br>pilihan|“Pilih<br>periode”|
|Penghasila<br>n|Penghasilan<br>bruto|Bilanga<br>n bulat<br>(Rp)|0 sampai<br>1.000.000.000.00<br>0|Ya|Angka;<br>titik<br>ribuan<br>diterim<br>a|“Penghasila<br>n wajib<br>diisi” /<br>“Masukkan<br>angka 0|



|Formulir|Field|Tipe|Rentang|Wajib|Validasi|Pesangalat|
|---|---|---|---|---|---|---|
|||||||atau lebih”|
|Penghasila<br>n|Pengeluaran<br>pokok|Bilanga<br>n bulat<br>(Rp)|0 sampai<br>1.000.000.000.00<br>0|Ya|Angka;<br>boleh<br>melebih<br>i bruto<br>(bersih<br>dihitun<br>g 0)|“Masukkan<br>angka 0<br>atau lebih”|
|Maal|Tabungan,<br>investasi,<br>perdaganga<br>n, utang<br>jatuh tempo|Bilanga<br>n bulat<br>(Rp)|0 sampai<br>1.000.000.000.00<br>0|Tidak<br>(bawaan<br>0)|Angka|“Masukkan<br>angka 0<br>atau lebih”|
|Maal|Emas, perak|Desimal<br>(gram)|0 sampai<br>1.000.000, maks 3<br>desimal|Tidak<br>(bawaan<br>0)|Angka|“Maksimal<br>3 angka<br>desimal”|
|Maal|Mulai<br>dimiliki|Tanggal|Tidak setelah<br>hari ini|Bila total<br>harta<br>lebih<br>dari 0|Format<br>tanggal<br>sah|“Tanggal<br>tidak boleh<br>setelah hari<br>ini”|
|Maal|Total harta|Turuna<br>n|Lebih dari 0|Ya|Minima<br>l satu<br>jenis<br>harta<br>lebih<br>dari 0|“Isi<br>minimal<br>satu jenis<br>harta”|
|Parameter|Harga emas,<br>harga perak<br>per gram|Bilanga<br>n bulat<br>(Rp)|1 sampai<br>100.000.000|Ya|Lebih<br>dari 0|“Harga<br>harus lebih<br>dari 0”|
|Parameter|Nisab emas,<br>nisab perak|Desimal<br>(gram)|0,001 sampai<br>100.000|Ya|Lebih<br>dari 0|“Nisab<br>harus lebih<br>dari 0”|
|Parameter|Tarif|Desimal<br>(%)|0,01 sampai 100|Ya|Lebih<br>dari 0|“Tarif tidak<br>valid”|
|Parameter|Haul, batas<br>usia harga|Bilanga<br>n bulat<br>(hari)|1 sampai 400; 1<br>sampai 365|Ya|Bilanga<br>n bulat|“Isi<br>bilangan<br>bulat”|
|Parameter|Tanggal<br>berlaku,<br>alasan|Tanggal<br>; teks|Hari ini atau<br>setelahnya; 1<br>sampai 255<br>karakter|Ya|Tidak<br>kosong|“Alasan<br>wajib diisi”|
|Dasar|Jenis|Pilihan|Al-Qur’an, hadis,|Ya|Salah|“Pilih jenis|



|Formulir|Field|Tipe|Rentang|Wajib|Validasi|Pesangalat|
|---|---|---|---|---|---|---|
|hukum|sumber||fatwa, peraturan,<br>ketentuan<br>lembaga||satu<br>pilihan|sumber”|
|Dasar<br>hukum|Judul,<br>ringkasan,<br>tautan|Teks|1-200; 1-1000;<br>URL maks 500|Judul,<br>ringkasa<br>n|Tautan<br>format<br>URL|“Judul<br>wajib diisi”|
|Dasar<br>hukum|Tanggal<br>verifikasi|Tanggal|Tidak setelah<br>hari ini|Ya|Format<br>tanggal<br>sah|“Tanggal<br>tidak boleh<br>setelah hari<br>ini”|
|Akun|Email, kata<br>sandi|Teks|Email maks 100;<br>sandi minimal 8|Ya|Format<br>email<br>unik;<br>sandi<br>di-hash|“Email<br>sudah<br>terdaftar” /<br>“Kata sandi<br>minimal 8<br>karakter”|
|Akun|Peran|Pilihan|Muzaki, Admin,<br>Ahli syariah|Ya|Salah<br>satu<br>pilihan|“Pilih<br>peran”|
|Versi<br>rumus|Status,<br>catatan|Pilihan;<br>teks|Draf, Disahkan,<br>Ditolak,<br>Nonaktif; 1-500|Catatan<br>bila<br>menolak|Tidak<br>kosong<br>bila<br>menola<br>k|“Catatan<br>wajib diisi<br>saat<br>menolak”|
|Log audit|Periode|Rentan<br>g<br>tanggal|Awal tidak<br>melewati akhir|Tidak|Format<br>tanggal<br>sah|“Tanggal<br>akhir tidak<br>boleh<br>sebelum<br>tanggal<br>awal”|



#### **3.1.2 Antarmuka perangkat keras** 

Tidak ada perangkat keras khusus; peramban web modern pada ponsel atau laptop. 

#### **3.1.3 Antarmuka perangkat lunak** 

Tidak ada integrasi eksternal pada versi 1.0. Kandidat: API harga emas (CR-01). 

#### **3.1.4 Antarmuka komunikasi** 

Seluruh komunikasi memakai HTTPS. Format pertukaran data internal API adalah JSON. 

### **3.2 Functions (Persyaratan Fungsional)** 

#### **3.2.0 Aturan perhitungan** 

|Aturan|Rumus atau ketentuan|Status|
|---|---|---|
|Nisab emas (Rp)|nisab emas gram x harga emas per gram (contoh: 85 x<br>1.500.000 = 127.500.000)|DRAF|
|Nisab bulanan<br>penghasilan|nisab emas (Rp) dibagi 12 (contoh: 10.625.000)|DUGAAN|
|Penghasilan bersih|maks(0, bruto - pengeluaran pokok)|DUGAAN|
|Zakat penghasilan|2,5% x bersih bila bersih >= nisab periode; selain itu Rp0|DRAF|
|Total harta maal|tabungan + emas x harga emas + perak x harga perak +<br>investasi + perdagangan - utang jatuh tempo|DUGAAN|
|Zakat maal|2,5% x total bila total >= nisab emas dan lama dimiliki >=<br>354 hari; hanya perak: bandingkan nisab perak|DRAF|
|Pembulatan|Rupiah terdekat (setengah naik); semua hitungan<br>memakai bilangan bulat atau desimal tepat, bukan float|USULAN|



#### **3.2.1 Model use case** 



<!-- Start of picture text -->
Sistem KZKS<br>UC-05 Checklist dan<br>panduan<br>UC-06 Riwayat<br>UC-01 Hitung zakat<br>penghasilan<br>UC-02 Hitung zakat maal<br>UC-03 Lihat dasar hukum<br>Muzaki UC-04 Lihat cek ketaatan<br>Admin UC-07 Registrasi dan login<br>Ahli syariah UC-08 Kelola parameter<br>UC-09 Kelola dasar hukum<br>UC-10 Log audit<br>UC-11 Sahkan versi rumus<br><!-- End of picture text -->

#### _Diagram use case_ 

|ID|Use case|Aktor|FR|
|---|---|---|---|
|UC-0|Menghitung zakat penghasilan|Muzaki|FR-KZKS-01, FR-|
|1|||KZKS-10|
|UC-0|Menghitung zakat maal|Muzaki|FR-KZKS-02, FR-|
|2|||KZKS-10|



|ID|Use case|Aktor|FR|
|---|---|---|---|
|UC-0<br>3|Melihat dasar hukum hasil|Muzaki|FR-KZKS-04|
|UC-0<br>4|Melihat hasil cek ketaatan syariah|Muzaki|FR-KZKS-06|
|UC-0|Memakai checklist kepatuhan dan|Muzaki|FR-KZKS-07|
|5|panduan penyaluran|||
|UC-0<br>6|Melihat dan menghapus riwayat<br>perhitungan|Muzaki (login)|FR-KZKS-05|
|UC-0<br>7|Registrasi dan login|Muzaki, Admin, Ahli<br>syariah|FR-KZKS-08|
|UC-0<br>8|Mengelola parameter syariah|Admin|FR-KZKS-03|
|UC-0<br>9|Mengelola konten dasar hukum|Admin|FR-KZKS-09|
|UC-1<br>0|Melihat log audit parameter|Admin|FR-KZKS-11|
|UC-1<br>1|Mengesahkan versi rumus|Ahli syariah|FR-KZKS-12|



Alur rinci (utama, alternatif, kegagalan) ada di uc-lengkap.md. 

#### **3.2.2 Kebutuhan fungsional per modul** 

Layar login, beranda, tabel, dan formulir bersama mengikuti FR Umum 1 sampai 4 pada SRS gabungan dan tidak diulang di sini **[DUGAAN]** . 

_FR Umum 1: Layar login_ **_[DRAF]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Must|
|Aktor|Semua pengguna|
|Catatan|FR bersama seluruh proyek pada SRS gabungan; tanpa kode proyek**[DUGAAN]**|



**Mockup** 



<!-- Start of picture text -->
TAZKIA<br>BAITULMAL<br>Sistem Pengelolaan Donasi Masuk<br>Gunae  in  n eor.<br>Nama pengguna<br>Transparan, aman, dan mudah digunakan. staf.contoh<br>Kata sandi<br>Masuk<br>Lupa kata sandi? Hubungi administrator.<br><!-- End of picture text -->

#### _Mockup FR Umum 1_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Email atau nama|Kolom teks|Wajib|
|pengguna|||
|Kata sandi|Kolom<br>tersembunyi|Wajib; tidak pernah ditampilkan|
|Masuk|Tombol|Memeriksa akun|
|Lupa kata sandi, Daftar|Tautan|Ke administrator atau registrasi (FR-<br>KZKS-08)|



Pesan galat: “Email atau kata sandi salah.” 

#### **Acceptance criteria** 

- **Given** akun aktif dengan kata sandi benar, **When** pengguna menekan Masuk, **Then** sistem menerbitkan sesi berumur 8 jam dan membuka beranda sesuai peran. 

- **Given** akun dinonaktifkan, **When** pemilik menekan Masuk, **Then** sistem menolak login. 

- **Given** kata sandi salah, **When** pengguna menekan Masuk, **Then** pesan umum tampil tanpa menyebut bagian yang salah. 

_FR Umum 2: Beranda setelah login_ **_[DRAF]_** 

Atribut Isi Prioritas Must Aktor Semua pengguna Catatan FR bersama seluruh proyek pada SRS gabungan; tanpa kode proyek **[DUGAAN]** 

#### **Mockup** 



<!-- Start of picture text -->
Cari menu atau data. Admin Contoh<br>Owner<br>Beranda<br>Beranda<br>Beranda<br>Penghimpunan<br>Selamat datang, Admin Contoh<br>Kanal dan Operasional<br>Ringkasan seluruh modul. Anda melihat semua modul sebagai owner.<br>Keuangan dan Transparansi<br>Total Donasi Total Donatur Penyaluran Penerima Manfaat<br>Penyaluran dan Donatur<br>Rp105.500.000 12.380 Rp95.750.000 2.500<br>Pengaturan<br>Donasi 6 bulan terakhir Aktivitas terbaru<br>Donasi baru dari Siti A.<br>Rp100.000<br>Pendaftaran penerima baru<br>Menunggu verifikasi<br>● Laporan Oktober tersedia<br>Jul Agu Sep Okt Nov Siap diunduh<br>Penyaluran bantuan dicatat<br>Rp2.000.000<br> Keluar<br><!-- End of picture text -->

#### _Mockup FR Umum 2_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Menu samping|Navigasi|Hanya menu yang boleh dipakai peran|
|Kartu ringkasan|Angka|Menyesuaikan peran|
|Grafik dan aktivitas terbaru|Grafik, daftar|Data sesuai hak akses|
|Bilah atas|Profil|Nama dan peran; Keluar|
|Pesan galat: -|||



#### **Acceptance criteria** 

- **Given** pengguna berperan Muzaki, **When** login, **Then** menu hanya memuat Beranda, Hitung Zakat, Riwayat, Dasar Hukum, dan Checklist. 

- **Given** pengguna berperan Admin, **When** login, **Then** menu memuat Beranda, Parameter, Dasar Hukum, Log Audit, dan Akun. 

_FR Umum 3: Tampilan tabel_ **_[DRAF]_** 

Atribut Isi Prioritas Must Aktor Semua pengguna Catatan FR bersama seluruh proyek pada SRS gabungan; tanpa kode proyek **[DUGAAN]** 

#### **Mockup** 



<!-- Start of picture text -->
Cari menu atau data.. Admin Contoh<br>Owner<br>TAZKIA<br>Beranda Beranda > Modul > Proyek > Daftar Data<br>Daftar Data<br>Penghimpunan<br>Cari nama atau nomor... Status: Semua Periode: Semua + Tambah Data<br>Kanal dan Operasional<br>Keuangan dan Transparansi Nama Kategori Status Tanggal Aksi<br>Penyaluran dan Donatur Siti Aminah Kategori A Menunggu 05/11/2026 Lihat Ubah<br>Pengaturan Budi Santoso Kategori B Disetujui 04/11/2026 Lihat Ubah<br>Rina Wulandari Kategori A Ditolak 03/11/2026 Lihat Ubah<br>Agus Pratama Kategori C Dises!ui 02/11/2026 Lihat Ubah<br>Dewi Lestari Kategori B Menunggu 01/11/2026 Lihat Ubah<br>Hadi Kurniawan Kategori A Disetujui 30/10/2026 Lihat Ubah<br>Menampilkan 1–6 dari 48 data<br> Keluar<br>Wireframe usulan. Data fiktif. Belum divalidasi.<br><!-- End of picture text -->

#### _Mockup FR Umum 3_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Cari, Status, Periode|Kolom dan pilihan|Menyaring tabel|
|Tambah Data|Tombol|Membuka formulir|
|Tabel|Tabel|Status berwarna; kosong tampil “Tidak ada data”|
|Lihat, Ubah|Tautan|Hanya untuk peran yang berhak|
|Paginasi|Navigasi|Berpindah halaman|



Pesan galat: “Tidak ada data.” 

#### **Acceptance criteria** 

- **Given** terdapat 48 data, **When** pengguna membuka tabel, **Then** sistem menampilkan enam data per halaman beserta jumlah total. 

- **Given** filter tidak cocok dengan data, **When** pengguna menyaring, **Then** sistem menampilkan “Tidak ada data”. 

_FR Umum 4: Tampilan formulir input_ **_[DRAF]_** 

Atribut Isi 

Prioritas Must Aktor Semua pengguna 

Catatan FR bersama seluruh proyek pada SRS gabungan; tanpa kode proyek **[DUGAAN]** 

#### **Mockup** 



<!-- Start of picture text -->
Cari menu atau data.. Admin Contoh<br>Beranda Beranda > Modul > Proyek  Tambah Data<br>Tambah Data<br>Penghimpunan<br>Data Utama<br>Kanal dan Operasional Nama lengkap * Nomor HP *<br>Siti Aminah 081200000000<br>Keuangan dan Transparansi<br>Penyaluran dan Donatur Email Kategori *<br>Kategori A<br>Pengaturan<br>Status *<br>05/11/2026 Menunggu<br>Keterangan<br>Catatan tambahan (opsional)<br>Lampiran<br>Pilih berkas.. . (PDF/JPG/PNG)<br>Batal Simpan<br> Keluar<br>Wireframe usulan. Data fiktif. Belum divalidasi<br><!-- End of picture text -->

#### _Mockup FR Umum 4_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Kolom isian|Teks, pilihan,<br>tanggal|Kolom wajib bertanda *|
|Keterangan,<br>Lampiran|Teks, berkas|Opsional|
|Simpan, Batal|Tombol|Simpan memeriksa kolom wajib; Batal kembali<br>ke tabel|



Pesan galat: “Kolom wajib diisi.” 

#### **Acceptance criteria** 

- **Given** kolom wajib kosong, **When** pengguna menekan Simpan, **Then** sistem menolak dan menyebut kolom yang kurang. 

- **Given** seluruh kolom valid, **When** pengguna menekan Simpan, **Then** sistem menyimpan data dan kembali ke tabel. 

_FR-KZKS-01 Perhitungan zakat penghasilan_ **_[DRAF]_** 

Atribut Isi Prioritas Must (awal: High) Sumber SRS draf awal Oktober 2026 (FR-001), disempurnakan Aktor Muzaki Use case UC-01 Task T-01, T-03 proses Ref BR BR-01 Modul M1 Deskripsi Sistem harus menghitung zakat penghasilan = 2,5% x penghasilan bersih, dengan penghasilan bersih = penghasilan bruto dikurangi pengeluaran pokok (minimal 0). Zakat wajib bila penghasilan bersih mencapai nisab periode yang dipilih (bulanan = nisab tahunan dibagi 12). Pembandingan terhadap penghasilan bersih atau bruto serta pengurangan pengeluaran pokok **[DUGAAN]** menunggu pengesahan ahli syariah. Hasil dibulatkan ke rupiah terdekat **[USULAN]** . 

#### **Acceptance criteria** 

- **Given** harga emas aktif Rp1.500.000 per gram dan nisab 85 gram (nisab bulanan Rp10.625.000), **When** Muzaki memasukkan penghasilan bulanan Rp15.000.000 dan pengeluaran pokok Rp4.000.000, **Then** sistem menampilkan penghasilan bersih Rp11.000.000, status “Wajib zakat”, dan zakat Rp275.000. 

- **Given** parameter yang sama, **When** Muzaki memasukkan penghasilan Rp12.000.000 dan pengeluaran pokok Rp3.000.000, **Then** sistem menampilkan status “Belum wajib zakat”, zakat Rp0, dan selisih Rp1.625.000 terhadap nisab. 

- **Given** penghasilan bersih tepat Rp10.625.000, **When** Muzaki menekan Hitung, **Then** status “Wajib zakat” dan zakat Rp265.625. 

- **Given** pengeluaran pokok lebih besar dari penghasilan, **When** Muzaki menekan Hitung, **Then** penghasilan bersih dihitung Rp0, status “Belum wajib zakat”, dan peringatan tampil. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Hitung Zakat Penghasilan Siti Aminah (fiktif) · Muzaki<br>KZKS·Penghimpunan<br>Beranda<br>Data penghasilan Hasil perhitungan<br>Hitung Zakat Periode *Bulanan Rp275.000<br>Riwayat Wajib zakat Sesuai<br>Penghasilan bruto (Rp) *<br>Dasar Hukum 15.000.000 Penghasilan bersih Rp11.000.000<br>Checklist Pengeluaran pokok (Rp) * Nisab bulanan berlaku Rp10.625.000<br>Tarif 2,5%<br>4.000.000<br>Lihat dasar hukum Simpan ke riwayat<br>Hitung Batal<br> data fiktif; belum disetujui BMTZ.<br><!-- End of picture text -->

#### _Mockup FR-KZKS-01_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Periode|Pilihan|Bulanan atau tahunan|
|Penghasilan|Kolom|Wajib; rupiah|
|bruto|angka||
|Pengeluaran<br>pokok|Kolom<br>angka|Wajib; boleh 0|
|Hitung|Tombol|Memvalidasi lalu menghitung|
|Kartu hasil|Kartu|Penghasilan bersih, nisab berlaku, status, zakat, dasar<br>hukum, status kepatuhan|



Pesan galat: “Penghasilan wajib diisi.”; “Masukkan angka 0 atau lebih.”; “Parameter belum tersedia.” 

**Test Scenario ringkas** (TS-KZKS-01; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Bruto 15.000.000, pengeluaran<br>4.000.000, harga emas 1.500.000|Zakat Rp275.000, status Wajib|
|Benar (Right)|Bruto 12.000.000, pengeluaran<br>3.000.000|Zakat Rp0, status Belum wajib,<br>selisih Rp1.625.000|
|Kebalikan<br>(Inverse)|Zakat hasil dibagi 0,025|Sama dengan penghasilan<br>bersih|
|Batas<br>(Boundary)|Bersih 10.624.999|Belum wajib|
|Batas<br>(Boundary)|Bersih 10.625.000|Wajib, zakat Rp265.625|
|Batas<br>(Boundary)|Bersih 10.625.001|Wajib, zakat Rp265.625<br>(pembulatan)|
|Kondisi galat<br>(Error)|Kolom kosong, angka negatif, huruf|Ditolak dengan pesan pada<br>kolom terkait|



|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Silang (Cross-<br>check)|Bandingkan dengan perhitungan<br>manual ahli syariah untuk 10 kasus|Selisih Rp0|



|_FR-KZKS-02_|_Perhitungan zakat maal_**_[DRAF]_**|
|---|---|
|Atribut|Isi|
|Prioritas|Must (awal: High)|
|Sumber|SRS draf awal Oktober 2026 (FR-002), disempurnakan|
|Aktor|Muzaki|
|Use case|UC-02|
|Task<br>proses|T-01, T-03|
|Ref BR|BR-01|
|Modul|M1|
|Deskripsi|Sistem harus menghitung zakat maal atas tabungan, emas, perak, investasi, dan<br>perdagangan. Total harta = tabungan + (emas gram x harga emas) + (perak<br>gram x harga perak) + investasi + perdagangan - utang jatuh tempo**[DUGAAN]**.<br>Zakat = 2,5% x total harta, hanya bila total harta >= nisab (85 gram emas)**dan**<br>lama kepemilikan >= haul (354 hari, tahun hijriah). Bila pemilik hanya<br>memiliki perak, pembandingnya nisab perak (595 gram)**[DUGAAN]**.|



#### **Acceptance criteria** 

- **Given** harga emas Rp1.500.000, **When** Muzaki memasukkan tabungan Rp100.000.000, emas 40 gram, dan lama kepemilikan 365 hari, **Then** total harta Rp160.000.000, status “Wajib zakat”, dan zakat Rp4.000.000. 

- **Given** tabungan Rp100.000.000 dan emas 10 gram, **When** Muzaki menekan Hitung, **Then** total Rp115.000.000, status “Belum nisab”, zakat Rp0, dan kekurangan Rp12.500.000. 

- **Given** total harta Rp160.000.000 dan kepemilikan 200 hari, **When** Muzaki menekan Hitung, **Then** status “Belum haul”, zakat Rp0, dan sisa 154 hari. 

- **Given** hanya perak 500 gram, **When** Muzaki menekan Hitung, **Then** status “Belum nisab” karena kurang dari 595 gram. 

- **Given** total harta Rp160.000.000 dan utang jatuh tempo Rp40.000.000, **When** Muzaki menekan Hitung, **Then** harta bersih Rp120.000.000 dan status “Belum nisab”. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Hitung Zakat Maal Siti Aminah (fiktif) · Muzaki<br>Beranda<br>Data harta Hasil perhitungan<br>Hitung Zakat Tabungan (Rp) * Perak (gram) Rp4.000.000<br>Riwayat 100.000.000 Wajib zakat Sesuai<br>Dasar Hukum Emas (gram) * Perdagangan (Rp) Emas 40 g × Rp1.500.000 Rp60.000.000<br>Checklist 40 Total harta Rp160.000.000<br>Investasi (Rp) Utang jatuh tempo (Rp) Nisab 85 g emas Rp127.500.000<br>Lama dimiliki 365 hari (haul 354)<br>Mulai dimiliki *<br>Lihat dasar hukum<br>25/11/2025<br>Hitung Batal<br><!-- End of picture text -->

#### _Mockup FR-KZKS-02_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Tabungan, Investasi,<br>Perdagangan|Kolom<br>angka|Rupiah; boleh 0|
|Emas, Perak|Kolom<br>angka|Gram; maksimal 3 desimal|
|Utang jatuh tempo|Kolom<br>angka|Rupiah; boleh 0|
|Mulai dimiliki|Tanggal|Tidak boleh setelah hari ini|
|Hitung|Tombol|Memvalidasi lalu menghitung|
|Kartu hasil|Kartu|Rincian komponen, nisab, haul, status, zakat,<br>dasar hukum|



Pesan galat: “Tanggal tidak boleh setelah hari ini.”; “Masukkan angka 0 atau lebih.”; “Isi minimal satu jenis harta.” 

**Test Scenario ringkas** (TS-KZKS-02; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Tabungan 100jt, emas 40 g, 365 hari|Wajib, zakat Rp4.000.000|
|Benar (Right)|Tabungan 100jt, emas 10 g, 365 hari|Belum nisab, kurang<br>Rp12.500.000|
|Kebalikan<br>(Inverse)|Zakat dibagi 0,025|Sama dengan total harta|
|Batas (Boundary)|Total 127.499.999 / 127.500.000|Belum nisab / Wajib, zakat<br>Rp3.187.500|
|Batas (Boundary)|Haul 353 / 354 hari|Belum haul / Wajib|
|Kondisi galat<br>(Error)|Semua harta 0; tanggal masa depan|Ditolak|



|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Silang (Cross-<br>check)|Total komponen di layar dibanding<br>jumlah manual|Sama|



_FR-KZKS-03 Pengelolaan parameter syariah_ **_[DRAF]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Must (awal: High)|
|Sumber|SRS draf awal Oktober 2026 (FR-003), disempurnakan|
|Aktor|Admin|
|Use case|UC-08|
|Task|T-02, T-08|
|proses||
|Ref BR|BR-04|
|Modul|M4|
|Deskripsi|Admin dapat memperbarui harga emas, harga perak, nisab (gram), tarif, haul<br>(hari), dan batas usia harga. Setiap perubahan memiliki tanggal berlaku dan<br>alasan. Perhitungan memakai parameter yang berlaku pada saat perhitungan;<br>hasil lama pada riwayat tidak berubah. Perluasan dari FR-003 awal (perak, tarif,<br>haul, tanggal berlaku mendatang) berstatus**[USULAN]**.|



#### **Acceptance criteria** 

- **Given** harga emas Rp1.500.000, **When** Admin mengubahnya menjadi Rp1.600.000 dengan tanggal berlaku hari ini dan alasan terisi, **Then** perhitungan berikutnya memakai nisab Rp136.000.000 dan riwayat lama tidak berubah. 

- **Given** Admin memasukkan harga emas 0, negatif, atau bukan angka, **When** menyimpan, **Then** sistem menolak dengan pesan “Harga harus lebih dari 0”. 

- **Given** tanggal berlaku di masa depan, **When** perhitungan dilakukan sebelum tanggal itu, **Then** sistem masih memakai nilai lama. 

- **Given** pengguna berperan Muzaki, **When** memanggil halaman atau API parameter, **Then** sistem menolak dengan kode 403. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Parameter Syariah Rudi Admin (fiktif) · Admin<br>KZKS- Penghimpunan<br>Beranda<br>Parameter aktif Ubah harga emas<br>Parameter Parameter Nilai Berlaku Diubah oleh Nilai baru (Rp) *<br>1.600.000<br>Dasar Hukum Harga emas / gram Rp1.500.000 20 Nov 2026 Rudi Admin<br>Tanggal berlaku *<br>Log Audit Harga perak / gram Rp20.000 20 Nov 2026 Rudi Admin 25/11/2026<br>Akun Nisab emas 858 01 Okt 2026 Rudi Admin Alasan *<br>Nisab perak 5958 01 Okt 2026 Rudi Admin Mengikuti harga pasar<br>Tarif 2,5% 01 Okt 2026 Rudi Admin<br>Simpan Batal<br>Haul 354 hari 01 Okt 2026 Rudi Admin<br><!-- End of picture text -->

#### _Mockup FR-KZKS-03_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Daftar parameter|Tabel|Nama, nilai aktif, tanggal berlaku, pengubah terakhir|
|Nilai baru|Kolom angka|Wajib; lebih dari 0|
|Tanggal berlaku|Tanggal|Wajib; hari ini atau setelahnya|
|Alasan|Teks|Wajib; 1 sampai 255 karakter|
|Simpan, Batal|Tombol|Simpan memeriksa kolom wajib|



Pesan galat: “Harga harus lebih dari 0.”; “Alasan wajib diisi.”; “Anda tidak berhak mengakses halaman ini.” 

**Test Scenario ringkas** (TS-KZKS-03; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Harga emas 1.500.000 menjadi 1.600.000|Nisab menjadi<br>136.000.000|
|Kebalikan (Inverse)|Ubah lalu kembalikan ke nilai awal|Nisab kembali<br>127.500.000|
|Batas (Boundary)|Harga emas 0 / 1|Ditolak / Diterima|
|Kondisi galat<br>(Error)|Alasan kosong; peran Muzaki memanggil<br>API|Ditolak; 403|
|Silang (Cross-<br>check)|Nilai di halaman dibanding nilai di log<br>audit|Sama|



_FR-KZKS-04 Dasar hukum pada setiap hasil_ **_[DRAF]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Should (awal: Medium)|
|Sumber|SRS draf awal Oktober 2026 (FR-004), disempurnakan|
|Aktor|Muzaki|
|Use case|UC-03|



Atribut Isi Task T-04 proses Ref BR BR-05 Modul M3 Deskripsi Setiap hasil perhitungan harus menampilkan minimal satu rujukan dasar hukum yang aktif untuk jenis hasil tersebut (wajib zakat, belum nisab, belum haul). Setiap rujukan memuat jenis sumber (Al-Qur’an, hadis, fatwa, ketentuan lembaga), judul atau nomor rujukan, ringkasan, dan tanggal verifikasi terakhir **[USULAN]** . Isi rujukan dikelola lewat FR-KZKS-09 dan bukan bagian kode. 

#### **Acceptance criteria** 

- **Given** hasil “Wajib zakat” penghasilan, **When** hasil tampil, **Then** sistem menampilkan minimal 1 rujukan aktif lengkap dengan jenis sumber, judul, dan tanggal verifikasi. 

- **Given** tidak ada rujukan aktif untuk jenis hasil, **When** hasil tampil, **Then** hasil tetap tampil dengan keterangan “Dasar hukum belum tersedia” dan kejadian dicatat. 

- **Given** rujukan dinonaktifkan Admin, **When** hasil berikutnya tampil, **Then** rujukan itu tidak muncul. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Hasil dan Dasar Hukum Siti Aminah (fiktif) · Muzaki<br>KZKS · Penghimpunan<br>Beranda Hasil<br>Hitung Zakat Rp275.000Wajib zakat<br>Riwayat<br>Dasar Hukum Dasar hukum (contoh data)<br>Checklist Jenis Judul Ringkasan Verifikasi<br>Fatwa [Contoh] Fatwa tentang zakat penghasilan Penghasilan dapat dizakati bila mencapai nisab 01 Okt 2026<br>Ketentuan lembaga [Contoh] Ketentuan nisab dan tarif Nisab setara 85 g emas; tarif 2,5% 01 Okt 2026<br>Al-Qur'an [Contoh] Rujukan ayat zakat Perintah menunaikan zakat 01 Okt 2026<br>Buka sumber<br>Mockup FR-KZKS-04<br>Elemen Jenis Perilaku<br>Bagian Dasar hukum Panel lipat Terbuka secara bawaan pada hasil<br>Daftar rujukan Daftar Jenis, judul, ringkasan, tanggal verifikasi<br>Tautan sumber Tautan Membuka sumber di tab baru<br><!-- End of picture text -->

Pesan galat: “Dasar hukum belum tersedia.” 

**Test Scenario ringkas** (TS-KZKS-04; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Hasil wajib penghasilan|Minimal 1 rujukan tampil|
|Benar (Right)|Hasil belum nisab maal|Rujukan jenis itu tampil|
|Batas (Boundary)|0 rujukan aktif|Pesan pengganti tampil;<br>hasil utuh|
|Silang (Cross-<br>check)|Jumlah rujukan di hasil dibanding jumlah<br>aktif di FR-09|Sama|



_FR-KZKS-05 Riwayat perhitungan_ **_[DRAF]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Could (awal: Low)|
|Sumber|SRS draf awal Oktober 2026 (FR-005), disempurnakan|
|Aktor|Muzaki (login)|
|Use case|UC-06|
|Task|T-07|
|proses||
|Ref BR|BR-01|
|Modul|M5|
|Deskripsi|Sistem harus menyimpan setiap perhitungan milik pengguna yang login berikut<br>salinan parameter yang dipakai saat itu**[USULAN]**, dan menampilkannya<br>terbaru di atas. Pengguna dapat menghapus entri miliknya**[USULAN]**.<br>Pengguna tanpa login tidak disimpan riwayatnya.|



#### **Acceptance criteria** 

- **Given** pengguna login dengan 3 perhitungan, **When** membuka Riwayat, **Then** 3 entri tampil dengan tanggal, jenis, status, dan zakat, urutan terbaru di atas. 

- **Given** pengguna tidak login, **When** menghitung, **Then** hasil tampil tetapi tidak tersimpan dan sistem menawarkan masuk untuk menyimpan. 

- **Given** pengguna A dan B punya riwayat, **When** A membuka Riwayat, **Then** hanya data A yang tampil. 

- **Given** harga emas berubah setelah perhitungan, **When** pengguna membuka entri lama, **Then** rincian memakai harga emas saat perhitungan. 

#### **Mockup** 



<!-- Start of picture text -->
Riwayat Perhitungan<br><!-- End of picture text -->



<!-- Start of picture text -->
Siti Aminah (fiktif) · Muzaki<br><!-- End of picture text -->



<!-- Start of picture text -->
Baitulmal Tazkia Riwayat Perhitungan Siti Aminah (fiktif) · Muzaki<br>Beranda<br>Tanggal Jenis Status Zakat Aksi<br>Hitung Zakat 25 Nov 2026 Penghasilan Wajib zakat Rp275.000 Buka·Hapus<br>Riwayat 20 Nov 2026 Maal Belum haul Rp0 Bue· us<br>Dasar Hukum 12 Nov 2026 Maal Wajib zakat Rp4.000.000 Buka·Hapus<br>Checklist<br>Rincian entri 12 Nov 2026<br>Harga emas saat itu Rp1.500.000<br>Total harta Rp160.000.000<br>Zakat Rp4.000.000<br>angan data fiktif; belum disetujui BMTZ.<br><!-- End of picture text -->

#### _Mockup FR-KZKS-05_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Tabel riwayat|Tabel|Tanggal, jenis, status, zakat; paginasi|
|Buka|Tautan|Rincian dan parameter saat itu|
|Hapus|Tombol|Meminta konfirmasi|



#### Pesan galat: “Belum ada perhitungan.” 

**Test Scenario ringkas** (TS-KZKS-05; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|3 perhitungan lalu buka Riwayat|3 entri, terbaru di atas|
|Kebalikan|Simpan lalu buka rincian|Isi sama dengan hasil|
|(Inverse)||awal|
|Batas|0 entri / 1 entri / lebih dari 1 halaman|Pesan kosong / 1 baris /|
|(Boundary)||paginasi|
|Kondisi galat<br>(Error)|Pengguna A membuka ID entri milik B|Ditolak|
|Silang (Cross-<br>check)|Jumlah entri di layar dibanding jumlah<br>perhitungan yang dilakukan|Sama|



#### _FR-KZKS-06 Cek ketaatan syariah_ **_[DRAF]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Must (awal: High)|
|Sumber|SRS draf awal Oktober 2026 (FR-006), disempurnakan|
|Aktor|Muzaki|
|Use case|UC-04|
|Task|T-04|



Atribut Isi 

proses Ref BR BR-02, BR-03 Modul M2 

Deskripsi Sistem harus menjalankan enam aturan pada setiap hasil dan menampilkan status “Sesuai” atau “Perlu Ditinjau” beserta alasan per aturan. R-01 Nisab: hasil “wajib” hanya bila nisab terpenuhi. R-02 Haul: untuk zakat maal hasil “wajib” hanya bila haul terisi dan terpenuhi. R-03 Jenis harta: hanya jenis yang dikenal sistem. R-04 Tarif: tarif yang dipakai sama dengan tarif pada versi rumus yang disahkan. R-05 Kesegaran harga: harga emas dan perak diperbarui tidak lebih dari batas usia (bawaan 30 hari) **[USULAN]** . R-06 Pengesahan: versi rumus berstatus “Disahkan” (FR-KZKS-12). Status “Sesuai” bila keenam aturan lulus. 

#### **Acceptance criteria** 

- **Given** perhitungan maal valid, harga emas diperbarui 5 hari lalu, dan rumus berstatus Disahkan, **When** hasil tampil, **Then** status “Sesuai” dan keenam aturan tertulis lulus. 

- **Given** harga emas terakhir diperbarui 45 hari lalu, **When** hasil tampil, **Then** status “Perlu Ditinjau” dengan alasan “Harga emas belum diperbarui lebih dari 30 hari”. 

- **Given** jenis harta “lainnya”, **When** hasil tampil, **Then** status “Perlu Ditinjau” dengan alasan R-03. 

- **Given** tanggal mulai haul kosong pada zakat maal, **When** hasil tampil, **Then** status “Perlu Ditinjau” dengan alasan R-02 dan hasil tidak dinyatakan wajib. 

- **Given** tidak ada versi rumus berstatus Disahkan, **When** hasil tampil, **Then** status “Perlu Ditinjau” dengan alasan R-06. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Cek Ketaatan Syariah Siti Aminah (fiktif) · Muzaki<br>KZKS· Penghimpunan<br>Beranda<br>Status kepatuhan<br>Hitung Zakat Perlu Ditinjau Perlu Ditinjau<br>Riwayat Lulus R-01 Nisab Nisab terpenuhi<br>Dasar Hukum LulusR-02 Haul Haul 365 hari<br>Checklist LulusR-03 Jenis harta Jenis harta dikenal<br>LulusR-04 Tarif Tarif sesuai versi rumus<br>Gagal R-05 Kesegaran harga Harga emas belum diperbarui lebih dari 30 hari<br>Terakhir diperbarui 45 hari lalu<br>Lulus R-06 Pengesahan rumus Rumus versi 1 berstatus Disahkan<br><!-- End of picture text -->

#### _Mockup FR-KZKS-06_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Lencana status|Lencana|Hijau = Sesuai; kuning = Perlu Ditinjau|



|Elemen|Jenis|Perilaku|
|---|---|---|
|Daftar aturan R-01 sampai R-06|Daftar|Lulus atau gagal beserta alasan|
|Rincian|Panel lipat|Nilai parameter yang diuji|



Pesan galat: “Pengecekan belum selesai.” 

**Test Scenario ringkas** (TS-KZKS-06; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Kasus valid lengkap|Sesuai; 6 aturan lulus|
|Benar (Right)|Satu aturan gagal (R-05)|Perlu Ditinjau; alasan R-05|
|Kebalikan<br>(Inverse)|Perbaiki penyebab lalu hitung ulang|Status kembali Sesuai|
|Batas (Boundary)|Usia harga 30 hari / 31 hari|Lulus / Gagal|
|Kondisi galat|Layanan cek gagal|Pengecekan belum selesai;|
|(Error)||galat tercatat|
|Silang (Cross-<br>check)|Jumlah alasan di layar dibanding<br>jumlah aturan gagal|Sama|



_FR-KZKS-07 Checklist kepatuhan dan panduan penyaluran_ **_[DRAF]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Should (awal: Medium)|
|Sumber|SRS draf awal Oktober 2026 (FR-007), disempurnakan|
|Aktor|Muzaki|
|Use case|UC-05|
|Task|T-05|
|proses||
|Ref BR|BR-03|
|Modul|M2|
|Deskripsi|Untuk hasil “Wajib zakat”, sistem harus menampilkan checklist tiga langkah<br>(Hitung, Bayar, Salurkan ke lembaga resmi) yang dapat ditandai selesai beserta<br>progres, dan panduan penyaluran berisi cara menyalurkan ke lembaga<br>pengelola zakat resmi. Penanda pengguna login disimpan; pengguna tanpa login<br>hanya pada sesi.|



#### **Acceptance criteria** 

- **Given** hasil “Wajib zakat”, **When** hasil tampil, **Then** checklist tiga langkah tampil dengan langkah Hitung otomatis selesai. 

- **Given** langkah Bayar ditandai, **When** pengguna login membuka ulang halaman, **Then** progres 2 dari 3 (67%) tetap tersimpan. 

- **Given** hasil “Belum wajib zakat”, **When** hasil tampil, **Then** checklist tidak tampil dan panduan umum tetap dapat dibuka. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Checklist Kepatuhan Siti Aminah (fiktif) · Muzaki<br>KZKS· Penghimpunan<br>Beranda<br>Langkah kewajiban zakat Panduan penyaluran<br>Hitung Zakat 1. Hitung zakat 1. Pilih lembaga pengelola zakat resmi.<br>2. Siapkan bukti perhitungan dari riwayat.<br>Riwayat 2. Bayar zakat 3. Serahkan zakat dan simpan bukti penerimaan.<br>Dasar Hukum 3. Salurkan ke lembaga resmi Daftar lembaga resmi<br>Checklist<br>2 dari 3 selesai (67%)<br><!-- End of picture text -->

#### _Mockup FR-KZKS-07_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Checklist|Daftar kotak<br>centang|Hitung (otomatis), Bayar, Salurkan|
|Progres|Bilah|Menampilkan n dari 3 dan persen|
|Panduan<br>penyaluran|Panel|Daftar langkah dan lembaga resmi (konten dari<br>Admin)|



Pesan galat: “Penanda gagal disimpan, coba lagi.” 

**Test Scenario ringkas** (TS-KZKS-07; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Hasil wajib|Checklist tampil; Hitung<br>selesai|
|Benar (Right)|Hasil belum wajib|Checklist tidak tampil|
|Kebalikan<br>(Inverse)|Tandai lalu batalkan tanda|Progres kembali|
|Batas (Boundary)|0 / 3 langkah selesai|0% / 100%|
|Silang (Cross-<br>check)|Progres di layar dibanding data<br>tersimpan|Sama|



#### _FR-KZKS-08 Registrasi dan login pengguna_ **_[USULAN]_** 

Atribut Isi Prioritas Should (awal: Medium) Sumber Penyempurnaan SRS (hasil analisis kesenjangan); butuh persetujuan 

Atribut Isi Aktor Muzaki, Admin, Ahli syariah Use case UC-07 Task T-07 proses Ref BR BR-01 Modul M5 Deskripsi Sistem harus menyediakan registrasi Muzaki (email dan kata sandi minimal 8 karakter), verifikasi email, login, dan atur ulang kata sandi. Admin dan Ahli syariah memakai layar login bersama (FR Umum 1) dengan akun yang dibuat Admin. Perhitungan tanpa akun tetap diperbolehkan. 

#### **Acceptance criteria** 

- **Given** email belum terdaftar, **When** pengguna mendaftar dengan kata sandi 8 karakter atau lebih, **Then** akun dibuat dan tautan verifikasi dikirim. 

- **Given** email sudah terdaftar, **When** pengguna mendaftar lagi, **Then** sistem menolak dengan pesan “Email sudah terdaftar”. 

- **Given** kata sandi salah, **When** pengguna menekan Masuk, **Then** pesan umum “Email atau kata sandi salah” tampil tanpa menyebut bagian yang salah. 

- **Given** akun dinonaktifkan, **When** pemilik menekan Masuk, **Then** login ditolak. 

#### **Mockup** 



<!-- Start of picture text -->
Daftar Akun Muzaki<br>Email *<br>siti.aminah@contoh.id<br>Kata sandi *<br>Kata sandi minimal 8 karakter<br>Ulangi kata sandi *<br>Saya menyetujui pemrosesan data pribadi<br>Daftar<br>Sudah punya akun? Masuk<br><!-- End of picture text -->

_Mockup FR-KZKS-08_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Email|Kolom teks|Wajib; format email|
|Kata sandi|Kolom tersembunyi|Wajib; minimal 8 karakter|
|Daftar, Masuk|Tombol|Memvalidasi dan memproses|
|Lupa kata sandi|Tautan|Mengirim tautan atur ulang|



Pesan galat: “Email sudah terdaftar.”; “Kata sandi minimal 8 karakter.”; “Email atau kata sandi salah.” 

**Test Scenario ringkas** (TS-KZKS-08; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Daftar dengan data valid|Akun dibuat; email verifikasi<br>terkirim|
|Benar (Right)|Login benar|Sesi dimulai sesuai peran|
|Batas (Boundary)|Kata sandi 7 / 8 karakter|Ditolak / Diterima|
|Kondisi galat<br>(Error)|Email duplikat; sandi salah; akun<br>nonaktif|Ditolak dengan pesan sesuai|
|Silang (Cross-<br>check)|Sandi di basis data|Tersimpan sebagai hash, bukan<br>teks|



_FR-KZKS-09 Pengelolaan konten dasar hukum_ **_[USULAN]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Should (awal: Medium)|
|Sumber|Penyempurnaan SRS (hasil analisis kesenjangan); butuh persetujuan|
|Aktor|Admin|
|Use case|UC-09|
|Task|T-04, T-08|
|proses||
|Ref BR|BR-05|
|Modul|M3|
|Deskripsi|Admin harus dapat menambah, mengubah, dan menonaktifkan rujukan dasar<br>hukum (jenis sumber, judul, ringkasan, tautan, tanggal verifikasi, jenis hasil<br>terkait). Sistem tidak mengizinkan penonaktifan rujukan aktif terakhir pada<br>suatu jenis hasil.|



#### **Acceptance criteria** 

- **Given** Admin login, **When** menambah rujukan lengkap untuk jenis hasil “Wajib zakat penghasilan”, **Then** rujukan tampil pada hasil berikutnya. 

- **Given** satu-satunya rujukan aktif suatu jenis hasil, **When** Admin menonaktifkannya, **Then** sistem menolak dengan pesan alasan. 

- **Given** judul kosong, **When** Admin menyimpan, **Then** sistem menolak dan menyebut kolom yang kurang. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Kelola Dasar Hukum Rudi Admin (fiktif) · Admin<br>Beranda<br>Daftar rujukan Tambah rujukan<br>Parameter Inpnf Jenis Status Verifikasi Jenis sumber *<br>Fatwa<br>Dasar Hukum [Contoh] Fatwa zakatpenghasilan Fatwa Aktif 01 Okt2026 Judul *<br>Log AuditAkun [Contoh] Ketentuan nisab dantarif lembagaKetentuan Aktif 01 Okt2026 Ringkasan *[Contoh] Judul rujukan<br>[Contoh] Rujukan lama Peraturan Nonaktif 01 Jan 2025 Ringkasan isi rujukan<br>Tautan<br>https://contoh.id<br>Jenis hasil terkait *<br>Wajib zakat penghasilan▼<br>Simpan Batal<br>engan data fiktif; belum disetujui BMTZ.<br>Mockup FR-KZKS-09<br>Elemen Jenis Perilaku<br>Daftar rujukan Tabel Judul, jenis, status, tanggal verifikasi<br>Formulir rujukan Formulir Jenis sumber, judul, ringkasan, tautan, tanggal, jenis<br>hasil<br>Aktifkan,  Tombol Mengubah status<br>Nonaktifkan<br><!-- End of picture text -->

Pesan galat: “Judul wajib diisi.”; “Minimal satu rujukan aktif harus tersisa.” 

**Test Scenario ringkas** (TS-KZKS-09; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Tambah rujukan valid|Muncul pada hasil terkait|
|Kebalikan (Inverse)|Nonaktifkan lalu aktifkan|Muncul kembali|
|Batas (Boundary)|Nonaktifkan rujukan terakhir|Ditolak|
|Kondisi galat (Error)|Judul kosong; tautan tidak valid|Ditolak|
|Silang (Cross-check)|Jumlah aktif di Admin dibanding di hasil|Sama|



_FR-KZKS-10 Validasi input dan penanganan galat_ **_[USULAN]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Must (awal: High)|
|Sumber|Penyempurnaan SRS (hasil analisis kesenjangan); butuh persetujuan|
|Aktor|Muzaki, Admin|
|Use case|UC-01, UC-02|
|Task|T-01|
|proses||
|Ref BR|BR-01, BR-02|
|Modul|M1|
|Deskripsi|Sistem harus memvalidasi seluruh masukan di sisi peramban dan di server<br>sesuai kamus data (3.1.1.2): kolom wajib, tipe angka, tidak negatif, batas<br>maksimum Rp1.000.000.000.000, gram maksimal 3 desimal, dan pemisah<br>ribuan titik diterima. Pesan galat harus menyebut kolom dan cara memperbaiki.|



#### **Acceptance criteria** 

- **Given** kolom wajib kosong, **When** Muzaki menekan Hitung, **Then** sistem menolak dan menyebut kolom yang kurang. 

- **Given** nilai negatif atau huruf, **When** Muzaki menekan Hitung, **Then** sistem menolak dengan pesan “Masukkan angka 0 atau lebih”. 

- **Given** masukan “15.000.000”, **When** Muzaki menekan Hitung, **Then** sistem menafsirkannya sebagai 15000000. 

- **Given** nilai di atas Rp1.000.000.000.000, **When** Muzaki menekan Hitung, **Then** sistem menolak dengan pesan batas maksimum. 

- **Given** permintaan langsung ke API dengan nilai tidak valid, **When** server menerima, **Then** server menolak dengan kode 422. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Validasi Input Siti Aminah (fiktif) · Muzaki<br>KZKS· Penghimpunan<br>Beranda<br>Periksa kembali isian Anda: Penghasilan bruto, Pengeluaran pokok.<br>Hitung Zakat<br>Penghasilan bruto (Rp) * Pengeluaran pokok (Rp) *<br>Riwayat -15.000<br>Dasar Hukum Masukan angka 0 atau lebih. Pengeluaran wajib diisi.<br>Checklist Hitung<br>data fiktif; belum disetujui BMTZ.<br><!-- End of picture text -->

_Mockup FR-KZKS-10_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Pesan galat|Teks di bawah kolom|Muncul di bawah kolom yang salah|
|Ringkasan galat|Banner|Daftar kolom bermasalah|



Pesan galat: “Kolom wajib diisi.”; “Masukkan angka 0 atau lebih.”; “Nilai melebihi batas maksimum.” 

**Test Scenario ringkas** (TS-KZKS-10; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Semua kolom valid|Diproses|
|Batas (Boundary)|Nilai 0 / -1|Diterima (bila boleh) /<br>Ditolak|
|Batas (Boundary)|1.000.000.000.000 / 1.000.000.000.001|Diterima / Ditolak|
|Batas (Boundary)|Gram 3 desimal / 4 desimal|Diterima / Ditolak|
|Kondisi galat<br>(Error)|Huruf, simbol, spasi, kosong; API<br>langsung|Ditolak; 422 di server|
|Silang (Cross-<br>check)|Aturan klien dibanding aturan server|Sama|



_FR-KZKS-11 Log audit perubahan parameter_ **_[USULAN]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Should (awal: Medium)|
|Sumber|Penyempurnaan SRS (hasil analisis kesenjangan); butuh persetujuan|
|Aktor|Admin|
|Use case|UC-10|
|Task|T-08|
|proses||
|Ref BR|BR-04|
|Modul|M4|
|Deskripsi|Sistem harus mencatat setiap perubahan parameter: pelaku, waktu, parameter,<br>nilai lama, nilai baru, tanggal berlaku, dan alasan. Log tidak dapat diubah atau<br>dihapus oleh peran mana pun lewat aplikasi, dan dapat difilter berdasarkan<br>periode.|



#### **Acceptance criteria** 

- **Given** Admin mengubah harga emas, **When** perubahan disimpan, **Then** log baru memuat pelaku, waktu, nilai lama dan baru, tanggal berlaku, dan alasan. 

- **Given** log tersedia, **When** pengguna mana pun mencoba mengubah atau menghapus entri, **Then** sistem tidak menyediakan aksi itu dan permintaan langsung ditolak. 

- **Given** rentang tanggal awal setelah akhir, **When** Admin menyaring, **Then** sistem menolak dengan pesan “Tanggal akhir tidak boleh sebelum tanggal awal”. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Log Audit Parameter Rudi Admin (fiktif) - Admin<br>KZKS· Penghimpunan<br>Beranda<br>Periode: 01/11 - 25/11/2026 Parameter: Semua Ekspor CSV<br>Parameter<br>Dasar Hukum Waktu Pelaku Parameter Lama - Baru Alasan<br>Log Audit 25 Nov 09:12 Rudi Admin Harga emas 1.500.000 → 1.600.000 Mengikuti harga pasar<br>20 Nov 10:03 Rudi Admin Harga perak 19.500 – 20.000 Pembaruan berkala<br>Akun<br>01 Okt 08:30 Rudi Admin Tarif - 2,5% Inisialisasi<br>engan data fiktif; belum disetujui BMTZ.<br><!-- End of picture text -->

#### _Mockup FR-KZKS-11_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Tabel log|Tabel|Waktu, pelaku, parameter, lama, baru, alasan|
|Filter periode|Rentang tanggal|Awal tidak melewati akhir|
|Ekspor CSV|Tombol|Opsional|



Pesan galat: “Tanggal akhir tidak boleh sebelum tanggal awal.”; “Tidak ada data.” 

**Test Scenario ringkas** (TS-KZKS-11; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Ubah parameter|1 entri log baru|
|Kebalikan (Inverse)|Entri log dibanding nilai di halaman parameter|Konsisten|
|Batas (Boundary)|Periode awal sama dengan akhir|Diterima|
|Kondisi galat (Error)|Hapus entri lewat API|Ditolak|
|Silang (Cross-check)|Jumlah entri dibanding jumlah perubahan|Sama|



_FR-KZKS-12 Pengesahan versi rumus oleh ahli syariah_ **_[USULAN]_** 

|Atribut|Isi|
|---|---|
|Prioritas|Should (awal: Medium)|
|Sumber|Penyempurnaan SRS (hasil analisis kesenjangan); butuh persetujuan|
|Aktor|Ahli syariah, Admin|
|Use case|UC-11|
|Task|T-04, T-08|
|proses||
|Ref BR|BR-02|



Atribut Isi Modul M2 Deskripsi Sistem harus menyimpan versi rumus beserta parameter acuannya dengan status Draf, Disahkan, atau Ditolak. Ahli syariah dapat mengesahkan atau menolak versi dengan catatan. Hanya satu versi Disahkan yang aktif. Bila Ahli syariah bekerja di luar sistem, Admin mencatat pengesahan beserta nama dan tanggal **[DUGAAN]** . 

#### **Acceptance criteria** 

- **Given** versi rumus v1 berstatus Draf, **When** Ahli syariah mengesahkan, **Then** status Disahkan dengan nama dan tanggal tercatat serta menjadi versi aktif. 

- **Given** versi baru disahkan, **When** versi lama masih aktif, **Then** versi lama menjadi tidak aktif. 

- **Given** tidak ada versi Disahkan, **When** hasil tampil, **Then** hasil diberi label “Rumus belum disahkan”. 

- **Given** catatan kosong, **When** Ahli syariah menolak versi, **Then** sistem menolak dan meminta catatan. 

#### **Mockup** 



<!-- Start of picture text -->
Baitulmal Tazkia Pengesahan Versi Rumus Ust. Fulan (fiktif) · Ahli syariah<br>Beranda<br>Daftar versi Rincian v2 (Draf)<br>Versi Rumus Versi Status Tanggal Zakat penghasilan 2,5% x bersih<br>v2 Draf 24 Nov 2026 Zakat maal 2,5% x total harta<br>v1 Disahkan 01 Okt 2026 Nisab emas 85 g<br>Haul 354 hari<br>Catatan *<br>Rumus sesuai kajian<br>Sahkan Tolak<br><!-- End of picture text -->

#### _Mockup FR-KZKS-12_ 

|Elemen|Jenis|Perilaku|
|---|---|---|
|Daftar versi|Tabel|Versi, status, tanggal, pengesah|
|Rincian rumus|Panel|Rumus dan parameter acuan|
|Sahkan, Tolak|Tombol|Tolak mewajibkan catatan|



Pesan galat: “Catatan wajib diisi saat menolak.” 

**Test Scenario ringkas** (TS-KZKS-12; lengkap di 04-pengujian-dan-penerimaan/TestScenario/) 

|Teknik|Skenario|Hasil diharapkan|
|---|---|---|
|Benar (Right)|Sahkan v1|Aktif; nama dan tanggal<br>tercatat|
|Kebalikan<br>(Inverse)|Sahkan v2 setelah v1|v1 nonaktif|
|Batas (Boundary)|0 versi disahkan|Label “Rumus belum<br>disahkan”|
|Kondisi galat<br>(Error)|Tolak tanpa catatan; Muzaki<br>memanggil API|Ditolak; 403|
|Silang (Cross-<br>check)|Versi aktif di hasil dibanding di daftar|Sama|



### **3.3 Usability requirements (Persyaratan Kegunaan)** 

|ID|Kategori|Kebutuhan|Ukuran|Status|
|---|---|---|---|---|
|NFR-<br>U1|Usability|Antarmuka dapat dipakai<br>pada layar telepon dan<br>laptop|Lebar minimal 360 px<br>tanpa gulir horizontal|DRAF|
|NFR-<br>U2|Usability|Pesan galat menjelaskan<br>cara memperbaiki masukan|Setiap penolakan<br>menyebut kolom dan<br>alasan|USULAN|
|NFR-<br>U3|Usability|Pengguna baru<br>menyelesaikan satu<br>perhitungan tanpa bantuan|Maksimal 2 menit pada<br>UAT dengan 5 pengguna|USULAN|
|NFR-<br>U4|Aksesibilitas|Antarmuka memenuhi<br>pedoman aksesibilitas|WCAG 2.1 level AA untuk<br>kontras, label kolom, dan<br>navigasi papan ketik|USULAN|



### **3.4 Performance requirements (Persyaratan Kinerja)** 

|ID|Kategori|Kebutuhan|Ukuran|Status|
|---|---|---|---|---|
|NFR-|Kinerja|Hasil perhitungan|Maksimal 2 detik pada persentil ke-95|DRAF|
|P1||tampil cepat|dengan 50 pengguna bersamaan||
|NFR-|Kapasitas|Kapasitas|Dirancang untuk 10.000 akun dan 100|USULAN|
|P2||pengguna dan data|pengguna bersamaan; angka<br>menunggu konfirmasi||



### **3.5 Logical database requirements (Persyaratan Basis Data Logis)** 

|Entitas|Isi utama|Datapribadi|Masa simpan|
|---|---|---|---|
|Pengguna|Email, hash sandi, peran, status|Ya|Selama akun<br>aktif|
|Perhitungan|Jenis, masukan, hasil, status, salinan|Ya (data|Menunggu|
|(riwayat)|parameter, waktu|keuangan)|ketentuan|
|Parameter|Nama, nilai, tanggal berlaku,|Tidak|Tetap|



|Entitas|Isi utama|Datapribadi|Masa simpan|
|---|---|---|---|
|syariah|pengubah|||
|Versi rumus|Rumus, parameter acuan, status,<br>pengesah, tanggal|Tidak<br>langsung|Tetap|
|Rujukan dasar<br>hukum|Jenis, judul, ringkasan, tautan,<br>tanggal verifikasi, jenis hasil, status|Tidak|Tetap|
|Progres checklist|Pengguna, perhitungan, langkah<br>selesai|Ya|Mengikuti<br>riwayat|
|Log audit|Pelaku, waktu, parameter, nilai lama<br>dan baru, alasan|Tidak<br>langsung|Tidak dihapus|



### **3.6 Design constraints (Batasan Desain)** 

|ID|Batasan|
|---|---|
|DC-01|Arsitektur berlapis (controller, service, repository); aturan perhitungan hanya di<br>service pada server|
|DC-0<br>2|Parameter dan rujukan disimpan di basis data, bukan konstanta kode|
|DC-0<br>3|Nilai uang memakai bilangan bulat atau desimal tepat, tidak memakai bilangan<br>pecahan biner (float)|
|DC-0<br>4|Pembatasan akses diterapkan di satu tempat terpusat|
|DC-0<br>5|Pengembangan memakai data sintetis|
|DC-0<br>6|Bahasa pemrograman dan basis data ditetapkan arsitek; belum ditentukan|



### **3.7 Standards compliance (Kepatuhan pada Standar)** 

|ID|Standar|Dampak|Status|
|---|---|---|---|
|STD-0<br>1|UU No. 27 Tahun 2022 (PDP)|Dasar NFR-S4|Berlaku|
|STD-0<br>2|UU No. 23 Tahun 2011 dan ketentuan<br>MUI serta BAZNAS|Dasar nisab, tarif, haul,<br>dasar hukum|**Perlu**<br>**diverifikasi**|
|STD-0|WCAG 2.1 level AA|Dasar NFR-U4|USULAN|
|3||||
|STD-0<br>4|OWASP Top 10|Acuan uji keamanan|USULAN|



### **3.8 Software system attributes (Atribut Sistem Perangkat Lunak)** 

|ID|Kategori|Kebutuhan|Ukuran|Status|
|---|---|---|---|---|
|NFR-|Keamanan|Kata sandi disimpan|Kata sandi minimal 8|USULAN|
|S1||dengan hashing yang|karakter; sesi maksimal 8||



|ID|Kategori|Kebutuhan|Ukuran|Status|
|---|---|---|---|---|
|||sesuai (bcrypt atau<br>argon2)|jam||
|NFR-<br>S2|Keamanan|Data keuangan riwayat<br>dienkripsi saat transit<br>dan saat disimpan|TLS 1.2 atau lebih baru;<br>enkripsi at-rest AES-256|DRAF|
|NFR-<br>S3|Privasi|Data pengguna tidak<br>dibagikan ke pihak<br>ketiga|Tidak ada pelacak atau<br>analitik pihak ketiga tanpa<br>persetujuan; diperiksa lewat<br>inspeksi permintaan<br>jaringan|DRAF|
|NFR-<br>S4|Privasi|Kepatuhan UU<br>Pelindungan Data<br>Pribadi|Persetujuan saat registrasi;<br>pengguna dapat menghapus<br>riwayat dan akun; retensi<br>menunggu ketentuan|USULAN|
|NFR-|Keamanan|Pembatasan akses|Permintaan tidak sah|USULAN|
|S5||menurut peran<br>diperiksa di server|langsung ke API ditolak<br>(403)||
|NFR-<br>S6|Keamanan|Tidak ada kredensial di<br>kode maupun riwayat<br>repository|Pemindai rahasia pada<br>pipeline lulus|USULAN|
|NFR-<br>A1|Akurasi|Hasil perhitungan sesuai<br>rumus yang disahkan<br>ahli syariah|100% kasus uji rumus lulus;<br>selisih Rp0 terhadap<br>perhitungan acuan ahli|DRAF|
|NFR-<br>M1|Pemeliharaan|Parameter dapat diubah<br>tanpa mengubah kode<br>atau menerapkan ulang<br>aplikasi|Perubahan berlaku tanpa<br>deploy|DRAF|
|NFR-<br>M2|Pemeliharaan|Aplikasi dapat<br>dijalankan dari<br>repository hanya dengan<br>mengikuti dokumentasi|Instalasi oleh orang di luar<br>tim berhasil|USULAN|
|NFR-<br>R1|Ketersediaan|Layanan tersedia|Uptime minimal 99% per<br>bulan (maksimal sekitar 7,2<br>jam henti per bulan)|DRAF|
|NFR-<br>R2|Keandalan|Pencadangan dan<br>pemulihan data|Cadangan harian; RPO 24<br>jam; RTO 4 jam|USULAN|
|NFR-<br>C1|Kompatibilitas|Berjalan di peramban<br>modern|Dua versi terbaru Chrome,<br>Edge, Firefox, dan Safari|USULAN|
|NFR-<br>L1|Lokalisasi|Bahasa dan mata uang|Bahasa Indonesia; rupiah<br>(IDR); format angka titik<br>ribuan|USULAN|



### **3.9 Supporting information (Informasi Pendukung)** 

#### **3.9.1 Parameter acuan sintetis untuk contoh** 

|Parameter|Nilai contoh|Catatan|
|---|---|---|
|Harga emas per gram|Rp1.500.000|Sintetis; bukan harga resmi|
|Nisab emas|85 gram = Rp127.500.000|Verifikasi|
|Nisab bulanan penghasilan|Rp10.625.000|Turunan|
|Nisab perak|595 gram|Verifikasi|
|Tarif|2,5%|Verifikasi|
|Haul|354 hari|Tahun hijriah; verifikasi|
|Batas usia harga|30 hari|Usulan|



#### **3.9.2 Status versi rumus [USULAN]** 



<!-- Start of picture text -->
versi baru disahkan<br>Disahkan Nonaktif<br>disahkan ahli<br>Draf ditolak + catatan<br>direvisi Ditolak<br><!-- End of picture text -->

#### _Status versi rumus_ 

**3.9.3 Dokumentasi untuk pengguna [USULAN]** 

|Dokumen|Pembaca|Isi|
|---|---|---|
|Panduan pengguna|Muzaki|Cara hitung, arti status, arti pesan galat|
|Panduan Admin|Admin|Mengelola parameter, rujukan, log|
|Panduan pemasangan|Administrator|Pemasangan, cadangan, pemulihan|



## **4. Verification (Verifikasi)** 

Metode: **T** = uji, **I** = inspeksi, **D** = demonstrasi. 

|ID|Metode|Cara verifikasi|
|---|---|---|
|FR-KZKS-01,|T, D|Uji kasus acuan dan nilai batas; bandingkan dengan|
|02||perhitungan ahli (selisih Rp0)|
|FR-KZKS-03,|T, D|Uji peran dan 403; demonstrasi dengan Admin dan|
|09, 12||ahli syariah|
|FR-KZKS-04,|T, D|Uji integrasi per acceptance criteria|
|05, 07|||
|FR-KZKS-06|T|Uji tiap aturan R-01 sampai R-06 dan batas 30/31 hari|



|ID|Metode|Cara verifikasi|
|---|---|---|
|FR-KZKS-08|T, I|Uji registrasi dan login; inspeksi hash sandi|
|FR-KZKS-10|T|Uji nilai batas; uji API langsung (422)|
|FR-KZKS-11|T, I|Uji log setelah perubahan; inspeksi bahwa log tidak<br>dapat diubah|
|NFR (semua)|Lihat kolom<br>metode di 5.3|Uji beban, inspeksi, dan demonstrasi UAT|



Kasus uji per FR ada di 04-pengujian-dan-penerimaan/Test-Scenario/TS-KZKS-01 sampai TSKZKS-12. 

## **5. Appendices (Lampiran)** 

### **5.1 Glosarium istilah domain** 

|Istilah|Arti|
|---|---|
|Muzaki|Orang yang wajib membayar zakat|
|Mustahik|Penerima zakat|
|Nisab|Batas minimum harta yang wajib dizakati|
|Haul|Kepemilikan harta selama satu tahun hijriah|
|Zakat maal|Zakat atas harta (tabungan, emas, perak, investasi, perdagangan)|
|Zakat<br>penghasilan|Zakat atas pendapatan atau profesi|
|Pengeluaran<br>pokok|Kebutuhan dasar yang dapat dikurangkan sebelum menghitung zakat<br>penghasilan**[DUGAAN]**|
|Versi rumus|Kumpulan rumus dan parameter acuan yang disahkan ahli syariah|
|Ahli syariah|Pakar yang mengesahkan rumus dan aturan|
|BAZNAS|Badan Amil Zakat Nasional|
|MUI|Majelis Ulama Indonesia|



### **5.2 Akronim dan singkatan** 

BRS, SRS, FR, NFR, RTM, UAT, API, CR (change request), PIC (person in charge), MoSCoW, UU PDP, WCAG, RPO (recovery point objective), RTO (recovery time objective). 

### **5.3 Requirements Traceability Matrix (RTM)** 

#### **Penelusuran kebutuhan fungsional** 

|||||Ref|Task|Use|||
|---|---|---|---|---|---|---|---|---|
|ID|Modul|MoSCoW|Sumber|BR|proses|case|Kasus uji|Status|
|FR-|M1|Must|FR-001|BR-|T-01,|UC-0|TS-|Draf|
|KZKS-||||01|T-03|1|KZKS-01 (8||



|ID|Modul|MoSCoW|Sumber|Ref<br>BR|Task<br>proses|Use<br>case|Kasus uji|Status|
|---|---|---|---|---|---|---|---|---|
|01|||||||skenario;<br>AC 4)||
|FR-<br>KZKS-<br>02|M1|Must|FR-002|BR-<br>01|T-01,<br>T-03|UC-0<br>2|TS-<br>KZKS-02<br>(7<br>skenario;<br>AC 5)|Draf|
|FR-<br>KZKS-<br>03|M4|Must|FR-003|BR-<br>04|T-02,<br>T-08|UC-0<br>8|TS-<br>KZKS-03<br>(5<br>skenario;<br>AC 4)|Draf|
|FR-<br>KZKS-<br>04|M3|Should|FR-004|BR-<br>05|T-04|UC-0<br>3|TS-<br>KZKS-04<br>(4<br>skenario;<br>AC 3)|Draf|
|FR-<br>KZKS-<br>05|M5|Could|FR-005|BR-<br>01|T-07|UC-0<br>6|TS-<br>KZKS-05<br>(5<br>skenario;<br>AC 4)|Draf|
|FR-<br>KZKS-<br>06|M2|Must|FR-006|BR-<br>02,<br>BR-<br>03|T-04|UC-0<br>4|TS-<br>KZKS-06<br>(6<br>skenario;<br>AC 5)|Draf|
|FR-|M2|Should|FR-007|BR-|T-05|UC-0|TS-|Draf|
|KZKS-<br>07||||03||5|KZKS-07<br>(5<br>skenario;<br>AC 3)||
|FR-<br>KZKS-<br>08|M5|Should|Penyempurnaan|BR-<br>01|T-07|UC-0<br>7|TS-<br>KZKS-08<br>(5<br>skenario;<br>AC 4)|Usulan|
|FR-<br>KZKS-<br>09|M3|Should|Penyempurnaan|BR-<br>05|T-04,<br>T-08|UC-0<br>9|TS-<br>KZKS-09<br>(5<br>skenario;<br>AC 3)|Usulan|



|ID|Modul|MoSCoW|Sumber|Ref<br>BR|Task<br>proses|Use<br>case|Kasus uji|Status|
|---|---|---|---|---|---|---|---|---|
|FR-<br>KZKS-<br>10|M1|Must|Penyempurnaan|BR-<br>01,<br>BR-<br>02|T-01|UC-0<br>1,<br>UC-0<br>2|TS-<br>KZKS-10 (6<br>skenario;<br>AC 5)|Usulan|
|FR-<br>KZKS-<br>11|M4|Should|Penyempurnaan|BR-<br>04|T-08|UC-1<br>0|TS-<br>KZKS-11 (5<br>skenario;<br>AC 3)|Usulan|
|FR-<br>KZKS-<br>12|M2|Should|Penyempurnaan|BR-<br>02|T-04,<br>T-08|UC-1<br>1|TS-<br>KZKS-12 (5<br>skenario;<br>AC 4)|Usulan|



#### **Penelusuran kebutuhan non-fungsional** 

|ID|Kategori|MoSCoW|Ref BR|Metode veri|fikasi<br>Status|
|---|---|---|---|---|---|
|NFR-U1|Usability|Must|BR-01|T, D|DRAF|
|NFR-U2|Usability|Must|BR-01|T|USULAN|
|NFR-U3|Usability|Should|BR-01|D|USULAN|
|NFR-U4|Aksesibilitas|Should|BR-01|I, T|USULAN|
|NFR-P1|Kinerja|Must|BR-01|T|DRAF|
|NFR-P2|Kapasitas|Should|BR-01|T|USULAN|
|NFR-S1|Keamanan|Must|BR-02|I|USULAN|
|NFR-S2|Keamanan|Must|BR-02|I, T|DRAF|
|NFR-S3|Privasi|Must|BR-02|I|DRAF|
|NFR-S4|Privasi|Must|BR-02|I, D|USULAN|
|NFR-S5|Keamanan|Must|BR-04|T|USULAN|
|NFR-S6|Keamanan|Must|BR-02|I|USULAN|
|NFR-A1|Akurasi|Must|BR-02|T|DRAF|
|NFR-M1|Pemeliharaan|Must|BR-04|T|DRAF|
|NFR-M2|Pemeliharaan|Should|BR-04|D|USULAN|
|NFR-R1|Ketersediaan|Should|BR-01|T|DRAF|
|NFR-R2|Keandalan|Should|BR-01|D|USULAN|
|NFR-C1|Kompatibilitas|Should|BR-01|T|USULAN|
|NFR-L1|Lokalisasi|Must|BR-01|I|USULAN|
|**Matriks BR**|**terhadap FR dan**|**NFR**||||
|BR<br>Ke|butuhan bisnis||Functio|nal|Non-functional|
|BR-<br>Pen|gguna dapat men|ghitung|FR-KZK|S-01, FR-|NFR-U1, NFR-U2, NFR-U3,|



|BR|Kebutuhan bisnis|Functional|Non-functional|
|---|---|---|---|
|01|zakat penghasilan dan zakat<br>maal dengan mudah dan cepat|KZKS-02, FR-KZKS-05,<br>FR-KZKS-08, FR-<br>KZKS-10|NFR-U4, NFR-P1, NFR-P2,<br>NFR-R1, NFR-R2, NFR-C1,<br>NFR-L1|
|BR-|Perhitungan dan hasil sesuai|FR-KZKS-06, FR-|NFR-S1, NFR-S2, NFR-S3,|
|02|kaidah syariah, akurat, dan<br>dapat diverifikasi|KZKS-10, FR-KZKS-12|NFR-S4, NFR-S6, NFR-A1|
|BR-<br>03|Pengguna terbantu memenuhi<br>kewajiban zakat (cek<br>kepatuhan, checklist, panduan<br>penyaluran)|FR-KZKS-06, FR-<br>KZKS-07|-|
|BR-<br>04|Parameter syariah (nisab,<br>harga emas, tarif, haul) dapat<br>dikelola tanpa mengubah kode|FR-KZKS-03, FR-<br>KZKS-11|NFR-S5, NFR-M1, NFR-M2|
|BR-<br>05|Setiap hasil disertai dasar<br>hukum yang transparan dan<br>dapat ditelusuri|FR-KZKS-04, FR-<br>KZKS-09|-|



#### **Pemetaan ID lama (SRS draf Oktober 2026) ke ID baru** 

|ID lama|ID baru|
|---|---|
|FR-001|FR-KZKS-01|
|FR-002|FR-KZKS-02|
|FR-003|FR-KZKS-03|
|FR-004|FR-KZKS-04|
|FR-005|FR-KZKS-05|
|FR-006|FR-KZKS-06|
|FR-007|FR-KZKS-07|
|NFR-001|NFR-A1|
|NFR-002|NFR-P1|
|NFR-003|NFR-U1|
|NFR-004|NFR-S2, NFR-S3|
|NFR-005|NFR-M1|
|NFR-006|NFR-R1|



### **5.4 Kandidat change request** 

|ID|Usulan|Dampak|Status|
|---|---|---|---|
|CR-01|Integrasi API harga emas dan perak|Mengubah FR-KZKS-03 dan<br>R-05|Diusulkan|
|CR-0<br>2|Zakat fitrah dan jenis zakat lain|Menambah FR dan parameter|Diusulkan|



|ID<br>Usulan||Dampak||Status|
|---|---|---|---|---|
|CR-0<br>Pembayaran atau p|enyaluran lewat|Memperluas l|ingkup secara|Ditahan|
|3<br>sistem||besar|||
|**5.5 Pemetaan ke ISO/IEC**|**/IEEE 29148**||||
|Klausul 29148 (9.6)|Babpada SRS ini||||
|9.6.1 Pendahuluan|Bab 1||||
|9.6.2 Rujukan|Bab 2||||
|9.6.3 Persyaratan spesifik|Bab 3||||
|9.6.4 Verifikasi|Bab 4||||
|9.6.5 Lampiran|Bab 5||||
|**5.6 Persetujuan**|||||
|Peran|Nama|Tanda tangan|Tanggal||
|Narasumber / ahli syariah|||||
|Business Analyst|[Nama Penulis]||||
|Project Manager|[isi]||||



