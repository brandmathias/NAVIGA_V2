<div align="center">

<img src="public/logo.ico" alt="Logo NAVIGA" width="120" />

# 🧭 NAVIGA — Navigasi Gadai

### Prototipe Pengolahan Laporan, Notifikasi, dan Alur Kerja Multiunit

Pengembangan lanjutan NAVIGA dengan pemrosesan dokumen dan pesan suara secara lokal, autentikasi Better Auth, serta penyimpanan PostgreSQL.

![Next.js](https://img.shields.io/badge/Next.js-15.3.3-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-18-149ECA?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Status](https://img.shields.io/badge/Status-Prototipe_Akademik-amber)

[Deskripsi](#-deskripsi-proyek) · [Perubahan Versi](#-perubahan-dari-versi-pertama) · [Fitur](#-fitur-utama) · [Penggunaan](#-alur-penggunaan) · [Tim](#-konteks-akademik-dan-tim) · [Disclaimer](#-catatan-penting)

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
| Autentikasi | Pengelolaan akses pengguna menggunakan Better Auth. |
| Penyimpanan | Penyimpanan data aplikasi secara terpusat menggunakan PostgreSQL. |
| Ekstraksi dokumen | Pembacaan PDF digital terlebih dahulu; RapidDoc CPU menjadi fallback OCR ketika hasil pembacaan belum memadai. |
| Impor foto | Foto tabel gadai maupun angsuran dalam format JPG, JPEG, PNG, dan WEBP. |
| Impor angsuran | XLSX dibaca langsung dari lembar pertama, kemudian dipetakan ke data angsuran. |
| Pesan suara | Piper lokal dengan suara bahasa Indonesia dan keluaran WAV. |
| Cakupan akses | Dukungan beberapa unit dengan akses sesuai peran dan unit kerja pengguna. |
| Manajemen unit | Pengelolaan profil unit, staf, dan akun admin unit. |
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
- Hasil impor disesuaikan dengan unit kerja dan hak akses pengguna.
- Penyusunan dan penyalinan template pengingat.
- Pembukaan WhatsApp dengan teks yang disiapkan, jika nomor seluler Indonesia valid.
- Pembuatan, pratinjau, dan pengunduhan pesan suara WAV.

### 📑 Pengolahan Laporan Angsuran

- Impor XLSX atau foto tabel angsuran.
- Pembacaan nomor kredit dan informasi angsuran sesuai format laporan yang didukung parser.
- Penyaringan sesuai unit kerja pengguna.
- Penyalinan template pesan dan pembuatan audio pengingat.

**Laporan angsuran yang didukung tidak memuat nomor WhatsApp.** Karena itu, modul ini menyediakan salin template dan audio tanpa tombol pengiriman WhatsApp.

### 🔊 Pesan Suara Lokal

- Sintesis suara berbahasa Indonesia menggunakan Piper lokal.
- Audio dapat diputar dan diunduh sebagai berkas WAV.
- Pengiriman audio ke WhatsApp dilakukan pengguna secara manual setelah mengunduhnya.

### 📋 Manajemen Tugas

- Papan Kanban dengan kolom To Do, In Progress, dan Done sebagai susunan awal.
- Penambahan tugas dan kolom, serta pemindahan tugas melalui drag-and-drop.
- Prioritas, tenggat, identitas pembuat, dan lampiran tugas.
- Penyimpanan papan dan lampiran untuk mendukung kelanjutan pekerjaan.
- Akses papan sesuai cakupan kerja pengguna.

### 🏢 Manajemen Unit dan Akun

- Menu khusus Superadmin untuk mendaftarkan dan memperbarui unit.
- Pengaturan cakupan data sesuai unit kerja.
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
| Autentikasi | Better Auth |
| Basis data | PostgreSQL |
| PDF digital | Python dan pypdf |
| OCR PDF/foto | RapidDoc CPU dan model ONNX lokal |
| Spreadsheet | SheetJS (`xlsx`) |
| Text-to-Speech | Piper TTS |
| Kanban | `@hello-pangea/dnd` |
| Pengujian | Node.js test runner; skrip E2E Python tersedia di `tests/` |

## 🚀 Alur Penggunaan

1. Masuk menggunakan akun yang telah disiapkan pengelola aplikasi.
2. Buka modul gadai atau angsuran, lalu impor laporan sesuai unit kerja.
3. Periksa hasil pembacaan dokumen dan pilih template pengingat.
4. Salin pesan, buka WhatsApp jika nomor tersedia, atau buat pesan suara.
5. Pantau tindak lanjut melalui riwayat aktivitas dan kelola pekerjaan melalui papan tugas.

Konfigurasi lingkungan, penyediaan akun, dan penyiapan layanan dilakukan oleh pengelola aplikasi. Untuk kebutuhan demonstrasi atau pengembangan, hubungi pemilik repository.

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
