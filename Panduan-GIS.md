# Panduan Pengaturan GIS Desa (v10.0)

Sistem **GIS Command Center v2.0** dirancang untuk memudahkan manajemen pemetaan pajak secara visual dan interaktif. Berikut adalah panduan penyiapan dan penggunaan peta desa.

---

## 1. Menentukan Titik Pusat Peta (Center Point)

Sebelum mengunggah data wilayah, tentukan di mana peta harus dibuka secara default:

1. Buka menu **Pengaturan** > Pilih tab **Manajemen Peta**.
2. Anda akan melihat peta besar dengan marker di tengahnya.
3. **Klik pada lokasi mana pun di peta** untuk memindahkan marker tersebut ke pusat desa Anda.
4. Nilai *Latitude* dan *Longitude* akan terisi secara otomatis di panel pengaturan.
5. Pilih **Default Zoom Level** (direkomendasikan: `15` atau `16`).
6. Klik **Simpan Peraturan Peta**.

---

## 2. Mengunggah Data Wilayah (GPX Pipeline)

Aplikasi mendukung pengunggahan massal file GPX (dari Google Earth, GPS, dll.) untuk membentuk batas-batas wilayah.

### Aturan Penamaan File (Auto-Metadata)
Sistem secara otomatis mendeteksi Dusun, RT, dan RW dari nama file GPX. Gunakan format berikut:
- `DUSUN-RT-RW.gpx` (Contoh: `DUSUN_KRAJAN-01-02.gpx`)
- `DUSUN-RW.gpx` (Contoh: `KRAJAN-02.gpx`)
- `DUSUN.gpx` (Contoh: `DUSUN_TENGAH.gpx`)

### Cara Upload:
1. Di tab **Manajemen Peta**, cari kotak **Upload Data Batas Wilayah**.
2. Klik tombol **Pilih File GPX** (Anda bisa memilih banyak file sekaligus).
3. Klik **Mulai Unggah**.
4. Sistem akan melakukan konversi otomatis dari format `LineString` menjadi `Polygon` area wilayah dan menyimpannya ke database geospatial internal.

---

## 3. Visualisasi & Heatmap (Public Portal)

Warga dan Admin dapat memantau status pembayaran secara visual melalui gradasi warna:

- **Warna Hijau (>= 90%)**: Pelunasan Sangat Baik.
- **Warna Kuning (>= 50%)**: Pelunasan Sedang.
- **Warna Merah (< 25%)**: Pelunasan Perlu Perhatian.

### Kontrol Layer:
Pengguna dapat mengaktifkan/menonaktifkan layer tertentu untuk fokus pada area spesifik:
- **Toggle RT/RW/Dusun**: Menampilkan batas wilayah masing-masing level.
- **Toggle Satelit**: Mengubah peta dasar menjadi citra satelit (World Imagery) untuk akurasi lokasi fisik bangunan.

---

## 4. Pencarian WP Belum Lunas di Peta

Fitur ini membantu Admin atau Petugas mencari penunggak pajak langsung dari peta:
1. Klik pada salah satu wilayah di peta.
2. Jendela *Tooltip* atau *Popup* akan muncul berisi statistik wilayah tersebut.
3. Klik tombol **Detail WP Belum Bayar**.
4. Muncul dialog berisi daftar nama dan NOP yang belum melunasi.
5. Gunakan fitur **Search** di dalam dialog (Min. 3 Karakter) untuk mencari individu spesifik dalam wilayah tersebut secara cepat.

---

## 5. Proteksi NOP pada GIS Publik vs Admin (BARU v10.0)

### Peta GIS Publik (Tanpa Login)
- **NOP Tersensor**: Semua NOP pada popup detail WP di peta publik disensor menjadi format `35.17.XXX.XXX-XXXX.X`.
- **Aksi Dilindungi PIN**: Tombol "Bayar Online" dan "Cek Bapenda" memerlukan verifikasi PIN NOP 4-digit sebelum mengirim data ke portal Bapenda.
- **Rate Limiting**: Maksimal 5 percobaan PIN salah per 15 menit per IP.

### Peta GIS Admin (Dengan Login)
- **NOP Transparan**: Admin melihat NOP lengkap tanpa sensor di peta dashboard `/peta`.
- **Akses Langsung**: Admin dapat menyalin data, mengedit layer, dan mengelola wilayah tanpa hambatan PIN.

---

## 6. Keamanan & Performa GIS

- **Admin API Guard**: Penambahan/penghapusan data geografis hanya dapat dilakukan dengan sesi Admin.
- **XSS Protection**: Seluruh metadata wilayah (nama Dusun/RT/RW) yang muncul di tooltip disanitasi secara ketat untuk mencegah serangan injeksi.
- **Dynamic Portaling**: Dialog peta dirancang agar tetap tampil sempurna meskipun pengguna sedang menggunakan mode layar penuh (Fullscreen).

---
*Terakhir diperbarui: 23 Mei 2026 (v10.0)*
