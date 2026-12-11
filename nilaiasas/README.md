# Aplikasi Cek Nilai Asas Informatika Terintegrasi

Sistem terintegrasi untuk **pengecekan nilai Asas Informatika** dan **pelaksanaan remidial online** untuk siswa Kelas 9 SMP Negeri 1 Moga.

## Ringkasan Sistem

Sistem ini terdiri dari:
- **1 Spreadsheet** (database terpusat dengan 9 sheet)
- **2 HTML** (cek_nilai.html untuk cek nilai, remidi.html untuk remidial)
- **1 Code.gs** (backend Google Apps Script terintegrasi)

### Alur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                     SISWA LOGIN                              │
│              (Kelas + Nama + Password)                       │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
            ┌─────────────────────┐
            │   CEK NILAI ASAS    │
            │   (cek_nilai.html)  │
            └─────────┬───────────┘
                      │
              ┌───────┴────────┐
              │                │
        Nilai ≥ KKM       Nilai < KKM
              │                │
         ✓ TUNTAS       ┌──────┴───────┐
                        │              │
                  Klik Tombol      Login Langsung
                  "Remidi"         (remidi.html)
                        │              │
                        └──────┬───────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   REMIDIAL ONLINE   │
                    │   (remidi.html)     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  SUBMIT JAWABAN     │
                    │  (auto-update nilai)│
                    └─────────────────────┘
                               │
                               ▼
                    ┌─────────────────────────────┐
                    │  UPDATE NILAI ASAS OTOMATIS │
                    │  • Remedial 100    → 80    │
                    │  • Remedial 90-96   → 79    │
                    │  • Remedial 78-89   → 78    │
                    └─────────────────────────────┘
```

## File dalam Paket

```
cek-nilai-remidi-integrated/
├── Code.gs                              # Backend GAS terintegrasi
├── cek_nilai.html                       # Halaman cek nilai asas
├── remidi.html                          # Halaman remidial online
├── Database_Nilai_Asas_Remidi_Kelas9.xlsx  # Spreadsheet database
└── README.md                            # Dokumen ini
```

## Cara Setup & Deployment

### Langkah 1: Setup Spreadsheet

1. Buka [Google Drive](https://drive.google.com)
2. Upload file `Database_Nilai_Asas_Remidi_Kelas9.xlsx` ke Google Drive
3. Klik kanan file → **Buka dengan** → **Google Spreadsheet**
4. Spreadsheet akan terbuka dengan 9 sheet:
   - `DataSiswa` - 284 siswa Kelas 9 (9A-9I) dengan nilai asas & kredensial
   - `Token` - 10 token kelas (guru + 9A-9I)
   - `Soal` - 30 soal pilihan ganda
   - `LogAkses` - Log akses cek nilai (kosong, akan terisi otomatis)
   - `LogRemidi` - Log sesi remidi (kosong, akan terisi otomatis)
   - `Jawaban` - Jawaban remidi siswa (kosong, akan terisi otomatis)
   - `TargetMotivasi` - 7 kalimat motivasi berjenjang
   - `TargetRemedial` - Link target remedial
   - `Konfigurasi` - Pengaturan sistem

5. **Salin Spreadsheet ID** dari URL:
   ```
   https://docs.google.com/spreadsheets/d/INI_SPREADSHEET_ID/edit
                                       ↑
                              Salin bagian ini
   ```

### Langkah 2: Setup Google Apps Script

1. Buka [script.google.com](https://script.google.com)
2. Klik **New Project** (atau Proyek Baru)
3. Hapus kode default di editor
4. Buka file `Code.gs` dari paket ini, **copy semua isinya**
5. **Paste** ke editor Google Apps Script
6. Spreadsheet ID sudah terisi otomatis:
   ```javascript
   const SPREADSHEET_ID = "1kelDUUNsSu34kpMOSDhEcCZpJxcWWfMPQxZNZ54e8WM";
   ```
   *(Jika Anda pakai spreadsheet lain, ganti dengan ID Anda)*
7. Klik **Save** (ikon disket) - beri nama project: "Cek Nilai Asas Terintegrasi"

### Langkah 3: Setup Web App (Deploy)

1. Klik **Deploy** → **New deployment** di kanan atas
2. Klik ikon ⚙️ → pilih **Web app**
3. Isi:
   - **Description**: `Cek Nilai Asas Terintegrasi v1.0`
   - **Execute as**: **Me** (email Anda)
   - **Who has access**: **Anyone** (siapa saja bisa akses)
4. Klik **Deploy**
5. **Authorisasi akses** saat diminta (klik akun → Advanced → Go to project)
6. **Salin Web App URL** yang muncul (format: `https://script.google.com/macros/s/XXXX/exec`)

URL yang sudah dikonfigurasi di paket ini:
```
https://script.google.com/macros/s/AKfycbz07uyEt--5WDOmBmnAkqEkfTeDyA6WCCOeELlOZWKxsneBh7CBC7Tbz-P-8_HyQ0Bc/exec
```

> **PENTING**: Jika Anda mengubah Spreadsheet ID, Anda perlu **re-deploy** Web App:
> - Buka project GAS → **Deploy** → **Manage deployments**
> - Klik ikon ✏️ (edit) di deployment yang ada
> - Pilih **Version: New version** → **Deploy**
> - URL Web App akan tetap sama (tidak berubah)

### Langkah 4: HTML sudah siap tempel

File `cek_nilai.html` dan `remidi.html` sudah dikonfigurasi dengan URL backend di atas.
Anda bisa langsung upload ke GitHub Pages / Netlify / hosting tanpa perlu edit apapun.

#### Opsi A: GitHub Pages (Gratis, Recommended)
1. Buat repository baru di GitHub (misal: `cek-nilai-asas`)
2. Upload `cek_nilai.html` dan `remidi.html` ke repo
3. Aktifkan **Settings** → **Pages** → **Deploy from branch** → **main**
4. Akses di: `https://username.github.io/cek-nilai-asas/cek_nilai.html`

#### Opsi B: Netlify Drop
1. Buka [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag & drop folder berisi kedua HTML
3. Salin URL yang diberikan

#### Opsi C: Hosting Sendiri
Upload kedua HTML ke hosting Anda (cPanel, VPS, dll).

### Langkah 5: Test Sistem

1. Pastikan Anda sudah **re-deploy Code.gs** setelah mengganti Spreadsheet ID
2. Buka URL `cek_nilai.html` di browser
3. Login dengan:
   - Kelas: 9A (atau kelas lain)
   - Nama: ABI SALAM (atau nama siswa lain)
   - Password: `cekasas2026`
4. Lihat nilai → jika < KKM, klik tombol **IKUTI REMEDIAL**
5. Halaman remidi akan terbuka di tab baru (tanpa login ulang)
6. Kerjakan soal, submit, dan lihat nilai asas otomatis terupdate

## Fitur Utama

### 1. Cek Nilai Asas
- Login dengan kelas, nama, password
- Tampilan nilai dengan stiker segel interaktif
- Motivasi otomatis berdasarkan rentang nilai
- Peringkat 5 besar kelas
- Status tuntas/belum tuntas
- Deteksi nilai belum diinput guru

### 2. Remidial Online
- **Akses dari Cek Nilai**: Skip login, langsung ke konfirmasi (session menyatu)
- **Akses Langsung**: Login dengan kelas, nama, dan token ujian
- Timer otomatis (2 menit per soal)
- Anti-copy (context menu disabled)
- Heartbeat deteksi sesi inaktif (auto-logout setelah 2 jam)
- 30 soal pilihan ganda (A-E)
- Navigasi soal dengan grid

### 3. Auto-Update Nilai Asas
Setelah submit remidial, sistem akan otomatis update nilai asas dengan ketentuan:

| Kondisi | Nilai Asas Baru |
|---------|----------------|
| Nilai asas < KKM & remidi pertama kali & remedial = 100 | **80** |
| Nilai asas < KKM & remidi pertama kali & remedial 90-96 | **79** |
| Nilai asas < KKM & remidi pertama kali & remedial 78-89 | **78** |
| Remedial < 78 | Tidak ada update (tetap) |
| Sudah remidi sebelumnya | Tidak ada update |

### 4. UI/UX Menarik
- Glassmorphism design dengan tema Sky + Amber
- Animasi: fade-in, slide-up, bounce-in, pulse-glow
- Toast notifications
- Modal pop-up dengan animasi
- Confetti effect saat siswa lulus/nilai tinggi
- Stiker segel nilai interaktif (goyang & buka)
- Responsive untuk mobile & desktop
- Footer dengan link "About" yang membuka popup info aplikasi

### 5. Logging & Tracking
- `LogAkses`: Catat semua aktivitas cek nilai (IP, device, browser, provider)
- `LogRemidi`: Catat sesi remidi dengan timestamp & status
- `Jawaban`: Simpan semua jawaban siswa + nilai

## Sheet Structure

### Sheet: DataSiswa
| Kolom | Nama | Contoh |
|-------|------|--------|
| A | Kelas | 9A |
| B | Nama | ABI SALAM |
| C | Password Cek Nilai | cekasas2026 |
| D | Jenis Kelamin | Laki-laki |
| E | Nilai Asas | 62 |
| F | KKM | 78 |
| G | Username Remidi | ABI SALAM |
| H | Password Remidi | REMIDI |
| I | Sudah Remidi | TIDAK |
| J | Nilai Remidi | (kosong) |
| K | Tanggal Remidi | (kosong) |

### Sheet: Token
| Kelas | Token | Jam Mulai | Jam Selesai |
|-------|-------|-----------|-------------|
| Guru | MBDEV | 05:00:00 | 23:59:00 |
| 9A | REMIDI | 05:00:00 | 21:30:00 |
| ... | ... | ... | ... |

### Sheet: Soal
| No | Soal | Link Gambar | A | B | C | D | E | Kunci | Skor |
|----|------|------------|---|---|---|---|---|-------|------|
| 1 | Saat Google Maps... | (kosong) | Algoritma | Perangkat keluaran | ... | ... | ... | A | 2.5 |

## Troubleshooting

### Error: "Spreadsheet ID belum dikonfigurasi"
- Edit Code.gs, ganti `SPREADSHEET_ID` dengan ID spreadsheet Anda

### Error: "Gagal terkoneksi dengan server"
- Pastikan URL `BACKEND_GAS_URL` / `API` di HTML sudah benar
- Pastikan deployment Web App dengan akses "Anyone"

### Error: "Token salah atau tidak sesuai kelas"
- Cek sheet `Token`, pastikan token untuk kelas tersebut ada
- Cek jam mulai/selesai di sheet Token (format HH:MM:SS)

### Error: "Nilai belum diinput"
- Cek kolom `Nilai` di sheet `DataSiswa` untuk siswa tersebut
- Jika kosong, sistem akan menampilkan pesan "belum siap"

### Sesi remidi langsung logout
- Heartbeat aktif setiap 3 menit
- Jika idle > 2 jam, sesi otomatis OFF

### Nilai asas tidak terupdate setelah remidi
- Cek kolom `Sudah Remidi` (I) - jika "YA", tidak ada update
- Cek apakah nilai asas < KKM sebelum remidi
- Cek apakah nilai remedial ≥ 78

## Keamanan

- Sistem anti-context menu (kanan) untuk cegah copy soal
- Session token dienkripsi base64 dengan timestamp
- Logging IP, device, browser untuk tracking
- Token ujian dengan validasi waktu (jam mulai/selesai)
- Auto-logout untuk sesi inaktif > 2 jam

## Konfigurasi

Edit bagian atas `Code.gs`:
```javascript
const SPREADSHEET_ID = "ID_SPREADSHEET_ANDA";
const TIME_ZONE = "Asia/Jakarta";  // GMT+7 WIB
const KKM_DEFAULT = 78;
```

Edit sheet `Konfigurasi` di spreadsheet untuk:
- Aturan update nilai
- Zona waktu
- Versi app
- Maks soal remidi
- Durasi per soal
- Timeout sesi

## Versi & Update

- **Versi**: 1.0.0
- **Tahun**: 2026
- **Developer**: MB Dev Team
- **Sekolah**: SMP Negeri 1 Moga
- **Timezone**: Asia/Jakarta (GMT+7 WIB)

---

## Quick Test Credentials

### Cek Nilai (semua siswa pakai password yang sama)
- **Password**: `cekasas2026`
- **Kelas tersedia**: 9A, 9B, 9C, 9D, 9E, 9F, 9G, 9H, 9I
- **Total siswa**: 284

### Token Remidi (per kelas)
- **9A-9I**: `REMIDI` (jam 05:00-21:30 WIB)
- **Guru**: `MBDEV` (jam 05:00-23:59 WIB)

---

Untuk bantuan teknis, hubungi developer. Selamat menggunakan!
