<div align="center">

# 🧭 NAVIGA — Navigasi Gadai

### Prototipe Pengolahan Laporan, Notifikasi, dan Alur Kerja Multiunit

Pengembangan lanjutan NAVIGA dengan pemrosesan dokumen dan pesan suara secara lokal, autentikasi Better Auth, serta penyimpanan PostgreSQL.

![Next.js](https://img.shields.io/badge/Next.js-15.3.3-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-18-149ECA?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Status](https://img.shields.io/badge/Status-Prototipe_Akademik-amber)

[Deskripsi](#-deskripsi-proyek) · [Perubahan Versi](#-perubahan-dari-versi-pertama) · [Fitur](#-fitur-utama) · [Instalasi](#-menjalankan-secara-lokal) · [Tim](#-konteks-akademik-dan-tim) · [Disclaimer](#-catatan-penting)

</div>

---

## 📝 Deskripsi Proyek

**NAVIGA (Navigasi Gadai)** adalah prototipe aplikasi web untuk mengeksplorasi dukungan pekerjaan administratif pada Unit Pelayanan Cabang (UPC) PT Pegadaian. Aplikasi membantu pengguna membaca laporan gadai dan angsuran, menyusun pesan pengingat, menghasilkan pesan suara, serta mengelola tugas internal.

Repository **NAVIGA_V2** merupakan pengembangan lanjutan dari [NAVIGA_ProjectMagang](https://github.com/brandmathias/NAVIGA_ProjectMagang). Konteks akademik dan tujuan awalnya dipertahankan, sedangkan arsitektur, pengolahan dokumen, pengelolaan akun, dan penyimpanan data telah berkembang.

Pada versi ini, PDF digital dibaca langsung dengan **pypdf**, dokumen hasil pindai dan foto diproses menggunakan **RapidDoc CPU**, dan audio dibuat dengan **Piper TTS**. XLSX dibaca langsung melalui parser spreadsheet. Pemrosesan dokumen dan sintesis suara berjalan di mesin yang menjalankan server aplikasi.

> **Status: prototipe akademik.** NAVIGA bukan sistem produksi resmi PT Pegadaian dan tidak terhubung dengan basis data operasional perusahaan.

## 🔄 Perubahan dari Versi Pertama

| Aspek | Arah pengembangan NAVIGA V2 |
| --- | --- |
| Autentikasi | Better Auth dengan akun, hash kata sandi, dan sesi di PostgreSQL; pendaftaran publik dinonaktifkan. |
| Penyimpanan | PostgreSQL untuk akun, direktori unit, foto profil, riwayat login, papan tugas, lampiran, dan riwayat notifikasi. |
| Ekstraksi dokumen | Pembacaan PDF digital terlebih dahulu; RapidDoc CPU menjadi fallback OCR ketika hasil pembacaan belum memadai. |
| Impor foto | Foto tabel gadai maupun angsuran dalam format JPG, JPEG, PNG, dan WEBP. |
| Impor angsuran | XLSX dibaca langsung dari lembar pertama, kemudian dipetakan ke data angsuran. |
| Pesan suara | Piper lokal dengan suara bahasa Indonesia dan keluaran WAV. |
| Cakupan akses | Superadmin dan Admin Unit; hasil impor dibatasi berdasarkan lima digit awal SBG atau nomor kredit yang terdaftar. |
| Manajemen unit | Identitas unit, prefix, kontak, lokasi, pengelola, penaksir, dan beberapa akun admin unit. |
| Antarmuka | Dashboard sesuai unit, profil akun, navigasi, tema sidebar, dan papan tugas yang dikembangkan kembali. |

Alur utama aplikasi saat ini tidak menggunakan Firebase, Firestore, Genkit, atau Gemini. Istilah “broadcast” pada menu merujuk pada persiapan dan tindak lanjut notifikasi per nasabah; integrasi WhatsApp menggunakan tautan `wa.me` yang dibuka pengguna.

## ✨ Fitur Utama

### 📊 Dashboard Profil Unit

- Informasi unit sesuai akun yang sedang login.
- Alamat, kontak, serta informasi pengelola dan penaksir.
- Peta lokasi dan tampilan Street View jika tersedia.
- Informasi profil pusat untuk akun Superadmin.

### 📄 Pengolahan Laporan Gadai

- Impor PDF digital, PDF hasil pindai, atau foto tabel gadai.
- Ekstraksi nama nasabah, nomor SBG, jatuh tempo, dan nomor telepon yang terbaca pada laporan.
- Pembatasan hasil berdasarkan prefix unit aktif dan cakupan akun, diperiksa di server.
- Penyusunan dan penyalinan template pengingat.
- Pembukaan WhatsApp dengan teks yang disiapkan, jika nomor seluler Indonesia valid.
- Pembuatan, pratinjau, dan pengunduhan pesan suara WAV.

### 📑 Pengolahan Laporan Angsuran

- Impor XLSX atau foto tabel angsuran.
- Pembacaan nomor kredit dan informasi angsuran sesuai format laporan yang didukung parser.
- Penyaringan berdasarkan prefix unit aktif.
- Penyalinan template pesan dan pembuatan audio pengingat.

**Laporan angsuran yang didukung tidak memuat nomor WhatsApp.** Karena itu, modul ini menyediakan salin template dan audio tanpa tombol pengiriman WhatsApp.

### 🔊 Pesan Suara Lokal

- Sintesis suara menggunakan Piper dengan voice bawaan `id_ID-news_tts-medium`.
- Layanan berjalan pada `127.0.0.1:5000` secara default.
- Audio dapat diputar dan diunduh sebagai berkas WAV.
- Pengiriman audio ke WhatsApp dilakukan pengguna secara manual setelah mengunduhnya.

### 📋 Manajemen Tugas

- Papan Kanban dengan kolom To Do, In Progress, dan Done sebagai susunan awal.
- Penambahan tugas dan kolom, serta pemindahan tugas melalui drag-and-drop.
- Prioritas, tenggat, identitas pembuat, dan lampiran tugas.
- Penyimpanan papan dan berkas lampiran di PostgreSQL.
- Cakupan papan mengikuti unit; papan Superadmin memiliki cakupan akun tersendiri.

### 🏢 Manajemen Unit dan Akun

- Menu khusus Superadmin untuk mendaftarkan dan memperbarui unit.
- Prefix lima digit yang unik untuk membatasi hasil impor.
- Pengelolaan akun admin unit, termasuk pembaruan identitas dan kata sandi serta penonaktifan akun.
- Dukungan beberapa akun admin dalam satu unit.

### 👤 Profil dan Riwayat

- Foto profil akun dan perubahan kata sandi.
- Riwayat login dengan waktu, browser, perangkat, dan lokasi jika tersedia.
- Riwayat tindakan notifikasi, termasuk penyalinan pesan dan pembukaan WhatsApp.
- Admin Unit melihat riwayat notifikasi unitnya; Superadmin dapat melihat riwayat lintas unit.

**Catatan:** status “WhatsApp Dibuka” mencatat tindakan membuka tautan. Status tersebut bukan bukti pesan telah terkirim atau diterima nasabah.

## 🛠️ Teknologi

| Bagian | Teknologi |
| --- | --- |
| Aplikasi web | Next.js 15.3.3 dengan App Router, React 18, TypeScript 5 |
| Antarmuka | Tailwind CSS 3.4, komponen berbasis Radix UI, Lucide, Framer Motion |
| Formulir dan validasi | React Hook Form, Zod |
| Autentikasi | Better Auth dengan peran `superadmin` dan `unit` |
| Basis data | PostgreSQL melalui `pg` |
| PDF digital | Python dan pypdf |
| OCR PDF/foto | RapidDoc CPU 0.9.9 dan model ONNX lokal |
| Spreadsheet | SheetJS (`xlsx`) |
| Text-to-Speech | Piper TTS 1.5.0 |
| Kanban | `@hello-pangea/dnd` |
| Pengujian | Node.js test runner; skrip E2E Python tersedia di `tests/` |

## 🚀 Menjalankan Secara Lokal

Panduan berikut mengikuti skrip **Windows PowerShell** yang disediakan repository.

### 1. Prasyarat

- Node.js dan npm yang kompatibel dengan dependensi pada `package-lock.json`.
- PostgreSQL yang aktif dan dapat diakses aplikasi.
- Python 3 dengan launcher `py`, dukungan `venv`, dan `pip` untuk OCR serta TTS.
- Internet saat instalasi paket dan pengunduhan awal model OCR serta voice Piper.
- Data akun yang sudah tersedia di PostgreSQL, atau registry lokal lama untuk jalur migrasi pada langkah 3.

Pemrosesan dokumen dan suara dilakukan lokal setelah dependensi dan model siap. Peta, Google Fonts, tautan WhatsApp, dan badge README tetap menggunakan layanan eksternal ketika diakses.

### 2. Ambil Repository dan Atur Environment

```powershell
git clone https://github.com/brandmathias/NAVIGA_V2.git
cd NAVIGA_V2
npm ci
```

Buat `.env.local` di direktori utama dengan konfigurasi berikut. Sesuaikan pengguna, kata sandi, dan alamat PostgreSQL dengan lingkungan sendiri.

```dotenv
DATABASE_URL=postgresql://USER:PASSWORD@127.0.0.1:5432/naviga
BETTER_AUTH_SECRET=GANTI_DENGAN_SECRET_ACAK_MINIMAL_32_KARAKTER
BETTER_AUTH_URL=http://localhost:3000
```

Gunakan secret acak milik instalasi sendiri. File `.env.local` tidak disertakan dalam Git.

### 3. Siapkan Database dan Akun

Jika database `naviga` belum tersedia, jalankan perintah berikut menggunakan akun PostgreSQL dengan izin membuat database. Skrip ini membuat database bernama `naviga`.

```powershell
npm run db:ensure:naviga
```

Siapkan tabel Better Auth, foto profil, dan riwayat login:

```powershell
npm run auth:migrate
```

**Penting untuk clone baru:** repository belum menyediakan seed akun mandiri untuk database kosong. Pendaftaran publik juga dinonaktifkan. Sebelum dapat login, pulihkan database pengembangan yang sudah berisi akun, atau gunakan jalur migrasi registry lama berikut.

Untuk instalasi yang memiliki registry NAVIGA lokal sebelumnya:

1. Pulihkan berkas `.naviga/unit-registry.json` dari instalasi milik sendiri. Berkas ini tidak disertakan dalam repository.
2. Tambahkan environment kata sandi awal sesuai akun yang ada pada registry:

   ```dotenv
   NAVIGA_SUPERADMIN_EMAIL=EMAIL_SUPERADMIN_PADA_REGISTRY
   NAVIGA_SUPERADMIN_PASSWORD=KATA_SANDI_AWAL_SUPERADMIN
   NAVIGA_BOOTSTRAP_WANEA_PASSWORD=KATA_SANDI_AWAL_WANEA
   NAVIGA_BOOTSTRAP_RANOTANA_PASSWORD=KATA_SANDI_AWAL_RANOTANA
   ```

3. Jalankan bootstrap hanya pada database yang tabel penggunanya masih kosong:

   ```powershell
   npm run auth:bootstrap
   npm run auth:verify
   ```

Bootstrap saat ini mengenali kata sandi awal Superadmin serta akun lama Wanea dan Ranotana. Registry dengan akun lain memerlukan penyesuaian migrasi terlebih dahulu. Jika tabel pengguna sudah berisi akun, bootstrap melewati proses impor; perintah tersebut bukan alat reset akun.

Setelah login, Superadmin dapat mendaftarkan unit dan akun admin berikutnya melalui **Manajemen Unit**. Akun, direktori unit, dan sesi aktif versi ini menggunakan PostgreSQL; registry JSON hanya menjadi masukan migrasi lama.

Tabel papan tugas, lampiran, direktori unit, dan riwayat notifikasi disiapkan oleh kode saat fitur terkait diakses. Akun database aplikasi perlu izin membuat tabel dan indeks yang diperlukan.

### 4. Pasang OCR dan Piper

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/setup-local-pdf.ps1
npm run piper:setup
```

- `setup-local-pdf.ps1` memasang pypdf dan RapidDoc CPU di `.tools/rapid-doc`, lalu menyiapkan model lokal. Runtime OCR ini juga digunakan untuk impor foto.
- `piper:setup` memasang Piper di `.tools/piper` dan mengunduh voice ke `.tools/piper-voices`.
- Java tidak diperlukan untuk jalur ekstraksi PDF ini.

### 5. Jalankan Aplikasi

```powershell
npm run dev:local
```

Buka [http://localhost:3000](http://localhost:3000), lalu masuk menggunakan akun yang telah disiapkan. `dev:local` menyalakan Piper jika belum aktif, kemudian menjalankan Next.js.

Untuk menjalankan kedua proses secara terpisah:

```powershell
# Terminal pertama
npm run piper:start

# Terminal kedua
npm run dev
```

`npm run dev` sendiri tidak menyalakan Piper. Untuk menjalankan build aplikasi, gunakan `npm run build` lalu `npm start`; PostgreSQL, konfigurasi akun, runtime OCR, dan layanan Piper tetap harus disiapkan terpisah.

### Konfigurasi Lokal Tambahan

| Variabel | Kegunaan |
| --- | --- |
| `PIPER_BASE_URL` | Alamat HTTP layanan Piper lokal; default `http://127.0.0.1:5000`. |
| `RAPID_DOC_PYTHON` | Lokasi executable Python untuk pypdf/RapidDoc jika berbeda dari `.tools/rapid-doc`. |
| `NATIVE_PDF_TIMEOUT_MS` | Batas waktu pembacaan PDF digital; default 30.000 ms. |
| `LOCAL_PDF_TIMEOUT_MS` | Batas waktu OCR PDF; default 180.000 ms, maksimum 300.000 ms. |
| `LOCAL_IMAGE_TIMEOUT_MS` | Batas waktu OCR foto; mengikuti konfigurasi OCR PDF jika tidak diisi. |

## 🗂️ Struktur Repository

```text
src/
├── app/
│   ├── (main)/       # Dashboard, impor, tugas, profil, riwayat, manajemen unit
│   ├── api/          # Auth, tugas, lampiran, profil, dan riwayat notifikasi
│   └── login/        # Halaman login
├── components/       # Komponen antarmuka dan papan Kanban
├── lib/              # Auth, repository PostgreSQL, parser, klien OCR dan TTS
└── types/            # Tipe data aplikasi
db/migrations/        # SQL untuk papan tugas, lampiran, dan riwayat notifikasi
scripts/              # Setup/start OCR dan Piper, migrasi serta bootstrap akun
tests/                # Pengujian otomatis dan skrip E2E
public/               # Aset statis
docs/                 # Blueprint serta catatan desain dan implementasi
graphify-out/         # Peta hubungan kode untuk navigasi pengembangan
```

Direktori `.tools/`, `.naviga/`, dan berkas environment bersifat lokal serta diabaikan oleh Git. Isi `docs/` mencakup catatan historis; implementasi pada `src/` dan skrip aktif menjadi acuan perilaku versi ini.

## 🧪 Pemeriksaan Pengembangan

```powershell
npm test
npm run typecheck
npm run build
```

`npm test` menjalankan berkas `tests/*.test.mjs`, termasuk pemeriksaan parser, cakupan unit, kontrak API, lampiran, riwayat, dan komponen. Skrip E2E Python tidak dijalankan oleh perintah ini; skrip tersebut membutuhkan aplikasi aktif dan lingkungan pengujian tersendiri.

## 🎓 Konteks Akademik dan Tim

NAVIGA berawal dari proyek **Program Magang di PT Pegadaian** untuk pemenuhan mata kuliah Magang, Program Studi Teknik Informatika, Fakultas Teknik, **Universitas Sam Ratulangi**, Manado.

Periode proyek awal: **Semester 7, Agustus–November 2025**. Repository V2 melanjutkan pengembangan teknis dari prototipe tersebut.

Tim pengembang proyek awal:

- **BRANDO MATHIAS ZUSRIADI**
- **SAVIO HENDRIKO PALENDENG**

Riwayat dan dokumentasi versi pertama tersedia pada [NAVIGA_ProjectMagang](https://github.com/brandmathias/NAVIGA_ProjectMagang).

## ⚠️ Catatan Penting

- Aplikasi merupakan prototipe untuk pembelajaran, demonstrasi, dan evaluasi akademik; bukan layanan resmi PT Pegadaian.
- Tidak terdapat integrasi dengan sistem internal atau basis data produksi PT Pegadaian.
- Impor PDF, XLSX, dan foto dibatasi **10 MB per berkas**. Parser mengikuti bentuk laporan yang didukung; hasil OCR perlu diperiksa pengguna sebelum dipakai menyusun pesan.
- Pembukaan WhatsApp dan pengiriman pesan memerlukan tindakan pengguna. Aplikasi tidak menyediakan pengiriman massal otomatis maupun konfirmasi penerimaan pesan.
- Gunakan data sintetis atau data yang telah dianonimkan untuk demonstrasi. Jangan sertakan dokumen nasabah, kredensial, registry akun, maupun cadangan database dalam repository publik.

## 📄 Lisensi dan Penggunaan

Proyek dikembangkan dalam konteks akademik dan pendidikan. Repository ini belum menyertakan berkas `LICENSE` yang menetapkan lisensi penggunaan ulang; hubungi pemilik repository untuk izin penggunaan atau distribusi. Nama dan merek pihak terkait tetap menjadi milik pemiliknya masing-masing.

---

<div align="center">

**NAVIGA — Navigasi Gadai**<br>
Teknik Informatika · Fakultas Teknik · Universitas Sam Ratulangi

*Dikembangkan sebagai prototipe akademik dan kelanjutan proyek magang.*

</div>
