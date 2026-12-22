# RentalGuard — Watermark KTP & Generator Nota Sewa

Aplikasi web *single-file* (HTML/CSS/JS) berbasis browser untuk pemilik usaha rental (motor/mobil, kamera, alat camping, dan lainnya). Seluruh proses pengolahan gambar dan pembuatan PDF berjalan **100% lokal di browser** tanpa server dan tanpa mengunggah foto KTP ke internet.

🔗 **Live Demo:** https://restagan.github.io/rentalguard/

## Fitur Utama (v2)
- **Privasi Lokal & CSP:** Foto KTP hanya diproses di memori sesi aktif (tidak disimpan ke `localStorage` dan tidak dikirim ke server), dilengkapi aturan *Content Security Policy* (CSP).
- **Profil Usaha Tersimpan:** Simpan nama usaha, alamat, nomor WhatsApp, logo (auto-resize), serta teks syarat & denda default di `localStorage`. Mendukung konfigurasi `BRAND_CONFIG` dan `lockBranding` untuk kebutuhan *custom branding*.
- **Pengolahan Foto KTP:**
  - *Crop* interaktif (rasio KTP `1.58:1` atau bebas) dan putar 90°.
  - *Watermark* diagonal real-time (pengatur *opacity*, ukuran teks, rotasi, warna, kerapatan, dan stempel tanggal).
  - Sensor manual berbentuk kotak solid untuk menutupi area sensitif.
- **Form Nota & Kondisi Unit:** Template kategori (*Motor/Mobil*, *Kamera/Lensa*, *Alat Camping*, *Custom*), checklist dinamis, aturan toleransi keterlambatan & catatan *overtime*, serta lampiran maksimal 4 foto kondisi awal unit.
- **Tanda Tangan & Export:** Dua kanvas tanda tangan sentuh/mouse (`Penyewa` & `Pemilik`), export kontrak/nota **PDF A4** (via jsPDF), dan tombol **Salin Rekap WhatsApp**.

## Catatan Pemakaian
- Membutuhkan koneksi internet saat halaman dibuka untuk memuat CDN Tailwind CSS dan jsPDF.
- Diperuntukkan bagi browser modern (Chrome 111+ / Safari 16.4+).
- Pada Safari iPhone, peringatan sebelum menutup/reload tab mungkin tidak muncul—pastikan PDF sudah diunduh sebelum berpindah aplikasi atau menutup tab.
- Teks syarat dan nominal denda bawaan hanya contoh; sesuaikan kembali di tab **Profil Usaha** sebelum digunakan ke penyewa.

## Teknologi
- HTML5 Canvas API (crop, rotasi, watermark, sensor, kompresi gambar, dan tanda tangan)
- Tailwind CSS (CDN) & jsPDF (CDN)
- Vanilla JavaScript & `localStorage` (khusus Profil Usaha)
