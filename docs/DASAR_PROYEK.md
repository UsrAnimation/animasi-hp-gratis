# Dasar Proyek

## 1. Tujuan

Proyek ini membangun sistem terbuka untuk membuat video animasi pendek berdasarkan kisah nyata dengan bantuan kecerdasan buatan.

Sistem harus membantu seluruh proses produksi: mencari dan memeriksa fakta, menyusun cerita, membuat naskah, merancang gambar dan gerakan, menyiapkan adegan, menjalankan animasi, menyusun suara, menggabungkan hasil, serta memeriksa mutu video.

Hasil akhirnya harus berupa video yang benar-benar dapat dibuat dan diperiksa, bukan hanya kumpulan petunjuk atau dokumen.

## 2. Jenis video dan sasaran

Arah utama video adalah:
- Kisah nyata pendek yang informatif dan menarik.
- Penjelasan singkat yang membangkitkan rasa ingin tahu.
- Penceritaan mikro yang membuat penonton ingin mengetahui kelanjutan kisah.
- Video tanpa wajah tokoh yang ditampilkan secara realistis.
- Animasi dengan perpaduan gambar 2D dan ruang 3D.
- Informasi yang mudah dipahami, akurat, dan disampaikan dengan alur yang menjaga perhatian penonton.

Durasi awal video adalah 15–60 detik. Durasi dapat berubah jika kebutuhan cerita mengharuskannya.

Sasaran retensi penonton adalah 90–100% sebagai target optimasi, bukan jaminan. Naskah, gambar, suara, dan tempo harus terus diperbaiki berdasarkan hasil pengujian nyata. Jangan mengorbankan ketepatan informasi hanya demi mempertahankan perhatian.

## 3. Identitas visual

Identitas visual harus konsisten dari satu video ke video lain, tetapi tetap dapat menyesuaikan kebutuhan cerita. Gaya utama adalah perpaduan 2D dan 3D bergaya 2.5D: gambar 2D yang ditempatkan dan digerakkan di dalam ruang 3D, dengan tampilan minimalis, kontras kuat, dan bentuk yang mudah dikenali.

### Bentuk tokoh, lingkungan, dan benda
- Tokoh bergaya tanpa wajah realistis, terutama figur garis sederhana (stick figure) atau tubuh sederhana menyerupai kacang (bean-body).
- Bentuk tokoh sederhana, ekspresif melalui pose dan gerakan, bukan detail wajah.
- Lingkungan dan benda menggunakan bentuk 3D sederhana bergaya poligon rendah (low-poly), dengan detail seperlunya.
- Perpaduan gambar 2D di dalam lingkungan 3D harus terlihat menyatu dan mudah dibaca.
- Tokoh dasar, pakaian, aksesori, dan benda dibuat modular atau terpisah agar dapat dipadukan dan digunakan kembali.
- Pakaian, aksesori, dan benda dipilih sesuai cerita. Tidak ada kostum atau benda yang wajib dipakai pada semua cerita.
- Bentuk dan gerakan harus membantu penonton memahami peristiwa, bukan sekadar menjadi hiasan.

### Warna dan tulisan
- Warna utama: hitam, putih, dan merah.
- Kuning digunakan sebagai warna penekanan jika diperlukan.
- Gunakan kontras yang kuat agar tokoh, benda, dan tulisan mudah terlihat.
- Tulisan harus tebal, jelas, dan mudah dibaca tanpa memenuhi layar.
- Keterangan singkat dapat menggunakan satu kata tebal sebagai penekanan visual ketika membantu pemahaman atau memperkuat momen penting.
- Tata letak tulisan harus konsisten dan tidak menutupi informasi visual utama.

### Pencahayaan dan kamera
- Gunakan bayangan terarah untuk memperjelas bentuk, kedalaman, dan suasana.
- Cahaya hangat atau dingin dipilih sesuai kebutuhan adegan.
- Cahaya tepi dan kabut cahaya digunakan secara selektif, hanya jika mendukung cerita.
- Gerakan kamera harus memiliki tujuan, misalnya menunjukkan lokasi, menekankan benda, atau memperjelas hubungan antarperistiwa.
- Perubahan gambar atau sudut pandang setiap sekitar 2–3 detik dapat digunakan sebagai pedoman awal, bukan aturan wajib.
- Potongan langsung dan peralihan sederhana boleh digunakan jika paling jelas untuk cerita.
- Hindari gerakan kamera, efek, dan perubahan gambar yang tidak menambah informasi atau suasana.

## 4. Narasi dan suara

- Narasi menggunakan bahasa yang tenang, jelas, meyakinkan, dan sedikit misterius bila sesuai dengan cerita.
- Gaya pembacaan, kecepatan, tekanan kata, dan suasana suara menyesuaikan isi cerita.
- Musik dan efek suara dipilih berdasarkan kebutuhan setiap cerita dan adegan; tidak ada daftar efek atau pola suara yang wajib digunakan pada semua video.
- Suara tidak boleh menyiratkan kejadian yang tidak didukung sumber.
- Gunakan suara buatan sendiri, sumber domain publik, atau aset yang izin penggunaannya sudah diperiksa.
- Musik, narasi, dan efek suara harus mendukung pemahaman, bukan menutupi informasi.

## 5. Ketepatan informasi

- Kisah harus berdasarkan sumber yang dapat diperiksa.
- Pisahkan fakta yang terverifikasi, dugaan, pendapat, dan bagian yang belum diketahui.
- Jangan mengarang kutipan, percakapan, pikiran tokoh, atau rincian kejadian.
- Jika sumber berbeda pendapat, jelaskan perbedaannya secara wajar.
- Gambar dramatis tidak boleh membuat penonton mengira sesuatu yang belum terbukti sebagai fakta.
- Ketepatan informasi dan kemudahan memahami cerita lebih penting daripada efek visual atau kejutan.

## 6. Pembagian tugas

### Claude
Membantu melakukan riset, memeriksa sumber, menyusun cerita dan naskah, merancang tokoh serta lingkungan, membuat rancangan adegan dan kamera, menulis kode, menyiapkan pengaturan suara, serta memeriksa dan memperbaiki hasil.

Claude tidak boleh mengaku telah menghasilkan gambar bergerak atau video akhir jika proses pembuatannya belum benar-benar dijalankan dan hasilnya belum diperiksa.

### Blender
Menjalankan pembuatan bentuk 3D, pengaturan tokoh dan benda, penyusunan adegan, gerakan, kamera, serta pencahayaan. Blender digunakan untuk menjalankan animasi dan menghasilkan gambar atau rangkaian gambar dari adegan.

### FFmpeg
Menggabungkan hasil gambar atau animasi dengan narasi, musik, efek suara, dan teks; mengatur ukuran serta kecepatan gambar; lalu menyusun dan mengodekan berkas video akhir.

### GitHub
Menyimpan kode, petunjuk, aturan kerja, pengaturan, dan berkas pendukung proyek beserta riwayat perubahannya.

### GitHub Actions
Menjalankan pemeriksaan otomatis, pengujian, pemeriksaan berkas, dan pekerjaan pengemasan yang sesuai. Layanan ini tidak boleh dianggap sebagai tempat untuk menjalankan proses pembuatan video berat tanpa batas.

## 7. Batasan teknologi dan biaya

- Utamakan perangkat lunak gratis dan sumber terbuka.
- Jangan menjadikan layanan berbayar, antarmuka pemrograman berbayar (API), model berbayar, atau infrastruktur berbayar sebagai syarat utama agar sistem dapat digunakan.
- Jika suatu pilihan berbayar dibahas, pilihan tersebut harus bersifat tambahan dan harus disertai pilihan lain yang tidak berbayar.
- Jangan menganggap akun Claude gratis menyediakan akses API.
- Jangan menjanjikan proses otomatis tanpa batas.
- Jangan menganggap petunjuk atau kemampuan yang tersedia pada satu layanan otomatis tersedia pada layanan lain, termasuk Claude.ai, API Claude, dan Claude Code.
- Utamakan aset yang dapat dibuat melalui kode jika hasilnya memadai.
- Jika kemampuan gratis memiliki batas, jelaskan batas tersebut dan siapkan cara kerja alternatif yang realistis.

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
2. Menentukan bentuk data dan aturan pertukaran informasi antarbagian.
3. Menyusun satu panduan utama untuk mengatur proses produksi.
4. Membuat dan menguji dasar teknis.
5. Membuat tokoh, benda, dan lingkungan yang dapat digunakan kembali.
6. Menjalankan proses pembuatan video dari awal sampai akhir.
7. Memeriksa mutu, menemukan masalah, dan memperbaikinya.

Jangan membuat dokumen atau folder jika tujuan dan penggunaannya belum jelas. Hindari aturan yang berulang atau saling bertentangan. Setiap bagian harus mempunyai tugas dan hasil yang jelas.

## 11. Syarat sebuah tahap dinyatakan selesai

Sebuah tahap hanya boleh dinyatakan selesai jika:
- Berkas yang diperlukan sudah dibuat atau diperbarui.
- Isi berkas sudah dibaca ulang.
- Perubahan sudah diperiksa pada repositori.
- Pengujian yang sesuai sudah dijalankan, jika tahap tersebut menghasilkan sesuatu yang dapat diuji.
- Masalah yang belum terselesaikan sudah disebutkan dengan jelas.

Dokumentasi saja tidak membuktikan bahwa suatu proses sudah berfungsi. Proses harus dijalankan dan hasilnya diperiksa sebelum dinyatakan berhasil.
