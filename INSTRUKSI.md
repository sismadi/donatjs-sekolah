# Instruksi

## 1. Pasang
1. Unggah **kit lebih dulu** (perubahan di `kit-unggah.zip` atau `kit-scan-daftar.patch`) ke kit.donat.id. Console harus menampilkan `2026-12-30e`.
2. Unggah `index.html`, `config.js`, `sekolah.data.js` ke hosting statis HTTPS.

Uji lokal: `python3 -m http.server 8000`, buka http://localhost:8000. Sebelum kit diunggah, jalankan kit di port 8001 dan ganti `https://kit.donat.id/` di `index.html` menjadi `http://localhost:8001/` (kembalikan sebelum diunggah).

## 2. Scan gerbang
- Masuk sebagai piket atau admin, buka **Scan Gerbang**.
- Cetak **Kartu QR** (isi QR: `QR:<nomor siswa>`).
- Tekan **Nyalakan kamera** (perlu HTTPS atau localhost), atau ketik nomor lalu **Catat**.
- `appScan` di `config.js`: `batas` = jam terlambat; `suara` = `"bicara"`, `"nada"`, atau `false`.

## 3. Berita, event, galeri
Isi lewat menu Blog (admin). Status `Nonaktif` = draf. Foto = URL `https`. Isian hanya terlihat di peramban itu; agar terlihat publik, ubah `sekolah.data.js` lalu unggah.

## 4. Mengubah aplikasi
- Menu, peran, halaman: `config.js`. Kolom dan tabel: `sekolah.data.js`.
- Setiap skema atau data contoh berubah, naikkan `datasetVersi` dan `?v=` di `index.html`. **Data di peramban akan direset**, jadi ekspor CSV dulu.
- Jangan menambah JS/CSS di folder aplikasi. Fitur baru masuk ke kit sebagai opsi yang tidak mengubah perilaku lama.
- Sebelum unggah, dari akar kit: `node alat/periksa.js <folder-aplikasi>`.

## 5. Sebelum dipakai sungguhan
Ganti identitas sekolah, hapus `akunDemo` dan data contoh, sediakan server, database, dan login asli, lalu siapkan persetujuan orang tua sesuai UU PDP.
