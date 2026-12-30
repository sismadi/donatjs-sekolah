# Sekolah Harian

Aplikasi kerja harian sekolah berbasis DonatJS Kit. Prinsip: **input sekali, dipakai berkali-kali**. Tidak menggantikan Dapodik, ARKAS, atau e-Rapor.

**Status: prototipe/demo. Jangan isi data anak yang asli.** Lihat [STATUS.md](STATUS.md). Cara memasang dan mengubah: [INSTRUKSI.md](INSTRUKSI.md).

## Modul
| Kelompok | Isi |
|---|---|
| Data Master | siswa, guru, rombel, tahun ajaran, mutasi, akun |
| Jadwal | pelajaran, guru pengganti, agenda |
| Harian | presensi, scan gerbang, izin/sakit, nilai |
| Informasi | pengumuman, tanda dibaca |
| UKS & BK | kunjungan dan alergi, stok obat, poin pelanggaran, konseling |
| Ekskul | kegiatan, prestasi |
| Aset & Layanan | aset, lapor sarpras, IT support |
| Blog | berita, event, galeri (tampil di halaman awal) |
| Lainnya | unduhan, laporan (presensi, nilai, poin), profil |

## Berkas
| Berkas | Fungsi |
|---|---|
| `index.html` | memuat kit dari https://kit.donat.id/ |
| `config.js` | menu, hak akses, halaman, landing, scan |
| `sekolah.data.js` | skema tabel dan data contoh (fiktif) |

## Akun demo
| Peran | Email | Kata sandi |
|---|---|---|
| Admin/TU | admin@example.com | admin12345 |
| Guru | guru@example.com | guru12345 |
| Piket | piket@example.com | piket12345 |
| BK | bk@example.com | bk12345 |
| UKS | uks@example.com | uks12345 |
| Orang tua | ortu@example.com | ortu12345 |
