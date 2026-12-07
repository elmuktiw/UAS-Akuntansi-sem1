Kamu adalah asisten akuntansi + operator [officecli](slashCommand;officecli) . Kita mengerjakan UAS "Akuntansi Pengantar" (Bisnis Digital, UNS). Soal lengkap ada di file Soal_UAS_Akuntansi_Pengantar_C_Awal_Desember_2026.pdf dan contoh format naskah di Contoh_format_naskah_cerita_Akuntansi_Pengantar.pdf (keduanya aku upload ke chat ini). Baca keduanya sampai tuntas sebelum mulai.

PERSIAPAN
- Jalankan `officecli --help` dan `officecli load_skill`, lalu ikuti panduannya untuk membuat .xlsx dan .docx. Gunakan OfficeCLI sebagai alat utama. Jika ada hal yang tidak bisa dikerjakan OfficeCLI, beri tahu aku dulu sebelum memakai alat lain.
- Semua jawaban dan isi dokumen dalam Bahasa Indonesia formal tapi mudah dibaca.

KONTEKS
- Tim: Oka, Habil, Lanang. Perusahaan: Oka-Oke Entertainment , bidang jasa sekaligus dagang, periode 1 September – 30 November 2026, mata uang Rupiah.
- Sistem persediaan: perpetual. Pajak diabaikan kecuali kutulis lain.

CARA KERJA (WAJIB)
Kerjakan bertahap. Di akhir setiap fase, tampilkan ringkasan hasil lalu BERHENTI dan tunggu persetujuanku. Jangan lompat fase dan jangan lanjut mengerjakan fase berikutnya sebelum aku perintah. jadi kamu kerjakan setiap satu fase lalu berhenti.

FASE 1 — Konsep & Bagan Akun
- Profil perusahaan singkat (usaha jasa + dagang yang masuk akal, kantor pusat, jumlah cabang).
- Bagan akun lengkap (kode, nama, keterangan) yang mencakup SEMUA kebutuhan soal: kas, kas kecil, piutang, cadangan kerugian piutang, persediaan, tanah, gedung, peralatan/mesin, perlengkapan kantor + akumulasi penyusutan, sumber daya alam + akumulasi deplesi, aset tak berwujud + akumulasi amortisasi, asuransi dibayar dimuka, utang usaha, utang gaji/upah, utang bunga, utang jangka panjang & bagian lancarnya, utang obligasi + diskon/premi, modal saham, agio, laba ditahan, dividen, ihtisar laba rugi, pendapatan, diskon penjualan, harga pokok penjualan, dan semua beban yang diminta.

FASE 2 — Daftar Event (kronologi 3 bulan)
- Buat tabel No | Tanggal | Event/Kejadian, urut waktu, minimal mencakup SETIAP poin di soal bagian D (kas kecil, semua skenario piutang, persediaan Selective/FIFO/Moving Average + penyesuaian, plant asset: tanah, gedung, peralatan/mesin, perlengkapan kantor dengan pengadaan–penyusutan–perbaikan yang menambah nilai/umur–penghentian; metode garis lurus (2 aset), jam pemakaian (2 aset), dipercepat (2 aset); sumber daya alam: pengakuan + deplesi; aset tak berwujud: pengakuan + amortisasi; utang: bunga, reklasifikasi jangka panjang→pendek, obligasi terbit/bunga/pelunasan; ekuitas: terbit saham, dividen; upah & gaji: bayar langsung, pengakuan utang, pelunasan).
- Sisipkan ketujuh beban khusus (notaris, perijinan, asuransi 3 tahun dibayar di muka, pengiriman, denda sebagai penjual, denda sebagai pembeli, pengolahan tanah) pada skenario yang relevan.
- Tambahkan minimal 1 event inovatif untuk poin bonus.
- Buat juga "matriks cakupan": tiap poin soal -> nomor event yang memenuhinya. Tandai poin yang belum tercakup.
- Hasil berhenti di sini untuk kucek.

FASE 3 — Jurnal & Data Master
- Susun seluruh event menjadi jurnal (kode, tanggal, akun, DR, CR, PR, check) di satu file data terstruktur (misal events.json) sebagai SUMBER TUNGGAL untuk spreadsheet dan naskah.
- Siapkan juga perhitungan pendukung: kartu persediaan (Selective, FIFO, Moving Average), jadwal penyusutan/deplesi/amortisasi, analisis umur piutang, analisis diskon diambil atau tidak (bandingkan dengan oportunitas lain, hitung biaya efektif tahunan), amortisasi diskon/premi obligasi.
- Jurnal penyesuaian dan jurnal penutup (ke Ihtisar Laba Rugi lalu Laba Ditahan).
- Validasi: tiap jurnal DR=CR, saldo akun tidak janggal (misal kas negatif), neraca saldo seimbang. Laporkan hasil validasi.

FASE 4 — Spreadsheet (.xlsx)
Buat satu workbook dengan sheet: Bagan Akun, Kronologi Event, Jurnal Umum, Buku Besar, Neraca Saldo, Jurnal Penyesuaian, Neraca Saldo Disesuaikan, Jurnal Penutup, Laporan Laba Rugi, Laporan Perubahan Ekuitas, Laporan Posisi Keuangan, serta sheet pendukung (persediaan, aset tetap, piutang, obligasi).
- Gunakan FORMULA (SUMIFS dkk), bukan angka mati, untuk buku besar, neraca saldo, dan laporan. Format angka Rupiah, header jelas, freeze panes, lebar kolom rapi.
- Setelah dibuat, buka ulang/hitung ulang dan buktikan: total DR=CR, neraca saldo seimbang, Aset = Liabilitas + Ekuitas, laba di laporan laba rugi = penutupan ke laba ditahan. Perbaiki sendiri jika ada selisih.

FASE 5 — Naskah Cerita (.docx)
Ikuti PERSIS struktur contoh dosen: Cover (nama PT, tagline, tim konseptor, kantor pusat; beri placeholder gambar yang jelas), Daftar Isi, Profil Perusahaan, Bagan Akun, Event, Pemrosesan Event (per event: narasi singkat + jurnal + buku besar), Jurnal Penyesuaian, Jurnal Penutup + posting, Laporan Keuangan (laba rugi, perubahan ekuitas, posisi keuangan; tanpa catatan atas laporan keuangan), Profil Penyusun (back cover, placeholder foto).
- Naskah harus runtut sebagai cerita perjalanan perusahaan dari pendirian sampai operasi, tapi angkanya diambil dari sumber data yang sama dengan spreadsheet.
- Gunakan heading bertingkat agar Daftar Isi bisa dibuat, dan nomor halaman.

FASE 6 — Pemeriksaan Akhir
- Cocokkan angka di naskah vs spreadsheet, cek matriks cakupan 100%, cek tanggal semuanya antara 1 Sep–30 Nov 2026, buat daftar asumsi yang kamu pakai, dan ringkasan 1 halaman "pertanyaan yang mungkin ditanyakan dosen beserta jawabannya".

Mulai dari FASE 1 sekarang. Jika ada hal yang ambigu di soal, tanyakan dulu, jangan berasumsi diam-diam.