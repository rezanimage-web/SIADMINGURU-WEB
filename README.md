# Generator Modul Ajar Animasi (Apps Script)

Versi 0.1: fitur modul ajar, keluaran Word + PDF.

## Pasang (sekitar 10 menit)

1. Buat **Google Sheets baru** (nama bebas, mis. "Database Modul Ajar").
2. Menu **Ekstensi > Apps Script**.
3. Buat file persis seperti ini, lalu tempel isinya:
   - `Code.gs`
   - `Seed.gs`
   - `Index.html` (Tambah file > HTML, beri nama `Index`)
   - `appsscript.json`: buka **Setelan Proyek**, centang *Tampilkan file manifes appsscript.json di editor*, lalu ganti isinya.
4. Kembali ke Sheets, **muat ulang halaman**. Menu **Modul Ajar** muncul.
5. Klik **Modul Ajar > 1. Siapkan sheet** dan izinkan akses (pertama kali).
6. Terapkan sebagai Web App (lihat di bawah), buka URL-nya, lalu isi **semuanya dari aplikasi**:
   - tab **Pengaturan**: sekolah, upload logo, penandatangan, warna, kunci AI.
   - tab **CP dan TP**: salin CP dan TP resmi (baris contoh bisa diubah atau dihapus).
   - tab **Bank ide**: ide topik, dimensi profil lulusan, variasi kalimat.
7. **Terapkan > Deployment baru > Aplikasi web**: jalankan sebagai *Saya*, akses *Hanya saya*. Bisa di-"Add to Home Screen" di HP.

Sheets hanya database di belakang layar. Kamu tidak perlu membukanya.

**Memperbarui kode:** setelah menempel kode baru, pilih **Terapkan > Kelola deployment > ikon pensil > Versi baru > Terapkan**. URL tetap sama.

## AI opsional
Isi di tab **Pengaturan > AI opsional**. Tanpa kunci, semua tetap jalan dengan generator offline.

## Catatan
- Diagram alur dibuat lewat layanan QuickChart. Jika tidak terjangkau, dokumen tetap jadi dengan alur berbentuk teks.
- File hasil ada di folder Drive **Modul Ajar Animasi - Hasil** (privat).
- Tab **Soal**: bank soal, generator draf (uraian, praktik, projek offline; pilihan ganda butuh AI), dan perakit paket yang menghasilkan naskah soal (siswa) serta kisi-kisi, kunci, dan pedoman penilaian (guru).
- Draf soal dari AI atau template wajib diperiksa guru sebelum dipakai, terutama pedoman penskoran.
- Tab **ATP dan LKPD**: ATP dari data CP/TP, dan LKPD lengkap (tujuan, langkah kerja, catatan kerja, daftar periksa, refleksi).
- **Bahan ajar (materi)**: dengan AI menjadi draf lengkap (pengantar, subbab, contoh, rangkuman, latihan, glosarium, peta konsep); tanpa AI menjadi kerangka dengan bagian [ ... ] untuk diisi guru.
- **Pustaka gambar** (tab Bank ide): unggah gambar referensi, lalu sisipkan ke LKPD dan ke Lampiran 3 modul ajar.
- Tab **Nilai**: impor nilai dari Excel, CSV, atau tautan Google Sheet; analisis per kelas (rata-rata, ketuntasan KKTP, sebaran, remedial dan pengayaan); laporan Word/PDF.
- Data siswa tersimpan di spreadsheet database. Jangan bagikan spreadsheet atau tautan aplikasi ke orang lain.
- Belum ada: ilustrasi otomatis, analisis butir soal, nilai rapor.

## GitHub Pages
Tampilan bisa dihosting di GitHub Pages sementara data dan dokumen tetap di Google Apps Script. Lihat `PANDUAN-GITHUB-PAGES.md`. File yang diunggah ke GitHub: `github-pages/index.html` (isinya sama dengan `Index.html`).
