# Panduan Utama Produksi

## 1. Fungsi panduan

Panduan ini mengatur urutan kerja untuk menghasilkan satu video animasi pendek berdasarkan kisah nyata. Panduan ini menjadi acuan bersama bagi semua bagian proyek.

Dokumen ini tidak menggantikan:
- `docs/DASAR_PROYEK.md`, yang menetapkan tujuan dan identitas proyek.
- `docs/KONTRAK_DATA.md`, yang menjelaskan susunan data produksi.
- `schemas/kontrak_produksi.schema.json`, yang menetapkan aturan susunan data untuk pemeriksaan komputer.

Jika ada perbedaan aturan, ketentuan ketepatan fakta dan keamanan pada dasar proyek harus diutamakan. Perubahan aturan harus dicatat dan diselaraskan pada dokumen serta skema yang terkait.

## 2. Prinsip pelaksanaan

1. Kerjakan satu video sebagai satu pekerjaan produksi yang dapat dilacak.
2. Selesaikan dan periksa satu tahap sebelum melanjutkan ke tahap berikutnya.
3. Gunakan kontrak data produksi sebagai penghubung antarbagian.
4. Jangan mengarang fakta, sumber, kutipan, percakapan, pikiran, atau rincian kejadian.
5. Jangan membuat gambar atau suara yang memberi kesan seolah-olah rekonstruksi adalah rekaman asli.
6. Gunakan aset gratis atau sumber terbuka sebagai pilihan utama. Periksa izin penggunaan setiap aset dari luar.
7. Jangan menganggap Claude dapat menjalankan Blender, FFmpeg, atau layanan lain jika alat tersebut tidak tersedia pada lingkungan kerja.
8. Jangan menyatakan video selesai sebelum berkas benar-benar dibuat, dapat dibuka, dan lolos pemeriksaan.
9. Catat kegagalan dan keterbatasan. Jangan menutupinya dengan hasil yang belum diuji.
10. Hindari membuat berkas, aturan, atau tahapan tambahan yang tidak memiliki kegunaan jelas.

## 3. Peran setiap alat

### Claude
Mengatur pekerjaan, melakukan riset dan pemeriksaan sumber, menyusun cerita dan narasi, merancang adegan, menyiapkan data produksi, menulis atau meninjau kode, serta menganalisis hasil pemeriksaan.

Claude hanya boleh menjalankan tindakan yang benar-benar didukung oleh lingkungan yang sedang digunakan. Jika tidak dapat menjalankan suatu alat, Claude harus menyiapkan petunjuk atau berkas yang diperlukan dan menyebutkan bahwa pelaksanaan belum dilakukan.

### Blender
Membaca rancangan adegan yang telah disiapkan, membuat atau memuat tokoh dan benda, menyusun lingkungan, mengatur kamera serta pencahayaan, menjalankan gerakan, dan menghasilkan gambar atau rangkaian gambar.

### FFmpeg
Menggabungkan hasil gambar dengan narasi dan suara, menata waktu, mengatur ukuran serta kecepatan gambar, dan menghasilkan berkas video akhir.

### GitHub
Menyimpan kode, dokumen, skema data, pengaturan, aset yang boleh dibagikan, dan riwayat perubahan.

### GitHub Actions
Menjalankan pemeriksaan otomatis dan pengujian yang ringan serta sesuai. Jangan menjadikan layanan ini sebagai tempat render video berat atau sebagai sumber daya tanpa batas.

## 4. Urutan produksi

### Tahap 1 — Menentukan topik

**Pekerjaan**
- Tentukan satu peristiwa atau kisah nyata yang dapat dijelaskan dalam video pendek.
- Rumuskan pertanyaan utama yang ingin dijawab.
- Tentukan batas pembahasan agar cerita tidak melebar.
- Periksa apakah topik layak diceritakan secara akurat dalam durasi yang tersedia.

**Hasil**
- Topik kerja.
- Pertanyaan utama.
- Batas pembahasan.
- Alasan singkat pemilihan topik.

**Syarat lanjut**
- Topik memiliki bahan rujukan yang dapat diperiksa.
- Tidak bergantung pada klaim sensasional yang belum terbukti.

### Tahap 2 — Riset dan pemeriksaan fakta

**Pekerjaan**
- Cari sumber primer jika tersedia, lalu lengkapi dengan sumber tepercaya lainnya.
- Catat judul, penerbit, alamat rujukan, dan tanggal akses jika tersedia.
- Pisahkan fakta terverifikasi, klaim yang diperselisihkan, dugaan, dan hal yang belum diketahui.
- Periksa nama, tempat, tanggal, urutan peristiwa, angka, serta konteks penting.
- Catat perbedaan antar sumber dan jangan memilih satu versi tanpa alasan.

**Hasil**
- Daftar sumber.
- Ringkasan fakta yang sudah diperiksa.
- Daftar hal yang belum pasti atau tidak boleh dinyatakan sebagai fakta.

**Syarat lanjut**
- Setiap klaim utama memiliki dukungan sumber yang memadai.
- Bagian yang belum pasti ditandai dan tidak disajikan sebagai kepastian.

### Tahap 3 — Menyusun cerita dan narasi

**Pekerjaan**
- Susun pembuka yang membangkitkan rasa ingin tahu tanpa menyesatkan.
- Sampaikan konteks minimum agar penonton memahami peristiwa.
- Susun perkembangan cerita secara runtut.
- Akhiri dengan jawaban, dampak, atau hal penting yang benar-benar didukung fakta.
- Sesuaikan panjang narasi dengan durasi dan kecepatan pembacaan yang wajar.
- Hubungkan klaim penting dengan identitas sumber.

**Hasil**
- Naskah narasi lengkap.
- Pembagian narasi berdasarkan bagian waktu.
- Hubungan antara klaim dan sumber.

**Syarat lanjut**
- Tidak ada klaim penting tanpa dukungan.
- Narasi dapat dipahami saat didengar tanpa harus membaca keterangan layar.
- Tidak ada dialog atau pikiran tokoh yang dikarang seolah-olah nyata.

### Tahap 4 — Perancangan visual dan adegan

**Pekerjaan**
- Pecah narasi menjadi adegan yang masing-masing memiliki tujuan informasi.
- Tentukan tokoh, benda, lingkungan, tindakan, dan suasana yang diperlukan.
- Tentukan apakah adegan memakai gambar 2D, ruang 3D, atau perpaduan 2.5D.
- Rancang kamera dan pencahayaan sesuai kebutuhan adegan.
- Tentukan teks layar hanya jika membantu pemahaman atau penekanan.
- Pastikan rekonstruksi visual tidak dianggap sebagai dokumentasi asli.
- Gunakan aset modular yang sudah ada jika sesuai; buat aset baru hanya jika diperlukan.

**Hasil**
- Daftar adegan berurutan.
- Rancangan visual setiap adegan.
- Kebutuhan tokoh, benda, lingkungan, kamera, dan gerakan.
- Rencana teks layar.

**Syarat lanjut**
- Setiap adegan memiliki tujuan yang jelas dan berhubungan dengan narasi.
- Tidak ada visual yang bertentangan dengan fakta.
- Semua kebutuhan adegan dapat dibuat dengan alat dan sumber daya yang tersedia.

### Tahap 5 — Menyiapkan data produksi

**Pekerjaan**
- Gabungkan hasil riset, narasi, adegan, audio, dan rencana keluaran ke dalam satu berkas data produksi.
- Gunakan susunan pada `docs/KONTRAK_DATA.md`.
- Periksa berkas menggunakan `schemas/kontrak_produksi.schema.json`.
- Periksa juga hubungan antarbagian, identitas, dan hitungan waktu karena tidak semuanya dapat diperiksa oleh skema saja.

**Hasil**
- Satu berkas data produksi yang lengkap dan dapat dibaca mesin.

**Syarat lanjut**
- Berkas dapat dibaca sebagai JSON.
- Kolom wajib dan jenis nilainya sesuai.
- Identitas adegan, narasi, dan sumber saling terhubung dengan benar.
- Waktu dan durasi tidak saling bertentangan.

### Tahap 6 — Membuat animasi di Blender

**Pekerjaan**
- Siapkan adegan, tokoh, benda, kamera, dan pencahayaan sesuai data produksi.
- Gunakan bentuk sederhana selama sudah cukup untuk menyampaikan cerita.
- Jalankan gerakan dan kamera sesuai rancangan.
- Hasilkan gambar atau rangkaian gambar pada pengaturan awal proyek.
- Simpan berkas kerja dan hasil sementara di lokasi yang terpisah dan jelas.

**Hasil**
- Berkas adegan Blender.
- Hasil gambar atau rangkaian gambar.
- Catatan kegagalan atau bagian yang belum sesuai.

**Syarat lanjut**
- Adegan dapat dibuka dan dirender.
- Urutan, bentuk, gerakan, dan kamera sesuai rancangan.
- Tidak ada gambar yang hilang atau rusak.
- Hasil visual tidak menyampaikan fakta yang tidak didukung.

### Tahap 7 — Menyiapkan dan mengolah suara

**Pekerjaan**
- Siapkan narasi dengan pengucapan yang jelas.
- Tambahkan musik dan efek suara hanya jika mendukung cerita.
- Pastikan hak penggunaan setiap berkas suara sudah diperiksa.
- Atur tingkat suara dan waktu agar narasi tetap terdengar jelas.
- Jangan menambahkan efek suara yang menyiratkan peristiwa yang tidak diketahui.

**Hasil**
- Berkas narasi.
- Berkas musik dan efek suara yang digunakan.
- Catatan sumber dan izin penggunaan aset suara.

**Syarat lanjut**
- Semua berkas suara dapat dibuka.
- Narasi jelas dan tidak tertutup musik.
- Waktu suara sesuai dengan adegan.

### Tahap 8 — Menggabungkan video dengan FFmpeg

**Pekerjaan**
- Gabungkan gambar atau rangkaian gambar dengan suara.
- Terapkan ukuran, kecepatan gambar, dan format keluaran yang ditetapkan.
- Tambahkan teks layar jika sudah disiapkan dan diperlukan.
- Simpan video hasil pada lokasi keluaran yang ditentukan.
- Catat perintah dan pengaturan penting agar proses dapat diulang.

**Hasil**
- Berkas video akhir sementara.
- Catatan pengaturan penggabungan.

**Syarat lanjut**
- Berkas video terbentuk.
- Video dapat dibuka dan diputar.
- Gambar, suara, dan durasi tersusun dengan benar.

### Tahap 9 — Pemeriksaan mutu dan perbaikan

**Pekerjaan**
- Tonton video dari awal sampai akhir.
- Periksa kesesuaian fakta, urutan cerita, keterbacaan teks, gerakan, kamera, dan kesinambungan adegan.
- Dengarkan seluruh suara untuk menemukan gangguan, ketidakseimbangan, atau bagian yang terpotong.
- Periksa ukuran, kecepatan gambar, durasi, dan keterbukaan berkas.
- Catat masalah, perbaiki sumber masalah, lalu hasilkan ulang bagian yang terdampak.
- Ulangi pemeriksaan setelah perbaikan.

**Hasil**
- Daftar hasil pemeriksaan.
- Catatan masalah dan perbaikan.
- Berkas video yang sudah diperiksa.

**Syarat selesai**
- Video dapat diputar dari awal sampai akhir.
- Tidak ada kesalahan fakta yang diketahui dan belum ditangani.
- Gambar dan suara berfungsi serta tersusun benar.
- Ukuran, kecepatan gambar, dan format sesuai ketentuan pekerjaan.
- Semua aset yang digunakan memiliki dasar izin yang jelas.
- Hasil dan keterbatasan yang masih ada dicatat.

## 5. Alur jika terjadi kegagalan

- Jika sumber fakta tidak memadai, kembali ke tahap riset atau batasi cerita.
- Jika narasi terlalu panjang atau tidak jelas, perbaiki naskah sebelum merancang ulang adegan.
- Jika adegan tidak dapat dibuat, sederhanakan visual tanpa mengubah makna fakta.
- Jika Blender gagal, periksa data adegan dan berkas yang dibutuhkan sebelum mengulang proses.
- Jika suara bermasalah, perbaiki berkas atau pengaturan suara sebelum penggabungan ulang.
- Jika FFmpeg gagal, periksa berkas masukan, jalur berkas, dan pengaturan penggabungan.
- Jika pemeriksaan akhir menemukan kesalahan, kembalikan pekerjaan ke tahap asal masalah. Jangan hanya menutupi gejalanya.

Setiap kegagalan harus menghasilkan catatan singkat berisi tahap, masalah, penyebab yang diketahui, dan tindakan berikutnya.

## 6. Pengelolaan berkas

Gunakan susunan berikut sebagai arah penempatan berkas ketika bagian teknis mulai dibuat:

- `docs/` untuk dokumen panduan proyek.
- `schemas/` untuk aturan pemeriksaan susunan data.
- `projects/` untuk data produksi setiap video.
- `assets/` untuk aset bersama yang dapat digunakan kembali.
- `src/` untuk kode program.
- `tests/` untuk pengujian.
- `outputs/` untuk hasil video.

Folder yang belum digunakan tidak perlu dibuat sekarang. Buat hanya ketika sudah ada berkas nyata yang membutuhkannya.

Jangan menyimpan kata sandi, kunci akses, berkas pribadi, atau aset yang tidak memiliki izin penggunaan ke repositori.

## 7. Keamanan saat menjalankan kode

- Tinjau kode sebelum dijalankan.
- Utamakan lingkungan sementara dan terpisah.
- Batasi akses kode ke berkas, jaringan, waktu, dan sumber daya.
- Gunakan salinan kerja untuk pengujian yang berisiko.
- Jangan menjalankan perintah penghapusan atau penimpaan tanpa memeriksa sasaran dan dampaknya.
- Jangan menaruh rahasia pada berkas yang disimpan di GitHub.
- Jika lingkungan aman tidak tersedia, hentikan pelaksanaan yang berisiko dan jelaskan alasannya.

## 8. Catatan setiap produksi

Untuk setiap video, catat sekurang-kurangnya:
- Identitas proyek dan judul.
- Versi kontrak data.
- Status setiap tahap.
- Lokasi berkas masukan dan keluaran.
- Sumber fakta dan aset.
- Pengaturan penting pembuatan gambar dan penggabungan video.
- Hasil pemeriksaan akhir.
- Masalah yang belum terselesaikan.

Catatan harus cukup untuk mengetahui apa yang telah dilakukan dan mengulang proses tanpa menebak-nebak.

## 9. Batas kemampuan dan pernyataan hasil

- Petunjuk, naskah, data, dan kode bukanlah video jadi.
- Render Blender harus benar-benar dijalankan sebelum menyatakan gambar animasi telah dihasilkan.
- Penggabungan FFmpeg harus benar-benar dijalankan sebelum menyatakan video akhir telah dibuat.
- Berkas keluaran harus diperiksa sebelum dinyatakan berhasil.
- Jika sebagian pekerjaan masih manual, sebutkan bagian yang memerlukan tindakan manusia.
- Jangan menjanjikan otomatisasi, kecepatan, atau hasil yang belum diuji.
