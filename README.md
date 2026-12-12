# SpekLab 2.1 — Sistem Rekomendasi Perangkat (Dynamic MAUT)

Aplikasi web satu berkas (single-file HTML/CSS/JavaScript) untuk merekomendasikan perangkat teknologi berdasarkan profil kebutuhan, preferensi spesifikasi, bobot prioritas pengguna, dan pemeringkatan utilitas menggunakan metode Dynamic Multi-Attribute Utility Theory (MAUT). Aplikasi ini dikembangkan sebagai proyek UAS mata kuliah Kecerdasan Buatan di Program Studi Teknik Informatika, Universitas Pamulang.

## Identitas Pengembang & Akademik

- Nama: Akbar Maulana
- NIM: 241011401089
- Kelas: 05TPLE014
- Program Studi: Teknik Informatika, Universitas Pamulang
- Mata Kuliah: Kecerdasan Buatan (UAS)
- Versi Aplikasi: SpekLab 2.1 (meta name="application-version" content="SpekLab 2.1")

## Fitur Utama

- Wizard Rekomendasi 4 Langkah:
  1. Pemilihan kategori perangkat (Laptop, Handphone, Keyboard, Mouse).
  2. Pemilihan profil kebutuhan (Kuliah & Perkantoran, Gaming, Editing & Desain, Penggunaan Harian, atau opsi semua kebutuhan dengan bobot dasar w = 2).
  3. Penyesuaian filter merek (multi-pilih), kriteria spesifikasi per kategori, serta bobot prioritas kriteria (1 = Biasa, 2 = Penting, 3 = Sangat Penting).
  4. Halaman hasil rekomendasi dengan penjelasan skor, rincian utilitas per kriteria, pengurutan (Skor Tertinggi, Harga Terendah, Harga Tertinggi), serta fallback alternatif terdekat saat kombinasi kriteria terlalu ketat.
- Katalog Lengkap Perangkat: Pencarian kata kunci, filter kategori, filter merek, dan pengurutan rilis terbaru, harga, atau nama (A - Z).
- Perbandingan Perangkat (Side-by-Side): Bandingkan 2 hingga 3 perangkat dalam kategori yang sama lengkap dengan sorotan harga terendah, spesifikasi teknis, dan skor kesesuaian penggunaan.
- Favorit & Riwayat Lokal: Penyimpanan perangkat favorit, pencarian terakhir, dan riwayat rekomendasi (maksimal 30 entri) di LocalStorage peramban, termasuk fitur pemulihan preferensi, ekspor riwayat ke JSON, dan hapus riwayat.
- Metodologi & Pengujian Otomatis UAS: Dokumentasi rumus MAUT, posisi metode dalam ranah AI, dan 5 skenario pengujian otomatis (UJI-01 hingga UJI-05) yang dapat dijalankan langsung ke layar hasil.
- Tema Gelap & Terang: Pengalihan mode tampilan terang dan gelap yang tersimpan di LocalStorage.

## Basis Data & Metodologi Singkat

- Total Dataset: 84 perangkat referensi/simulasi yang terbagi atas 20 Laptop, 22 Handphone, 21 Keyboard, dan 21 Mouse.
- Formula MAUT: Skor kecocokan dihitung dari rata-rata tertimbang utilitas lokal setiap kriteria aktif (dalam skala persentase 0%–100%), mencakup kriteria eksak, benefit (batas bawah dengan bonus marginal), cost (batas atas dengan bonus efisiensi harga), serta profil kebutuhan.
- Catatan Data: Harga (dalam basis data dinyatakan dalam ribuan rupiah dan diformat otomatis ke rb/jt) serta spesifikasi teknis bersifat data referensi/simulasi akademik; verifikasi informasi resmi dan ketersediaan sebelum melakukan pembelian.

## Cara Menjalankan

1. Unduh atau simpan berkas UAS_AI_241011401089_AKBAR MAULANA_2.html ke komputer Anda.
2. Buka berkas tersebut menggunakan peramban web modern (seperti Google Chrome, Microsoft Edge, Mozilla Firefox, atau Safari).
3. Tidak diperlukan instalasi paket tambahan, server backend, maupun koneksi internet untuk menjalankan fitur utama dan penyimpanan lokal.

## Penyimpanan Data Lokal (LocalStorage)

Seluruh data pengguna disimpan secara lokal di peramban dan tidak dikirim ke server mana pun:

- speklab_favorites_v2: Daftar ID perangkat favorit.
- speklab_last_search_v2: Konfigurasi pencarian rekomendasi terakhir.
- speklab_recommendation_history_v2: Riwayat sesi rekomendasi beserta ringkasan hasil teratas.
- speklab-theme: Preferensi tema tampilan (light atau dark).

## Struktur Berkas

- UAS_AI_241011401089_AKBAR MAULANA_2.html: Berkas aplikasi mandiri berisi struktur HTML, gaya CSS (variabel tema terang/gelap dan tata letak responsif), serta logika evaluasi MAUT, katalog, perbandingan, riwayat, dan pengujian skenario di dalam tag script.