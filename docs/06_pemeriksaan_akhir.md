# FASE 6 — Pemeriksaan Akhir (Final Audit & Kesiapan Konfirmasi Dosen)

**Proyek:** UAS Akuntansi Pengantar — Bisnis Digital Kelas C (Universitas Sebelas Maret)  
**Perusahaan:** PT Oka-Oke Entertainment (Tim: Oka, Habil, Lanang)  
**Periode Pelaporan:** 1 September 2026 – 30 November 2026  

---

## 1. Pencocokan Angka Naskah (`.docx`) vs Spreadsheet (`.xlsx`) vs Data Master

Seluruh angka pada `output/PT_Oka_Oke_Entertainment_Naskah_Cerita.docx` dan `output/PT_Oka_Oke_Entertainment_Akuntansi.xlsx` diverifikasi berasal dari sumber data tunggal (`data/events.json` dan `data/pendukung.json`) dengan hasil **selisih Rp 0** pada setiap pos utama:

| Pos / Indikator Keuangan | Data Master (`events.json`) | Spreadsheet (`.xlsx`) | Naskah (`.docx`) | Status |
| :--- | ---: | ---: | ---: | :---: |
| Total Mutasi Jurnal Umum (`JU-01`–`JU-40`) | Rp 6.715.860.000 | Rp 6.715.860.000 | Tercatat lengkap per event | **COCOK** |
| Total Neraca Saldo Percobaan (`DR = CR`) | Rp 2.750.600.000 | Rp 2.750.600.000 | Konsisten di saldo akhir JU | **COCOK** |
| Total Jurnal Penyesuaian (`JP-01`–`JP-04`) | Rp 44.750.000 | Rp 44.750.000 | Rp 44.750.000 | **COCOK** |
| Total Neraca Saldo Disesuaikan (`DR = CR`) | Rp 2.786.440.000 | Rp 2.786.440.000 | Konsisten di saldo pasca-JP | **COCOK** |
| Total Jurnal Penutup (`JPT-01`–`JPT-04`) | Rp 1.120.200.000 | Rp 1.120.200.000 | Rp 1.120.200.000 | **COCOK** |
| Pendapatan Usaha Neto | Rp 507.500.000 | Rp 507.500.000 | Rp 507.500.000 | **COCOK** |
| Harga Pokok Penjualan (HPP) | Rp 173.360.000 | Rp 173.360.000 | Rp 173.360.000 | **COCOK** |
| Laba Kotor | Rp 334.140.000 | Rp 334.140.000 | Rp 334.140.000 | **COCOK** |
| Total Beban Operasional | Rp 204.250.000 | Rp 204.250.000 | Rp 204.250.000 | **COCOK** |
| Laba Usaha (Operasi) | Rp 129.890.000 | Rp 129.890.000 | Rp 129.890.000 | **COCOK** |
| Pendapatan / (Beban) Lain-lain Neto | (Rp 26.830.000) | (Rp 26.830.000) | (Rp 26.830.000) | **COCOK** |
| **Laba Bersih Periode Berjalan** | **Rp 103.060.000** | **Rp 103.060.000** | **Rp 103.060.000** | **COCOK** |
| Dividen Kas Dibagikan | Rp 30.000.000 | Rp 30.000.000 | Rp 30.000.000 | **COCOK** |
| **Laba Ditahan Akhir** | **Rp 73.060.000** | **Rp 73.060.000** | **Rp 73.060.000** | **COCOK** |
| Total Aset Lancar | Rp 771.930.000 | Rp 771.930.000 | Rp 771.930.000 | **COCOK** |
| Total Aset Tetap Neto | Rp 1.263.630.000 | Rp 1.263.630.000 | Rp 1.263.630.000 | **COCOK** |
| Total SDA & Aset Tak Berwujud Neto | Rp 240.000.000 | Rp 240.000.000 | Rp 240.000.000 | **COCOK** |
| **TOTAL ASET** | **Rp 2.275.560.000** | **Rp 2.275.560.000** | **Rp 2.275.560.000** | **COCOK** |
| Total Liabilitas Jangka Pendek | Rp 312.500.000 | Rp 312.500.000 | Rp 312.500.000 | **COCOK** |
| Total Liabilitas Jangka Panjang | Rp 240.000.000 | Rp 240.000.000 | Rp 240.000.000 | **COCOK** |
| Total Liabilitas | Rp 552.500.000 | Rp 552.500.000 | Rp 552.500.000 | **COCOK** |
| **Total Ekuitas** | **Rp 1.723.060.000** | **Rp 1.723.060.000** | **Rp 1.723.060.000** | **COCOK** |
| **TOTAL LIABILITAS & EKUITAS** | **Rp 2.275.560.000** | **Rp 2.275.560.000** | **Rp 2.275.560.000** | **COCOK** |

*(Catatan kecil pada `docs/03_validasi.md` bagian ringkasan teks baris 27 & 33: rincian narasi sebelumnya memisahkan Diskon Penjualan Rp 1.000.000 di luar beban operasional sebagai komponen pengurang pendapatan bruto, sedangkan pada struktur Laporan Laba Rugi formal di `.xlsx` dan `.docx`, Diskon Penjualan disajikan langsung sebagai pengurang Pendapatan Usaha Neto sehingga Beban Operasional murni tercatat **Rp 204.250.000** dan Lain-lain Neto **(Rp 26.830.000)**; Laba Bersih tetap identik **Rp 103.060.000**.)*

---

## 2. Verifikasi Cakupan Soal & Rentang Tanggal
1. **Matriks Cakupan (`docs/02_matriks_cakupan.md`):** **50 / 50 poin (100% tercakup)** — termasuk seluruh skenario kas kecil, 10 skenario piutang, 3 metode persediaan perpetual + penyesuaian, 4 jenis *Plant Asset* beserta pengadaan–perbaikan kapital–penghentian dan tepat 6 aset disusutkan (*2 Garis Lurus, 2 Jam Pemakaian, 2 Depresiasi Dipercepat*), SDA + deplesi, aset tak berwujud + amortisasi, 7 beban khusus, utang & obligasi, ekuitas & dividen, upah & gaji, serta 2 event inovatif.
2. **Audit Tanggal (Otomatis pada `events.json`):** Seluruh **44 event** (Event 1 pada `2026-09-01` s.d. Event 44 pada `2026-11-30`) berada dalam rentang **1 September – 30 November 2026** (`OutOfRange: 0`) dan terurut kronologis (`NonChronological: 0`).
3. **Audit Teknis OfficeCLI:**
   - `.xlsx`: `validate` = 0 error, `issues` = 0 temuan, sel error formula = 0, sel `###` = 0, seluruh formula aktif & terevaluasi.
   - `.docx`: `validate` = 0 error, kebocoran token = 0, struktur heading bertingkat (`H1/H2/H3`) lengkap, `TOC` & nomor halaman dinamis terpasang.

---

## 3. Daftar Lengkap Asumsi & Kebijakan Akuntansi
1. **Periode, Mata Uang, & Pajak:** Periode pelaporan adalah 3 bulan (**1 September – 30 November 2026**), mata uang Rupiah (IDR), dan seluruh aspek perpajakan (PPN/PPh) diabaikan sesuai instruksi.
2. **Sistem Persediaan Perpetual & Struktur Produk:** Perusahaan memakai sistem perpetual untuk 3 produk berbeda agar tiap metode dapat diuji secara murni: `1121` Mixer Digital Pro (*Selective Costing*), `1122` Speaker Aktif (*FIFO*), dan `1123` Mikrofon Studio (*Moving Average*). Potongan pembelian tunai (`2/10, n/30` pada Event 17) langsung mengurangi nilai tercatat persediaan sesuai standar perpetual.
3. **Kas Kecil (Metode Fluktuasi):** Pembentukan, penggunaan, dan pengisian kembali kas kecil seluruhnya dijurnal langsung pada akun `1102 Kas Kecil`.
4. **Denda Keterlambatan (Kesepakatan 1.b & 7 Beban):** Denda keterlambatan yang dikenakan kepada pembeli (perusahaan selaku penjual) dicatat sebagai `4201 Pendapatan Denda dan Lain-lain` (Event 28), sedangkan denda yang dibayar kepada pemasok (perusahaan selaku pembeli) dicatat sebagai `7103 Beban Denda Keterlambatan` (Event 29).
5. **Beban Pengolahan Tanah (Kesepakatan 2.a):** Biaya penyiapan lahan operasional/area *outdoor event* dicatat langsung ke `6107 Beban Pengolahan Tanah` (Event 6), terpisah dari harga perolehan hak milik `1201 Tanah`.
6. **Plant Assets, Perlengkapan Kantor, & Kebijakan Waktu Penyusutan:**
   - Hanya menggunakan 3 metode penyusutan yang tercantum pada soal: **Garis Lurus (2 aset)**, **Jam Pemakaian (2 aset)**, dan **Depresiasi Dipercepat – Saldo Menurun Ganda 50%/tahun (2 aset)**. Tanah tidak disusutkan.
   - `1231 Perlengkapan Kantor (Aset Tetap)` didefinisikan sebagai perabotan & perangkat pendingin kantor berumur manfaat > 1 tahun sesuai pengelompokan *Plant Asset* di soal.
   - Kebijakan waktu penyusutan berbasis waktu: perolehan tanggal 1–15 dihitung 1 bulan penuh; pelepasan tanggal 22 November dihitung untuk bulan penuh terpakai (Sep–Okt = 2 bulan), sementara metode jam pemakaian dihitung sesuai jam aktual pemakaian.
   - Perbaikan kapital (26 Okt, Event 30) menambah nilai tercatat aset dan memperpanjang sisa masa manfaat secara prospektif sejak November 2026.
7. **Obligasi (*Early Retirement*):** Diterbitkan 10 Sep 2026 dengan diskon Rp 12.000.000 (tenor 12 bulan, kupon 12% p.a. bulanan, amortisasi diskon garis lurus Rp 1.000.000/bulan) lalu ditarik lebih awal (*early retirement*) pada 27 Nov 2026 pada kurs 98% sehingga obligasi & diskon lunas penuh di periode laporan.
8. **Analisis Diskon Pembelian vs Oportunitas Lain:** Menggunakan pendekatan *Effective Annual Cost* sederhana `(2%/98%) × (360/20) = 36,73% p.a.` dibandingkan *return* deposito/pasar uang `10% p.a.`.

---

## 4. Ringkasan 1 Halaman: Pertanyaan yang Mungkin Ditanyakan Dosen & Jawabannya

1. **T: Mengapa Perusahaan Anda Menggabungkan Jasa EO dan Perdagangan Perangkat Audio-Visual?**  
   **J:** Soal mewajibkan usaha jasa sekaligus dagang. Pada PT Oka-Oke Entertainment, jasa penyelenggaraan acara & sewa *sound/lighting* saling melengkapi dengan penjualan unit audio-visual (klien acara sering membeli perangkat studio/audio), serta didukung unit sumber daya alam kuari batu alam & kayu untuk konstruksi panggung tematik.

2. **T: Bagaimana Penerapan 3 Metode Persediaan dalam Sistem Perpetual agar Tidak Tumpang Tindih?**  
   **J:** Kami memetakan 3 produk berbeda ke 3 akun persediaan perpetual: Mixer Digital Pro bernomor seri menggunakan *Selective Costing* (`1121`), Speaker Aktif menggunakan *FIFO* (`1122`), dan Mikrofon Studio menggunakan *Moving Average* (`1123`). Setiap penjualan langsung menjurnal HPP (`5101`) saat transaksi, dan saat *stock opname* 30 November (Event 42) selisih kurang disesuaikan melalui `6114 Beban Penyesuaian Persediaan`.

3. **T: Jelaskan Keputusan "Diskon Diambil atau Tidak" pada Event 14 & 17!**  
   **J:** Pada pembelian kredit Rp 75.000.000 bersyarat `2/10, n/30`, melewatkan diskon berarti membayar ekstra Rp 1.500.000 demi menunda pembayaran 20 hari, yang setara biaya efektif tahunan `36,73%` p.a. (rumus majemuk `44,59%` p.a.). Karena imbal hasil oportunitas deposito/pasar uang hanya `10%` p.a. (Rp 408.333 selama 20 hari), secara finansial **diskon wajib diambil** (menghemat neto Rp 1.091.667) dan dalam sistem perpetual langsung mengurangi biaya persediaan.

4. **T: Mengapa Penghapusan Piutang Menggunakan Cadangan Kerugian Piutang dan Bagaimana Saat Dilunasi Kembali?**  
   **J:** Karena perusahaan membentuk `Cadangan Kerugian Piutang` (`1112`) dan menyusun *Aging Schedule*, penghapusan piutang Kafe Senja Rp 8.000.000 (Event 25) mendebit CKP dan mengkredit Piutang Dagang (bukan langsung beban). Saat Kafe Senja melunasi di Event 32, dilakukan 2 tahap: memulihkan piutang (`Dr Piutang, Cr CKP`) lalu mencatat kas masuk (`Dr Kas, Cr Piutang`). Pada 30 Nov (Event 41), analisis umur piutang menghasilkan target CKP Rp 14.670.000 sehingga disesuaikan +Rp 2.670.000.

5. **T: Tunjukkan 6 Aset Tetap yang Disusutkan Sesuai 3 Metode pada Soal!**  
   **J:** Tepat 6 aset: **Garis Lurus (2 aset)** pada Gedung Kantor Pusat & Set Furnitur Kantor; **Jam Pemakaian (2 aset)** pada Mesin Genset 60 kVA & Unit Audio Portable; **Depresiasi Dipercepat – Saldo Menurun Ganda (2 aset)** pada Booth Studio Kontainer & Perangkat AC Kantor. Sementara **Tanah** (Kavling A & B) tidak disusutkan. Perbaikan 26 Okt pada 3 aset aktif dikapitalisasi dan merevisi penyusutan November secara prospektif, sedangkan 3 aset + Tanah Kavling B dilepas pada 22 Nov (Event 37) setelah mencatat penyusutan berjalannya.

6. **T: Bagaimana Perlakuan Asuransi 3 Tahun Dibayar di Muka, Reklasifikasi Utang, dan Pelunasan Obligasi?**  
   **J:** Premi asuransi 36 bulan (Rp 36.000.000) dicatat di `1131 Asuransi Dibayar di Muka` (Event 8) lalu 3 bulan terpakai (Rp 3.000.000) diakui sebagai `6105 Beban Asuransi` di penyesuaian (Event 43). Angsuran pokok Utang Bank yang jatuh tempo 12 bulan ke depan (Rp 120.000.000) direklasifikasi ke `2106 Utang Jangka Panjang – Bagian Jatuh Tempo` (Event 40). Obligasi nominal Rp 300.000.000 yang terbit dengan diskon Rp 12.000.000 dilunasi lebih awal pada 27 Nov dengan kurs 98% (Rp 294.000.000) setelah amortisasi diskon 3 bulan (sisa diskon Rp 9.000.000 dihapus -> nilai tercatat Rp 291.000.000 -> rugi pelunasan Rp 3.000.000).

7. **T: Apa Nilai Tambah dari Event Inovatif yang Anda Masukkan?**  
   **J:** Ada 2 event inovatif khas Bisnis Digital: (1) **Event 26** menggabungkan jasa *hybrid event/live streaming*, penjualan perangkat *Selective Costing*, dan pendapatan monetisasi royalti digital YouTube/Spotify; (2) **Event 34** memodelkan layanan *subscription* studio konten dengan potongan *Digital Loyalty Voucher*.

---

## 5. Daftar Tindak Lanjut Mahasiswa Sebelum Mengumpulkan File
1. **Update Daftar Isi & Nomor Halaman Word:** Buka `output/PT_Oka_Oke_Entertainment_Naskah_Cerita.docx` di Microsoft Word → tekan `Ctrl+A` lalu `F9` (*Update Entire Table*) agar nomor halaman pada Daftar Isi dan footer `Halaman X dari Y` terhitung otomatis oleh Word, lalu simpan.
2. **Lengkapi Placeholder Visual di Word:** Ganti teks placeholder logo & foto latar pada **Cover** serta tempel foto resmi 3×4 dan isi data orang tua/kota asal pada **Profil Penyusun (Back Cover)**.
3. **Verifikasi Tampilan Excel:** Buka `output/PT_Oka_Oke_Entertainment_Akuntansi.xlsx` di Microsoft Excel untuk memastikan seluruh *sheet* tampil rapi sebelum dikirim ke dosen.
