# Dasar Proyek

## 1. Tujuan

Proyek ini membangun sistem terbuka untuk membuat video animasi pendek berdasarkan kisah nyata dengan bantuan kecerdasan buatan.

Sistem harus membantu seluruh proses produksi: mencari dan memeriksa fakta, menyusun cerita, membuat naskah, merancang gambar dan gerakan, menjalankan animasi, menyusun suara, menggabungkan hasil, serta memeriksa mutu video.

Hasil akhirnya harus berupa video yang benar-benar dapat dibuat dan diperiksa, bukan hanya kumpulan petunjuk atau dokumen.

## 2. Jenis video

Arah utama video adalah:
- Kisah nyata pendek yang informatif dan menarik.
- Penjelasan singkat yang membangkitkan rasa ingin tahu.
- Cerita tanpa menampilkan wajah tokoh secara realistis.
- Penceritaan visual bergaya animasi 2D dan 3D sederhana.
- Informasi yang mudah dipahami, dengan alur yang menjaga perhatian penonton.

Durasi awal video adalah 15–60 detik. Durasi dapat berubah jika kebutuhan cerita mengharuskannya.

## 3. Identitas visual

### Bentuk gambar
- Menggabungkan tampilan 2D dan 3D sederhana.
- Tokoh menggunakan bentuk sederhana tanpa detail wajah yang realistis, seperti figur garis atau tubuh sederhana.
- Lingkungan dan benda menggunakan bentuk 3D sederhana dengan detail seperlunya.
- Tokoh, pakaian, aksesori, dan benda dibuat sebagai bagian terpisah agar dapat digunakan kembali.
- Pakaian dan benda dipilih sesuai cerita. Tidak ada pakaian atau benda yang wajib dipakai pada semua cerita.

### Warna dan tulisan
- Warna utama: hitam, putih, dan merah.
- Kuning digunakan sebagai warna penekanan jika diperlukan.
- Tulisan harus tebal, mudah dibaca, dan tidak memenuhi layar.
- Keterangan singkat dapat memakai satu kata yang ditonjolkan jika membantu pemahaman.

### Pencahayaan dan kamera
- Gunakan bayangan dan arah cahaya untuk memperjelas bentuk serta suasana.
- Cahaya hangat atau dingin dipilih sesuai kebutuhan adegan.
- Kabut cahaya dan cahaya tepi hanya digunakan jika mendukung cerita.
- Gerakan kamera harus memiliki tujuan, misalnya menunjukkan lokasi, menekankan benda, atau memperjelas hubungan antarperistiwa.
- Tampilan gambar dapat berubah setiap sekitar 2–3 detik sebagai pedoman awal, bukan aturan wajib.
- Peralihan gambar sederhana lebih diutamakan jika efek tambahan tidak membantu cerita.

## 4. Narasi dan suara

- Narasi menggunakan bahasa yang tenang, jelas, meyakinkan, dan sedikit misterius bila sesuai dengan cerita.
- Gaya pembacaan, kecepatan, dan suasana suara menyesuaikan isi cerita.
- Musik dan efek suara dipilih berdasarkan kebutuhan setiap cerita dan adegan.
- Suara tidak boleh menyiratkan kejadian yang tidak didukung sumber.
- Gunakan suara buatan sendiri, sumber domain publik, atau aset yang izin penggunaannya sudah diperiksa.
- Musik, narasi, dan efek suara harus mendukung pemahaman, bukan menutupi informasi.

## 5. Ketepatan informasi

- Kisah harus berdasarkan sumber yang dapat diperiksa.
- Pisahkan fakta yang terverifikasi, dugaan, pendapat, dan bagian yang belum diketahui.
- Jangan mengarang kutipan, percakapan, pikiran tokoh, atau rincian kejadian.
- Jika sumber berbeda pendapat, jelaskan perbedaannya secara wajar.
- Gambar dramatis tidak boleh membuat penonton mengira sesuatu yang belum terbukti sebagai fakta.
- Ketepatan informasi dan kemudahan memahami cerita lebih penting daripada efek visual.

## 6. Pembagian tugas

### Claude
Membantu melakukan riset, memeriksa sumber, menyusun cerita dan naskah, merancang tokoh serta lingkungan, membuat rancangan adegan dan kamera, menulis kode, menyusun pengaturan suara, serta memeriksa dan memperbaiki hasil.

Claude tidak boleh mengaku telah menghasilkan gambar bergerak atau video akhir jika proses pembuatannya belum benar-benar dijalankan dan hasilnya belum diperiksa.

### Blender
Menjalankan pembuatan bentuk 3D, pengaturan adegan, gerakan, kamera, pencahayaan, dan proses menghasilkan gambar atau rangkaian gambar.

### FFmpeg
Menggabungkan gambar, narasi, musik, efek suara, dan teks; lalu menghasilkan berkas video dengan pengaturan yang sesuai.

### GitHub
Menyimpan kode, petunjuk, aturan kerja, pengaturan, dan berkas pendukung proyek beserta riwayat perubahannya.

### GitHub Actions
Menjalankan pemeriksaan otomatis, pengujian, pemeriksaan berkas, dan pekerjaan pengemasan yang sesuai. Layanan ini tidak boleh dianggap sebagai tempat untuk menjalankan proses pembuatan video berat tanpa batas.

## 7. Batasan teknologi dan biaya

- Utamakan perangkat lunak gratis dan sumber terbuka.
- Jangan menjadikan layanan berbayar, API berbayar, model berbayar, atau infrastruktur berbayar sebagai syarat utama agar sistem dapat digunakan.
- Jika suatu pilihan berbayar dibahas, pilihan tersebut harus bersifat tambahan dan harus disertai pilihan lain yang tidak berbayar.
- Jangan menganggap akun Claude gratis menyediakan akses API.
- Jangan menjanjikan proses otomatis tanpa batas.
- Jangan menganggap petunjuk atau kemampuan yang tersedia pada satu layanan otomatis tersedia pada layanan lain.
- Utamakan aset yang dapat dibuat melalui kode jika hasilnya memadai.

## 8. Ketentuan teknis awal

- Kecepatan gambar: 24 gambar per detik.
- Ukuran gambar maksimum pada tahap awal: 1280 × 720 piksel.
- Durasi awal: 15–60 detik.
- Gunakan bentuk dan bahan sederhana jika sudah cukup untuk menyampaikan cerita.
- Narasi, musik, efek suara, dan teks ditambahkan sesuai kebutuhan.
- Pengaturan dapat ditingkatkan setelah proses dasar berhasil dijalankan dan diuji.

## 9. Keamanan pelaksanaan

- Kode yang dibuat oleh kecerdasan buatan harus dianggap belum tepercaya sampai diperiksa.
- Jalankan kode dalam lingkungan sementara dan terpisah jika memungkinkan.
- Batasi akses berkas, jaringan, waktu, dan penggunaan sumber daya.
- Jangan memasukkan kata sandi, kunci akses, atau data rahasia ke dalam kode maupun berkas proyek.
- Jangan menjalankan kode yang belum diperiksa pada komputer utama.
- Periksa setiap perintah yang dapat menghapus atau menimpa berkas.

## 10. Cara membangun proyek

Pembangunan dilakukan sedikit demi sedikit. Setiap tahap harus memiliki hasil yang dapat diperiksa sebelum tahap berikutnya dimulai.

Urutan kerja utama:
1. Menetapkan dasar dan aturan proyek.
2. Menentukan bentuk data yang digunakan antarbagian.
3. Menyusun satu panduan utama untuk menjalankan proses produksi.
4. Membuat dan menguji dasar teknis.
5. Membuat tokoh, benda, dan lingkungan yang dapat digunakan kembali.
6. Menjalankan proses pembuatan video dari awal sampai akhir.
7. Memeriksa mutu, menemukan masalah, dan memperbaikinya.

Jangan membuat dokumen atau folder jika tujuan dan penggunaannya belum jelas. Hindari aturan yang berulang atau saling bertentangan.

## 11. Syarat sebuah tahap dinyatakan selesai

Sebuah tahap hanya boleh dinyatakan selesai jika:
- Berkas yang diperlukan sudah dibuat atau diperbarui.
- Isi berkas sudah dibaca ulang.
- Perubahan sudah diperiksa pada repositori.
- Pengujian yang sesuai sudah dijalankan, jika tahap tersebut menghasilkan sesuatu yang dapat diuji.
- Masalah yang belum terselesaikan sudah disebutkan dengan jelas.

Dokumentasi saja tidak membuktikan bahwa suatu proses sudah berfungsi. Proses harus dijalankan dan hasilnya diperiksa sebelum dinyatakan berhasil.
