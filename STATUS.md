# Status (30 Desember 2026)

Tahap: **prototipe**. Kit `2026-12-30e`, `datasetVersi` 4.

## Sudah diuji
- `alat/periksa.js` lolos: aplikasi ini, `sekolah/`, `kasir/`.
- Peramban otomatis: 3 daftar di landing tampil; catat lewat ketik nomor; catatan ganda ditolak; nada terpicu; 2 kartu QR terbentuk. Login pada uji ini tiruan.

## Belum diuji
- Kamera dan suara di HP sungguhan.
- Login dan hak akses tiap peran.
- Alur tambah/ubah tiap modul, tampilan ponsel, tampilan `kasir/` dan `sekolah/`.

## Perlu diisi
- Profil, legalitas, kontak, berita, event, dan foto di beranda masih contoh.

## Keterbatasan
- Data tersimpan per perangkat; tidak ada sinkronisasi antar pengguna.
- Login dan hak akses berjalan di peramban, bukan pengamanan.
- Orang tua dapat mengubah status izinnya sendiri.
- Guru hanya melihat presensi yang ia catat, jadi hasil scan gerbang tidak tampak baginya.
- Admin dapat membaca catatan konseling dan UKS.
- Pengumuman belum disaring menurut sasaran; tanda dibaca diisi manual.
- Ekspor CSV belum mengikuti format e-Rapor atau Dapodik.
- Belum ada notifikasi ke HP, jejak perubahan, enkripsi, cadangan otomatis, unggah foto, SSO.

## Berikutnya
1. Server, database, login asli (bisa lewat sso.donat.id).
2. Hak akses presensi untuk wali kelas dan izin untuk orang tua.
3. Uji di HP dengan sekolah percontohan dan data fiktif.
4. Keuangan (lebih dulu jika sekolah swasta), perpustakaan, kantin, SPMB.
