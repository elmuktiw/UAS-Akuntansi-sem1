ATURAN FILE
- Setiap fase WAJIB disimpan sebagai file, bukan hanya ditampilkan di chat. Gunakan struktur folder ini:
  docs/00_progress.md, docs/01_konsep_bagan_akun.md, docs/02_daftar_event.md,
  docs/02_matriks_cakupan.md, docs/03_validasi.md, docs/06_pemeriksaan_akhir.md,
  data/events.json, data/pendukung.json, output/ (untuk .xlsx dan .docx).
  Buat folder yang belum ada.
- Setiap awal fase, baca ulang file fase sebelumnya (dan docs/00_progress.md) dari disk, jangan mengandalkan ingatan percakapan.
- Setiap akhir fase: simpan hasilnya, perbarui docs/00_progress.md (fase yang selesai, keputusan yang kusetujui, asumsi), lalu tampilkan ringkasan singkat di chat dan BERHENTI menunggu persetujuanku.
- Kalau aku mengedit sebuah file sendiri, anggap versi di disk sebagai yang benar.
- Di chat cukup beri ringkasan + lokasi file, jangan menyalin isi file panjang.