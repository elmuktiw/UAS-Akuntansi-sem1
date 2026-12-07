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
- [x] **FASE 2 — Daftar Event (Kronologi 3 Bulan)** (Selesai, Menunggu Persetujuan User) → `docs/02_daftar_event.md`, `docs/02_matriks_cakupan.md`
- [ ] **FASE 3 — Jurnal & Data Master**
- [ ] **FASE 4 — Spreadsheet (.xlsx)**
- [ ] **FASE 5 — Naskah Cerita (.docx)**
- [ ] **FASE 6 — Pemeriksaan Akhir**

## Keputusan & Asumsi yang Disetujui User (dari Konfirmasi Fase 1)
1. **Denda keterlambatan pembayaran kepada pembeli (anda adalah penjual) [Opsi 1.b]:** Perusahaan selaku penjual mengenakan denda keterlambatan pembayaran kepada pembeli, sehingga dicatat sebagai **Pendapatan Denda** (`4201 Pendapatan Denda dan Lain-lain`), sedangkan *"Denda keterlambatan pembayaran dari penjual (anda adalah pembeli)"* dicatat sebagai **Beban Denda Keterlambatan** (`7103`).
2. **Beban pengolahan tanah agar siap pakai [Opsi 2.a]:** Dicatat sebagai beban langsung pada akun `6107 Beban Pengolahan Tanah` (pekerjaan pembersihan dan penyiapan lahan acara/area operasional).
3. **Metode Kas Kecil:** Menggunakan **Metode Fluktuasi (Dana Berubah)** sehingga pembentukan, penggunaan, dan pengisian kas kecil masing-masing menghasilkan jurnal tersendiri.
4. **Struktur Persediaan (3 Metode) [Ya]:** Menggunakan 3 jenis produk dagangan berbeda dengan 3 sub-akun terpisah: `1121` (*Selective Costing*), `1122` (*FIFO*), dan `1123` (*Moving Average*) dalam sistem perpetual.
5. **Penyusutan, Deplesi, dan Amortisasi:**
   - Hanya menggunakan 3 metode penyusutan yang disebutkan di soal: **Garis Lurus (2 aset)**, **Jam Pemakaian (2 aset)**, dan **Depresiasi Dipercepat (2 aset)** — tidak menambah metode lain yang tidak disebutkan di soal.
   - Tanah tidak disusutkan.
   - `Perlengkapan Kantor` berupa perabotan/perlengkapan kantor berumur manfaat > 1 tahun agar sesuai kelompok *Plant Asset* pada soal.
   - Penyusutan, deplesi, amortisasi aset tak berwujud, dan penyesuaian akhir periode diakui melalui **jurnal penyesuaian di akhir periode (30 November 2026)** (kecuali penyusutan sampai tanggal penghentian aset yang dihentikan pada 22 November 2026).
6. **Obligasi dalam Periode 3 Bulan:** Obligasi diterbitkan pada September 2026 (dengan diskon obligasi) dan dilakukan **pelunasan dipercepat (*early retirement*)** di bulan November 2026 agar penerbitan, bunga obligasi, dan pelunasan obligasi seluruhnya tercakup dalam periode 1 Sep – 30 Nov 2026.
7. **Analisis Diskon Diambil atau Tidak karena Ada Oportunitas Lain:** Ditempatkan pada transaksi pembelian kredit dari pemasok (membandingkan biaya efektif tahunan jika melewatkan diskon tunai pemasok vs imbal hasil oportunitas investasi/bisnis lain).

## Catatan Fase 2
- Total 44 event kronologis (1 September – 30 November 2026): Event 1–40 transaksi berjalan, Event 41–44 penyesuaian akhir periode.
- Cakupan soal: 50/50 poin (100% tercakup), termasuk 2 event inovatif (Event 26 dan Event 34).
- Catatan khusus untuk diperiksa user: pada Event 37 (penghentian 4 jenis Plant Asset), 3 aset di antaranya termasuk dari 6 aset penyusutan (1 Jam Pemakaian & 2 Depresiasi Dipercepat) agar total aset yang disusutkan tetap tepat 6 aset (2 Garis Lurus, 2 Jam Pemakaian, 2 Depresiasi Dipercepat). Untuk rumus perhitungan angka *depresiasi dipercepat*, akan digunakan *Double Declining Balance* (Saldo Menurun Ganda) di Fase 3 kecuali ada preferensi lain dari user.
