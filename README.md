# TAPIAN — Purwarupa Skrining Spasial Lokasi Revitalisasi Sekolah

*Sekali aia gadang, sekali tapian baraliah.*

Purwarupa pendamping esai **"TAPIAN: Sekali Aia Gadang, Sekali Tapian Baraliah, Skrining Spasial Lokasi Revitalisasi Sekolah untuk Pemerataan Akses Pendidikan Pascabanjir Sumatera Barat"** (AKSI 2026, subtema Pendidikan).

**Situs:** https://anantawijayaid-art.github.io/tapian-aksi2026/

## Isi
| Modul | Fungsi di purwarupa |
|---|---|
| TAPIAN-Peta | Peta 1.912 satuan pendidikan dasar dan menengah di Kota Padang, Kab. Padang Pariaman, dan Kab. Agam dengan kelas bahaya banjir dan banjir bandang InaRISK |
| TAPIAN-Jejak | Riwayat kerusakan 12 sekolah rusak di Kota Padang (banjir November 2025) sebagai lapis validasi |
| TAPIAN-Putus | Simulator aturan warna Hijau / Kuning / Merah |
| TAPIAN-Lahan | Pijakan hukum lahan pengganti (Perda Sumbar 7/2023 Pasal 11 ayat (1); PP 27/2014 Pasal 21 ayat (1)) |

## Data (`data/`)
- `sekolah.json`, `sekolah.csv`: NPSN, nama, bentuk, status, kabupaten/kota, kode kecamatan, koordinat, indeks bahaya banjir (`hb`), indeks bahaya banjir bandang (`hbb`), kelas (`T` tinggi ≥0,667; `S` sedang 0,334–0,666; `R` rendah <0,334; `N` di luar zona/NoData).
- `ringkasan.json`: agregat per daerah dan 12 sekolah validasi.
- `batas.json`: batas kabupaten/kota GADM v4.1 (disederhanakan).

Koordinat dianggap tidak valid bila kosong atau di luar kotak batas Sumatera Barat (lintang −3,6 s.d. 1,0; bujur 98,5 s.d. 101,95).

## Sumber
- Kementerian Pendidikan Dasar dan Menengah. (2026). Data referensi satuan pendidikan. https://referensi.data.kemendikdasmen.go.id
- Badan Nasional Penanggulangan Bencana. (2026). InaRISK ImageServer `INDEKS_BAHAYA_BANJIR` dan `INDEKS_BAHAYA_BANJIRBANDANG`. https://gis.bnpb.go.id/server/rest/services/inarisk
- GADM v4.1. https://gadm.org
- Mulyana (2025), Kompas TV, daftar 22 sekolah rusak di Padang.

Data diambil 6 Desember 2026. Purwarupa ini alat bantu kajian, bukan keputusan resmi pemerintah. Warna adalah rekomendasi yang wajib diverifikasi Dinas Pendidikan dan BPBD di lapangan.

## Penulis
I Dewa Putu Sanjaya Ditha — D-IV Manajemen Aset Publik, PKN STAN.

Kode: lisensi MIT. Data mengikuti ketentuan pemilik masing-masing.
