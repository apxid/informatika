# Petunjuk Upload ke GitHub Pages (Auto-Detect)

Aplikasi **Rekap Nilai Rapor — Leger Siswa** dapat membaca file leger otomatis dari folder `assets/` di GitHub Pages — tanpa perlu memilih folder manual.

## Masuk dengan PIN

Saat halaman dibuka, muncul layar **Masukkan PIN** sebelum aplikasi terbuka. Masukkan PIN lalu klik **Masuk** (atau tekan Enter).

- **PIN default: `1212`** (digunakan bila belum pernah diubah).
- Layar login **tidak menampilkan PIN default** — sebut/minta PIN hanya kepada guru yang berwenang.
- Setelah masuk, tombol **Ubah PIN** (pojok kanan atas) mengganti PIN: masukkan PIN saat ini, lalu PIN baru (4 digit angka) + konfirmasi. PIN baru tersimpan di browser (localStorage) dan dipakai pada kunjungan berikutnya.
- Tombol **Kunci** mengunci ulang aplikasi ke layar PIN tanpa menutup tab.

PIN disimpan per-browser. Setiap guru dapat memakai PIN sendiri di komputernya masing-masing.

## Struktur folder di repo GitHub

Repo Anda: `apxid/informatika` (sudah aktif GitHub Pages di `https://apxid.github.io/informatika/`).

Susun folder seperti ini:

```
informatika/                         ← root repo
└── snilai/
    ├── index.html                   ← file aplikasi (rename dari Rekap_Nilai_Rapor_Leger.html)
    ├── manifest.json                ← OPSIONAL (lihat catatan di bawah)
    └── assets/
        ├── f_legersemua_KELAS 9A.xlsx
        ├── f_legersemua_KELAS 9B.xlsx
        ├── f_legersemua_KELAS 9C.xlsx
        ├── f_legersemua_KELAS 9D.xlsx
        ├── f_legersemua_KELAS 9E.xlsx
        ├── f_legersemua_KELAS 9F.xlsx
        ├── f_legersemua_KELAS 9G.xlsx
        ├── f_legersemua_KELAS 9H.xlsx
        └── f_legersemua_KELAS 9I.xlsx
```

> Bisa juga kelas **7A–7I** atau **8A–8I** — aplikasi otomatis memindai ketiganya. Bila ingin kelas lain sekaligus, cukup tambahkan file-nya di folder `assets/` dengan pola nama yang sama.

## Langkah upload

### A. Lewat situs GitHub (paling mudah)

1. Buka repo `https://github.com/apxid/informatika`.
2. Klik **Add file → Upload files** (atau masuk ke folder `snilai/assets/` dulu lalu upload).
3. Drag-drop semua file `.xlsx` ke folder `snilai/assets/`.
4. Upload `index.html` ke folder `snilai/` (rename `Rekap_Nilai_Rapor_Leger.html` → `index.html`).
5. Tulis commit message, klik **Commit changes**.
6. Tunggu ~30 detik–1 menit agar GitHub Pages membangun ulang.
7. Buka: **`https://apxid.github.io/informatika/snilai/`** → aplikasi otomatis mendeteksi file leger.

### B. Lewat Git CLI

```bash
git clone https://github.com/apxid/informatika.git
cd informatika
mkdir -p snilai/assets

# salin file aplikasi
cp /path/Rekap_Nilai_Rapor_Leger.html snilai/index.html

# salin file leger
cp "/path/f_legersemua_KELAS 9A.xlsx" snilai/assets/
# ... ulangi untuk 9B s.d. 9I

git add snilai
git commit -m "Tambah aplikasi rekap nilai + data leger kelas 9"
git push
```

Setelah push, buka `https://apxid.github.io/informatika/snilai/`.

## Bagaimana auto-detect bekerja

Saat halaman dibuka via `https://`, aplikasi otomatis:

1. Mengambil URL folder `assets/` (default `./assets/` — relatif terhadap lokasi `index.html`).
2. **Memindai 27 pola nama** kandidat: kelas 9A–9I, 8A–8I, 7A–7I (file `f_legersemua_KELAS {kelas}.xlsx`). Hanya file yang benar-benar ada (respons HTTP 200) yang dipakai. Byte file diunduh sekali dan di-cache, sehingga tombol PROSES tidak perlu mengunduh ulang.
3. **Bila `./assets/` kosong**, aplikasi otomatis mencoba beberapa folder alternatif (`./snilai/assets/`, `../snilai/assets/`, dst. serta URL absolut `…/informatika/snilai/assets/`) sampai menemukan file. Jadi auto-detect tetap jalan walau HTML tidak persis berada di folder `snilai/`.
4. **(Opsional) Membaca `manifest.json`** bila ada, untuk menambahkan nama file non-standar.
5. Menampilkan daftar kelas terdeteksi, lalu tombol **PROSES** aktif.

Karena memakai **pemindaian langsung ke GitHub Pages** (bukan GitHub API), tidak ada batas rate-limit — aman dipakai bersamaan oleh banyak guru di sekolah.

### Bila muncul "Tidak ada file terdeteksi"

- Klik tombol **⚙️ Pakai URL GitHub saya** — mengisi otomatis URL absolut `https://apxid.github.io/informatika/snilai/assets/` lalu memindai ulang. Ini solusi paling cepat.
- Atau buka kotak **🧪 Test URL langsung**, tempel URL satu file (mis. `https://apxid.github.io/informatika/snilai/assets/f_legersemua_KELAS%209A.xlsx`) dan klik **Test** — akan tampil status HTTP pasti (200 OK / 404 / error CORS) untuk memastikan file benar-benar online.
- Laporan di layar juga menampilkan **URL folder yang dipakai aplikasi** (versi absolut, sudah di-resolve) dan ringkasan hasil pemindaian, sehingga penyebabnya langsung kelihatan.
- Bila address bar diawali `file://` (membuka file langsung dari komputer), auto-detect tidak bisa berjalan — fetch diblokir browser. Solusi: unggah HTML ke GitHub Pages, atau pakai tab **📁 Folder Lokal**.

## Catatan

- **Nama file harus persis** `f_legersemua_KELAS 9A.xlsx` (huruf besar `KELAS`, spasi sebelum angka kelas). Spasi dalam nama file tidak masalah — aplikasi meng-encode otomatis.
- **`manifest.json` opsional.** Hanya dibutuhkan bila Anda memakai nama file yang tidak mengikuti pola standar (mis. `leger_9A_ganjil.xlsx`). Formatnya:
  ```json
  { "files": ["nama_file_1.xlsx", "nama_file_2.xlsx"] }
  ```
  Letakkan di folder `assets/`. Bila semua nama sudah standar, **tidak perlu** manifest.json.
- **URL folder assets dapat diubah** lewat kotak input di Langkah 1. Default `./assets/`. Bila aplikasi dipindah lokasi, ubah ke URL absolut, mis. `https://apxid.github.io/informatika/snilai/assets/`.
- **Mode offline:** buka tab **Folder Lokal** untuk memilih folder di komputer tanpa internet (sama seperti versi sebelumnya).
- **File leger tidak diubah** oleh aplikasi — hanya dibaca. Nilai Smt5/Smt6 yang Anda input hanya tersimpan di memori browser dan ikut diekspor ke file Excel hasil unduhan.
- **Cache GitHub Pages:** setelah upload, bila perubahan belum muncul, lakukan hard-refresh (Ctrl+Shift+R) atau tunggu 1–2 menit. GitHub Pages kadang butuh waktu untuk propagasi.

## Saran nilai otomatis untuk Smt5 & Smt6

Pada Langkah 3 (tabel), tersedia tombol **🔮 Sarankan Smt5 & Smt6**. Klik untuk mengisi otomatis sel Smt5/Smt6 yang masih kosong berdasarkan **tren nilai Smt1–4** siswa (regresi linear / least-squares), dibulatkan ke bilangan bulat, dibatasi 0–100.

- **Sel saran berwarna kuning** agar mudah dibedakan dari nilai yang Anda ketik manual.
- **Saran hanya mengisi sel kosong** — tidak menimpa nilai yang sudah Anda isi.
- **Saat Anda mengedit sel saran**, warna kuning hilang otomatis (dianggap sudah ditinjau).
- **Smt6 mempertimbangkan Smt5 nyata** (yang Anda ketik manual), bukan saran — agar tidak ada umpan balik ganda.
- Tombol **🧹 Hapus saran** membuang semua sel saran yang belum diedit (sel manual tetap).
- Saran ini **hanya perkiraan statistik dari tren**, bukan nilai final. Tetap periksa dan sesuaikan dengan penilaian profesional Anda sebelum SIMPAN & DOWNLOAD.

Contoh: siswa dengan nilai Smt1–4 = [82, 88, 84, 84] → saran Smt5 = 85, Smt6 = 85. Siswa [78, 82, 81, 91] (tren naik) → saran Smt5 = 93, Smt6 = 96.

## Tingkat Ketercapaian TP & Auto-fill (T/R)

Pada Langkah 3, daftar TP bawaan Informatika = **4 TP**: **TP.9116, TP.9117, TP.9118, TP.9119** (dapat ditambah/dihapus via editor TP). Setiap TP per siswa ditandai:

- **T** = Tercapai (optimal)
- **R** = Perlu peningkatan

Sesuai format import rapor, kolom **TR** mencacah jumlah **R**, dan kolom **OP** mencacah jumlah **T**. Kolom **NILAI** menampilkan **Valid** / **Tidak Valid** otomatis.

Tombol **⚡ Auto-fill TP** mengisi penanda T/R semua siswa berdasarkan nilai rapor (semester terpilih, fallback rerata):

- **Nilai = 100** → semua TP ditandai **T** (tidak ada R) — sesuai aturan validasi.
- **Nilai < 100** → **minimal 1 T + 1 R**; T boleh lebih dari satu sesuai performa (≥90 → 3T, ≥80 → 2T, ≥70 → 1T, untuk 4 TP).
- Bila sudah ada penanda, akan muncul konfirmasi sebelum menimpa.

Contoh hasil (kelas 9A): ABI SALAM nilai 100 → T,T,T,T (Valid); ADI BAGUS nilai 85 → R,T,T,R (TR=2, OP=2, Valid). Bila nilai rapor kosong, TP siswa itu tidak diisi.

## Verifikasi cepat setelah upload

Buka `https://apxid.github.io/informatika/snilai/assets/f_legersemua_KELAS%209A.xlsx` langsung di browser — bila file terunduh/terbuka, berarti URL benar dan aplikasi akan mendeteksinya. (Tanda `%20` adalah encoding spasi, normal.)

Lalu buka `https://apxid.github.io/informatika/snilai/` — akan muncul status **"X file leger terdeteksi siap diproses"** dengan daftar kelas.
