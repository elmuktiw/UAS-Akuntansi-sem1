# FASE 3 — Laporan Validasi Jurnal & Data Master

**Sumber Data Tunggal:** `data/events.json` dan `data/pendukung.json`  
**Perusahaan:** PT Oka-Oke Entertainment  
**Periode:** 1 September 2026 – 30 November 2026  

---

## 1. Hasil Validasi Integritas Akuntansi

| Pemeriksaan | Hasil | Detail |
| :--- | :--- | :--- |
| **Keseimbangan per Jurnal (DR = CR)** | **LULUS (100%)** | Seluruh **40 jurnal umum (`JU-01` s.d. `JU-40`)**, **4 jurnal penyesuaian (`JP-01` s.d. `JP-04`)**, dan **4 jurnal penutup (`JPT-01` s.d. `JPT-04`)** memiliki total Debit = Kredit. |
| **Saldo Kas & Kas Kecil Tidak Negatif** | **LULUS** | Saldo minimum **Kas (`1101`)** sepanjang periode adalah **Rp 195.500.000** (saldo akhir **Rp 398.000.000**). Saldo minimum **Kas Kecil (`1102`)** adalah **Rp 6.200.000** (saldo akhir **Rp 10.200.000**). |
| **Keseimbangan Neraca Saldo Percobaan** | **LULUS** | Total Debit = Total Kredit = **Rp 2.750.600.000**. |
| **Keseimbangan Neraca Saldo Disesuaikan** | **LULUS** | Total Debit = Total Kredit = **Rp 2.786.440.000**. |
| **Penutupan Akun Nominal & Dividen** | **LULUS** | Seluruh akun Pendapatan (`4xxx`), HPP (`5101`), Beban (`6xxx`, `7xxx`), `Dividen` (`3301`), dan `Ikhtisar Laba Rugi` (`3401`) bersaldo **Rp 0** setelah jurnal penutup. |
| **Persamaan Dasar Akuntansi (A = L + E)** | **LULUS** | Total Aset Neto = **Rp 2.275.560.000**; Total Liabilitas = **Rp 552.500.000**; Total Ekuitas Akhir = **Rp 1.723.060.000** (**L + E = Rp 2.275.560.000**, selisih **Rp 0**). |
| **Kecocokan Saldo Buku Besar vs Jadwal Pendukung** | **LULUS** | Persediaan (`1121` Rp 58.500.000, `1122` Rp 38.400.000, `1123` Rp 43.500.000; total Rp 140.400.000), Piutang Neto (Rp 205.000.000 − CKP Rp 14.670.000 = Rp 190.330.000), Nilai Buku Aset Tetap/SDA/Tak Berwujud, serta Pelunasan Obligasi (saldo akhir Rp 0) cocok 100% dengan `data/pendukung.json`. |

---

## 2. Ringkasan Kinerja & Posisi Keuangan (Per 30 November 2026)

### A. Ringkasan Laba Rugi & Perubahan Ekuitas
* **Total Pendapatan & Keuntungan** (termasuk Pendapatan Jasa Rp 250.500.000, Penjualan Barang Rp 258.000.000, Pendapatan Denda & Royalti Rp 9.100.000, Keuntungan Pelepasan Aset Rp 27.500.000): **Rp 545.100.000**
* **Total Diskon Penjualan, HPP, Beban, & Kerugian** (termasuk Diskon Penjualan Rp 1.000.000, HPP Rp 173.360.000, Beban Operasional Rp 203.250.000, Beban Non-Operasional & Kerugian Pelepasan Aset/Obligasi Rp 64.430.000): **Rp 442.040.000**
* **Laba Bersih Periode Berjalan:** **Rp 103.060.000**
* **Dividen Kas Dibagikan:** **Rp 30.000.000**
* **Laba Ditahan Akhir:** **Rp 73.060.000**

### B. Ringkasan Posisi Keuangan (Per 30 November 2026)
* **Aset Lancar Neto:** Rp 730.930.000 *(Kas Rp 398.000.000; Kas Kecil Rp 10.200.000; Piutang Neto Rp 190.330.000; Persediaan Rp 140.400.000; Asuransi Dibayar di Muka Rp 33.000.000 — dikurangi CKP sudah terhitung di Piutang Neto)* -> *(Cek: 398.000.000 + 10.200.000 + 190.330.000 + 140.400.000 + 33.000.000 = **Rp 771.930.000**)*
* **Aset Tetap Neto:** Rp 1.263.630.000 *(Tanah Rp 450.000.000; Gedung Neto Rp 658.200.000; Peralatan & Mesin Neto Rp 102.250.000; Perlengkapan Kantor Neto Rp 53.180.000)*
* **Sumber Daya Alam Neto:** Rp 174.000.000 *(Rp 180.000.000 − Akumulasi Deplesi Rp 6.000.000)*
* **Aset Tak Berwujud Neto:** Rp 66.000.000 *(Rp 72.000.000 − Akumulasi Amortisasi Rp 6.000.000)*
* **Total Aset:** **Rp 2.275.560.000**
* **Liabilitas Jangka Pendek:** **Rp 312.500.000** *(Utang Usaha Rp 183.500.000; Utang Bunga Rp 9.000.000; Utang Jangka Panjang – Bagian Jatuh Tempo Rp 120.000.000)*
* **Liabilitas Jangka Panjang:** **Rp 240.000.000** *(Utang Bank Jangka Panjang)*
* **Total Ekuitas:** **Rp 1.723.060.000** *(Modal Saham Rp 1.500.000.000; Agio Saham Rp 150.000.000; Laba Ditahan Rp 73.060.000)*
* **Total Liabilitas + Ekuitas:** **Rp 2.275.560.000** *(Seimbang 100%)*

---

## 3. Catatan Perhitungan Pendukung Kunci (`data/pendukung.json`)
1. **Analisis Diskon Pembelian vs Oportunitas Lain (Event 14 & 17):** Faktur PT Suara Prima Rp 75.000.000 dengan syarat `2/10, n/30` memiliki biaya efektif tahunan sederhana sebesar **36,73% p.a.** (majemuk **44,59% p.a.**). Dibandingkan imbal hasil deposito/reksa dana pasar uang **10% p.a.**, mengambil diskon menghasilkan penghematan neto lebih besar **Rp 1.091.667** untuk 20 hari, sehingga diputuskan **diskon diambil** (Rp 1.500.000 langsung mengurangi nilai persediaan dalam sistem perpetual).
2. **Analisis Umur Piutang (Event 41):** Total piutang beredar Rp 205.000.000 (Belum Jatuh Tempo Rp 66.000.000 @ 2% = Rp 1.320.000; Menunggak 1–30 hari Rp 107.000.000 @ 5% = Rp 5.350.000; Menunggak 31–60 hari Rp 32.000.000 @ 25% = Rp 8.000.000). Target CKP = **Rp 14.670.000**; saldo sebelum penyesuaian = Rp 12.000.000; penyesuaian = **Rp 2.670.000**.
3. **Jadwal Penyusutan (Tepat 6 Aset), Deplesi, & Amortisasi:**
   - **Garis Lurus (2 aset):** Gedung Kantor Pusat (Rp 5.800.000) & Set Furnitur Kantor (Rp 2.620.000) — keduanya memperhitungkan revisi masa manfaat setelah perbaikan kapital 26 Okt 2026.
   - **Jam Pemakaian (2 aset):** Mesin Genset 60 kVA (Rp 3.750.000 untuk 240 jam + 150 jam pasca-*overhaul*) & Unit Audio Portable (Rp 4.500.000 untuk 250 jam s.d. dijual 22 Nov).
   - **Depresiasi Dipercepat – Saldo Menurun Ganda 50%/thn (2 aset):** Booth Studio Kontainer (Rp 10.000.000 untuk 2 bulan penuh s.d. dijual 22 Nov) & Perangkat AC Kantor (Rp 3.000.000 untuk 2 bulan penuh s.d. dihapus 22 Nov).
   - **Sumber Daya Alam:** 400 unit × Rp 15.000 = **Rp 6.000.000**.
   - **Aset Tak Berwujud:** 3/36 × Rp 72.000.000 = **Rp 6.000.000**.
