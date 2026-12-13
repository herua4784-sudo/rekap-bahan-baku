# Rekap & Rencana Belanja Bahan Baku

Aplikasi untuk merekap pemakaian bahan baku outlet Minum.Es per periode dan menyusun rencana belanja stok gudang.

- **Tampilan (frontend):** GitHub Pages, yaitu `index.html` (React lewat CDN)
- **Data & logika (backend):** Google Apps Script + Google Sheets, yaitu `gas/Code.gs`

## Fitur
- **Impor** laporan bulanan "TOTAL PENGELUARAN BAHAN BAKU" (1 sheet per outlet, kop judul boleh ada atau tidak)
- **Rekap** pemakaian per bahan × outlet + total, per periode
- **Rencana Belanja**: rata-rata pemakaian/bulan dikali N bulan persediaan, dikurangi stok gudang, lalu dibulatkan ke satuan supplier (karung/dus/bks/ikat), dengan estimasi biaya. Barang bisa dipilih dengan centang.
- Master konversi satuan di sheet `MASTER_BARANG` dan `KONVERSI`

## Pemasangan backend (Apps Script)
1. Buka Google Sheets **Rekap Pemakaian Bahan Baku - Minum.Es**, lalu **Ekstensi → Apps Script**.
2. Ganti isi `Code.gs` dengan isi `gas/Code.gs`. File `Index` boleh dihapus karena tidak dipakai lagi.
3. Di fungsi `aturPin()`, ganti `'123456'` dengan PIN pilihan Anda, lalu **Jalankan** fungsi itu sekali.
4. Jalankan `setupSheet` sekali kalau sheet DATA/MASTER belum ada.
5. **Terapkan → Kelola deployment → pensil → Versi baru**, dengan pengaturan:
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja** (Anyone). Ini wajib supaya GitHub Pages bisa memanggil API, dan data tetap dilindungi PIN.
6. Salin URL Web App (diakhiri `/exec`).

## Pemasangan frontend
1. Isi `apiUrl` di `config.js` dengan URL Web App tadi, lalu commit. Cara lain: isi URL di menu ⚙ Pengaturan aplikasi.
2. Buka `https://herua4784-sudo.github.io/rekap-bahan-baku/` dan masuk dengan PIN.
3. Di HP, pilih menu browser **Tambahkan ke Layar Utama** supaya aplikasi bisa dibuka seperti aplikasi biasa.

## Catatan
- Setiap perubahan `gas/Code.gs` perlu disalin ke Apps Script, lalu **Versi baru** pada deployment yang sama (URL tetap).
- Perubahan `index.html` cukup di-commit ke GitHub. Halaman diperbarui dalam 1–2 menit.

## Mengubah kode tampilan
- Kode sumber tampilan ada di `src/index.src.html` (React + JSX).
- `index.html` dibuat otomatis dari file sumber itu dengan `node tools/build.js` (butuh paket `@babel/standalone`), supaya browser tidak perlu memuat Babel dan aplikasi terbuka lebih cepat.

## Kecepatan
- Server (Apps Script) membaca setiap sheet sekali per permintaan dan menyimpan hasil di cache sampai ada perubahan data. Edit manual di sheet juga memperbarui cache (fungsi `onEdit`).
- Aplikasi menyimpan data terakhir di perangkat, menampilkannya langsung saat menu dibuka, lalu memperbaruinya di latar.
