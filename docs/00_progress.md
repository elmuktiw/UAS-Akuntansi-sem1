# Progress Proyek UAS Akuntansi Pengantar

## Informasi Umum
- **Perusahaan:** PT Oka-Oke Entertainment
- **Bidang Usaha:** Jasa (Event Organizer, Sewa Audio-Visual & Lighting, Produksi Konten) & Dagang (Penjualan Perangkat Audio-Visual & Studio) + Unit Pendukung Sumber Daya Alam
- **Kantor Pusat:** Jl. Slamet Riyadi No. 288, Kota Surakarta (Solo), Jawa Tengah
- **Cabang:** 2 Cabang (Yogyakarta dan Semarang)
- **Tim Konseptor:** Oka, Habil, Lanang (Prodi Bisnis Digital, Kelas C, Universitas Sebelas Maret)
- **Periode Pelaporan:** 1 September 2026 – 30 November 2026 (3 bulan)
- **Mata Uang:** Rupiah (IDR)
- **Sistem Persediaan:** Perpetual
- **Pajak:** Diabaikan

## Status Fase
- [x] **FASE 1 — Konsep & Bagan Akun** (Selesai & Disetujui User) → `docs/01_konsep_bagan_akun.md`
- [x] **FASE 2 — Daftar Event (Kronologi 3 Bulan)** (Selesai & Disetujui User) → `docs/02_daftar_event.md`, `docs/02_matriks_cakupan.md`
- [x] **FASE 3 — Jurnal & Data Master** (Selesai & Disetujui User) → `data/events.json`, `data/pendukung.json`, `docs/03_validasi.md`
- [x] **FASE 4 — Spreadsheet (.xlsx)** (Selesai & Disetujui User) → `output/PT_Oka_Oke_Entertainment_Akuntansi.xlsx`
- [x] **FASE 5 — Naskah Cerita (.docx)** (Selesai & Disetujui User) → `output/PT_Oka_Oke_Entertainment_Naskah_Cerita.docx`
- [x] **FASE 6 — Pemeriksaan Akhir** (Selesai) → `docs/06_pemeriksaan_akhir.md`

## Keputusan & Asumsi yang Disetujui User (dari Konfirmasi Fase 1 & 2)
1. **Denda keterlambatan pembayaran kepada pembeli (anda adalah penjual) [Opsi 1.b]:** Perusahaan selaku penjual mengenakan denda keterlambatan pembayaran kepada pembeli, sehingga dicatat sebagai **Pendapatan Denda** (`4201 Pendapatan Denda dan Lain-lain`), sedangkan *"Denda keterlambatan pembayaran dari penjual (anda adalah pembeli)"* dicatat sebagai **Beban Denda Keterlambatan** (`7103`).
2. **Beban pengolahan tanah agar siap pakai [Opsi 2.a]:** Dicatat sebagai beban langsung pada akun `6107 Beban Pengolahan Tanah` (pekerjaan pembersihan dan penyiapan lahan acara/area operasional).
3. **Metode Kas Kecil:** Menggunakan **Metode Fluktuasi (Dana Berubah)** sehingga pembentukan, penggunaan, dan pengisian kas kecil masing-masing menghasilkan jurnal tersendiri.
4. **Struktur Persediaan (3 Metode) [Ya]:** Menggunakan 3 jenis produk dagangan berbeda dengan 3 sub-akun terpisah: `1121` (*Selective Costing*), `1122` (*FIFO*), dan `1123` (*Moving Average*) dalam sistem perpetual.
5. **Penyusutan, Deplesi, dan Amortisasi:**
   - Hanya menggunakan 3 metode penyusutan yang disebutkan di soal: **Garis Lurus (2 aset)**, **Jam Pemakaian (2 aset)**, dan **Depresiasi Dipercepat (2 aset, Saldo Menurun Ganda 50%/tahun)** — tidak menambah metode lain di luar soal.
   - Kebijakan waktu penyusutan: aset yang diperoleh tanggal 1–15 dihitung penuh bulan berjalan; aset yang dilepas sebelum akhir bulan (22 Nov) dihitung bulan penuh terpakai (Sep & Okt = 2 bulan) untuk metode berbasis waktu, dan jam pemakaian aktual untuk metode jam pemakaian.
   - Tanah tidak disusutkan.
   - `Perlengkapan Kantor` berupa perabotan/perlengkapan kantor berumur manfaat > 1 tahun agar sesuai kelompok *Plant Asset* pada soal.
   - Penyusutan aset aktif, deplesi, amortisasi aset tak berwujud, dan penyesuaian akhir periode diakui melalui **jurnal penyesuaian di akhir periode (30 November 2026)**.
6. **Obligasi dalam Periode 3 Bulan:** Obligasi nominal Rp 300.000.000 diterbitkan pada 10 September 2026 dengan diskon Rp 12.000.000 (tenor 12 bulan, kupon 12% p.a. bulanan, amortisasi diskon garis lurus Rp 1.000.000/bln) dan dilakukan **pelunasan dipercepat (*early retirement*)** pada 27 November 2026 di harga penarikan 98% nominal (Rp 294.000.000).
7. **Analisis Diskon Diambil atau Tidak karena Ada Oportunitas Lain:** Ditempatkan pada transaksi pembelian kredit `2/10, n/30` dari PT Suara Prima (Rp 75.000.000), membandingkan biaya efektif tahunan sederhana 36,73% p.a. vs imbal hasil oportunitas deposito/pasar uang 10% p.a., dengan keputusan **diskon diambil** (mengurangi biaya persediaan perpetual).

## Catatan Fase 3
- Sumber data tunggal `data/events.json` berisi 60 akun Bagan Akun, 40 event Jurnal Umum (`JU-01` s.d. `JU-40`), 4 event Jurnal Penyesuaian (`JP-01` s.d. `JP-04`), dan 4 Jurnal Penutup (`JPT-01` s.d. `JPT-04`).
- Seluruh angka telah divalidasi otomatis (DR=CR, Kas & Kas Kecil selalu positif, Neraca Saldo seimbang Rp 2.750.600.000, Neraca Saldo Disesuaikan seimbang Rp 2.786.440.000, Laba Bersih Rp 103.060.000, Dividen Rp 30.000.000, Laba Ditahan Akhir Rp 73.060.000, Total Aset = Liabilitas + Ekuitas = Rp 2.275.560.000).

## Catatan Fase 4
- Workbook `output/PT_Oka_Oke_Entertainment_Akuntansi.xlsx` dibangun penuh menggunakan `officecli` dengan 15 *sheet*: `Bagan Akun`, `Kronologi Event`, `Jurnal Umum`, `Buku Besar`, `Neraca Saldo`, `Jurnal Penyesuaian`, `Neraca Saldo Disesuaikan`, `Jurnal Penutup`, `Laporan Laba Rugi`, `Laporan Perubahan Ekuitas`, `Laporan Posisi Keuangan`, `Pendukung Persediaan`, `Pendukung Aset Tetap`, `Pendukung Piutang`, dan `Pendukung Obligasi`.
- Seluruh kalkulasi buku besar, neraca saldo, penyesuaian, penutup, laporan keuangan, dan rekonsiliasi sheet pendukung menggunakan formula dinamis (`SUMIFS`, `SUM`, `IF`, referensi lintas *sheet*), format Rupiah, *freeze panes*, lebar kolom eksplisit (bebas `###`), dan tata letak cetak lanskap.
- Validasi OpenXML (`officecli validate`), cek *issues* (0 temuan), cek error formula (`#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A` = 0), dan evaluasi *cached/computed value* lulus 100%.

## Catatan Fase 5
- Naskah cerita `output/PT_Oka_Oke_Entertainment_Naskah_Cerita.docx` dibangun penuh menggunakan `officecli` mengikuti struktur contoh format dosen: Cover (placeholder logo/gambar, tim konseptor, nama PT, tagline, kantor pusat), Daftar Isi (TOC dinamis `levels=1-2` + `updateFields=true`), Profil Perusahaan, Bagan Akun (60 akun), Event (44 kronologi), Pemrosesan Event (Event 1–40 lengkap dengan narasi, tabel Jurnal, dan tabel Buku Besar Debit/Kredit dengan saldo berjalan `RB`), Jurnal Penyesuaian (`JP-01`–`JP-04` + posting), Jurnal Penutup (`JPT-01`–`JPT-04` + posting), Laporan Keuangan (Laba Rugi, Perubahan Ekuitas, Posisi Keuangan, tanpa Catatan atas Laporan Keuangan), dan Profil Penyusun / Back Cover (placeholder foto).
- Menggunakan heading bertingkat (`Heading 1`: 9, `Heading 2`: 49, `Heading 3`: 88), penomoran halaman dinamis (`Halaman [PAGE] dari [NUMPAGES]`, ditekan di halaman cover), satu font konsisten (`Calibri`), 282 tabel terformat rapi, serta lulus *Delivery Gate* (`validate` 0 error, `0` kebocoran token, field `PAGE` & `TOC` aktif).

## Catatan Fase 6 (Selesai 100%)
- Pemeriksaan akhir selesai pada `docs/06_pemeriksaan_akhir.md`: seluruh angka laporan keuangan pada `.docx`, `.xlsx`, dan `events.json` cocok 100% (selisih Rp 0), matriks cakupan soal 50/50 (100%), seluruh 44 tanggal berada di antara `2026-09-01` dan `2026-11-30` secara kronologis, daftar asumsi lengkap terdokumentasi, dan tersedia ringkasan Q&A persiapan konfirmasi dosen.
