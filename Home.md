# Wiki Sistem PBB Manager v8.1

Selamat datang di Wiki Teknis untuk proyek **PBB Manager**. Dokumen ini berfungsi sebagai pusat informasi mengenai arsitektur, keamanan, dan pemeliharaan sistem.

---

## Arsitektur & Teknologi

Sistem ini dibangun dengan stack modern yang dioptimalkan untuk performa dan keamanan pada lingkungan server dengan sumber daya terbatas (seperti VPS ARM64).

*   **Framework**: Next.js 16 (App Router) & React 19.
*   **GIS Engine**: Leaflet v1.9+ dengan dukungan GeoJSON dan integrasi GPX.
*   **Keamanan Core**: Next-Auth v4 dengan enkripsi `bcryptjs`.
*   **Sanitasi Global**: Utilitas `sanitizeText` & `sanitizeNumberString` untuk keamanan input publik (XSS Protection).
*   **ORM / Database**: Prisma dengan SQLite (Default) untuk portabilitas data desa yang mudah dibawa/backup.
*   **Pemrosesan Dokumen**: `pdf-lib` dan `pdfjs-dist` v4.2+ untuk ekstraksi E-SPPT massal.

---

## Hardening & Transparansi Keamanan (Update April 2026)

Kami terus melakukan audit keamanan untuk memastikan data warga tetap terlindungi. Berikut adalah langkah-langkah *hardening* terbaru di v8.1:

### 1. Sanitasi Input & Anti-XSS (v8.1)
- **Global Stripping**: Seluruh input teks pada portal publik (seperti Nama Pengaju, Alamat, dan Nomor Surat) serta metadata GIS kini diproses melalui algoritma pembersihan karakter HTML/Script berbahaya.
- **Numeric Validation**: Validasi ketat pada NOP dan NIK menggunakan regex untuk memastikan hanya angka yang masuk ke sistem, mencegah injeksi SQL sederhana maupun kesalahan input.
- **Format Normalization**: Otomatisasi pengubahan huruf kecil ke besar (Capitalization) dan penghapusan spasi berlebih pada data sensitif seperti NOP.

### 2. Perbaikan Desain Keamanan Sebelumnya
- **Audit Kredensial**: Menghapus seluruh kata sandi yang di-hardcode. Semua kredensial administratif kini dikelola melalui variabel lingkungan (`.env`).
- **Validasi Path**: Menambahkan sanitasi ketat pada API Restoration dan Upload GIS untuk mencegah serangan *Path Traversal*.

---

## Indeks Dokumentasi Lengkap

Gunakan panduan berikut untuk kebutuhan operasional Anda:

| Dokumen | Deskripsi |
| :--- | :--- |
| **[Panduan Instalasi](./Panduan-Instalasi.md)** | Instruksi penyiapan server, Node.js, dan inisialisasi database. |
| **[Panduan Pengaturan GIS](./Panduan-GIS.md)** | Penyiapan batas wilayah, center point, dan GPX Pipeline. |
| **[Dokumentasi Penggunaan](./Dokumentasi-Penggunaan.md)** | Panduan fitur dashboard, penagihan, dan manajemen user. |
| **[Panduan Arsip Digital](./Panduan-Arsip-Digital.md)** | Detail teknis mengenai *Smart Scan* dan *PDF Compression*. |
| **[README Utama](../README.md)** | Gambaran umum proyek dan fitur unggulan. |

---

## Alur Kerja Teknis (Workflows)

### GIS Command Center (v8.0)
Sistem pemetaan memungkinkan manajemen wilayah (RT/RW/Dusun) secara visual:
1. **Interactive Picker**: Memilih pusat koordinat desa langsung dari peta.
2. **GPX Automation**: Mengolah file koordinat wilayah secara massal menjadi peta interaktif bagi publik.
3. **Heatmap Pelunasan**: Visualisasi otomatis tingkat pembayaran pajak tiap wilayah.

### Modul Mutasi SPPT & SPOP (v7.1)
Sistem mutasi menggunakan alur 3-langkah (Steper):
1. **Identifikasi Data Lama**: Penarikan data *real-time* dari database utama berdasarkan NOP.
2. **Input Data Baru**: Form input terenkripsi dengan validasi NIK yang ketat dan *anti-XSS*.
3. **Cetak & Tipografi SPOP**: Standarisasi cetak SPOP / SPPT Mutasi dengan rincian tipografi `12px`.

---

## Kontak & Pemeliharaan
Pastikan untuk selalu menjalankan `npm audit` secara berkala dan melakukan `git pull` untuk mendapatkan pembaruan keamanan terbaru.

*Terakhir diperbarui: 5 April 2026*

