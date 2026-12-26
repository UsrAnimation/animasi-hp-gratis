# Kontrak Data Produksi

## 1. Tujuan

Berkas data produksi menjadi penghubung antarbagian sistem. Riset, penulisan naskah, perancangan adegan, pembuatan animasi, pengolahan suara, dan pemeriksaan akhir harus membaca serta menghasilkan data dengan susunan yang sama.

Berkas ini menjelaskan arti setiap bagian. Aturan mesin yang memeriksa susunannya disimpan di `schemas/kontrak_produksi.schema.json`.

## 2. Aturan utama

- Satu berkas data mewakili satu video.
- Format berkas adalah JSON dengan pengodean UTF-8.
- Nama bagian dan kolom menggunakan Bahasa Indonesia.
- `versi_kontrak` wajib diisi agar perubahan susunan data dapat dilacak.
- Durasi menggunakan detik. Kecepatan gambar menggunakan jumlah gambar per detik.
- Waktu mulai dan durasi adegan dihitung dari awal video.
- Setiap adegan memiliki identitas unik dalam satu video.
- Setiap pernyataan fakta penting harus dapat ditelusuri ke sumber.
- Informasi yang belum diketahui tidak boleh diisi dengan tebakan. Gunakan keterangan yang jelas atau kosong jika kolom memang tidak wajib.
- Bagian yang tidak digunakan tetap ditulis sebagai daftar kosong jika diwajibkan oleh aturan data.
- Jangan menambahkan kolom baru tanpa memperbarui aturan data dan pemeriksaannya.

## 3. Susunan data

| Bagian | Isi |
|---|---|
| `versi_kontrak` | Versi aturan data yang digunakan. |
| `id_proyek` | Identitas unik video. |
| `judul` | Judul kerja video. |
| `bahasa` | Bahasa utama naskah dan narasi. |
| `durasi_detik` | Durasi sasaran video. |
| `fps` | Kecepatan gambar per detik. |
| `resolusi` | Lebar dan tinggi gambar dalam piksel. |
| `ringkasan` | Ringkasan cerita dan pokok informasi. |
| `sumber` | Daftar rujukan untuk memeriksa fakta. |
| `narasi` | Bagian naskah narasi beserta waktu dan rujukannya. |
| `adegan` | Urutan adegan, gambar, kamera, dan gerakan. |
| `audio` | Musik dan efek suara yang digunakan. |
| `keluaran` | Nama dan lokasi berkas hasil yang direncanakan. |

## 4. Hubungan antarbagian

1. Riset mengisi ringkasan dan daftar sumber.
2. Penulisan naskah menyusun narasi berdasarkan fakta yang sudah diperiksa.
3. Perancangan visual membagi cerita menjadi adegan dan menghubungkan adegan dengan bagian narasi.
4. Pembuatan animasi membaca adegan, tokoh, benda, kamera, dan gerakan.
5. Pengolahan suara menempatkan narasi, musik, dan efek suara pada waktu yang sesuai.
6. Penggabungan menyusun gambar dan suara menjadi video.
7. Pemeriksaan akhir memastikan durasi, urutan adegan, suara, sumber, dan berkas hasil sesuai.

Setiap bagian hanya boleh mengubah kolom yang menjadi tanggung jawabnya. Bagian lain tidak boleh dihapus atau ditimpa tanpa alasan yang tercatat.

## 5. Aturan adegan dan waktu

- `id` adegan harus unik, misalnya `adegan_001`.
- `mulai_detik` menunjukkan waktu adegan dimulai dari awal video.
- `durasi_detik` menunjukkan lama adegan tampil.
- Adegan disusun berdasarkan urutan waktu.
- Waktu mulai adegan berikutnya harus sesuai dengan akhir adegan sebelumnya, kecuali ada jeda yang memang direncanakan.
- Jumlah durasi seluruh adegan harus sama dengan durasi video sasaran, dengan toleransi hanya jika ditetapkan secara jelas.
- Narasi dapat dibagi menjadi beberapa bagian dan dihubungkan ke adegan melalui `id_adegan`.
- Kamera dan gerakan harus dijelaskan secara cukup agar dapat dibuat, tetapi tidak perlu memaksakan gerakan jika adegan diam lebih tepat.

## 6. Aturan sumber dan ketepatan fakta

Setiap sumber memiliki identitas, judul, penerbit atau pemilik, alamat rujukan jika tersedia, dan tanggal akses. Pernyataan dalam narasi atau ringkasan dapat mencantumkan daftar `id_sumber` yang mendukungnya.

Sumber yang tidak memiliki alamat daring tetap boleh dicatat dengan keterangan identitas yang dapat diperiksa. Jangan membuat alamat, tanggal, kutipan, atau rincian sumber yang tidak diketahui.

## 7. Contoh data ringkas

Contoh berikut hanya menunjukkan bentuk data. Isinya bukan kisah nyata dan bukan sumber fakta yang dapat digunakan untuk produksi.

```json
{
  "versi_kontrak": "1.0.0",
  "id_proyek": "contoh_video_001",
  "judul": "Contoh Judul",
  "bahasa": "id",
  "durasi_detik": 15,
  "fps": 24,
  "resolusi": {
    "lebar": 1280,
    "tinggi": 720
  },
  "ringkasan": "Contoh ringkasan untuk menguji susunan data.",
  "sumber": [],
  "narasi": [
    {
      "id": "narasi_001",
      "mulai_detik": 0,
      "durasi_detik": 5,
      "teks": "Ini hanya contoh kalimat.",
      "id_adegan": "adegan_001",
      "id_sumber": []
    }
  ],
  "adegan": [
    {
      "id": "adegan_001",
      "mulai_detik": 0,
      "durasi_detik": 15,
      "deskripsi_visual": "Contoh bentuk dan susunan gambar.",
      "kamera": "Kamera diam.",
      "gerakan": "Tidak ada gerakan.",
      "tokoh": [],
      "benda": []
    }
  ],
  "audio": {
    "musik": [],
    "efek_suara": []
  },
  "keluaran": {
    "nama_berkas": "contoh_video.mp4",
    "format": "mp4"
  }
}
```

## 8. Pemeriksaan yang harus dilakukan

Pemeriksa data harus memastikan:
- JSON dapat dibaca.
- Semua kolom wajib tersedia dan memiliki jenis nilai yang benar.
- Versi kontrak dikenali.
- Identitas adegan dan narasi tidak berulang.
- Setiap `id_adegan` yang digunakan narasi benar-benar ada.
- Setiap `id_sumber` yang digunakan benar-benar ada.
- Waktu mulai dan durasi tidak bernilai negatif.
- Adegan tersusun sesuai waktu dan tidak memiliki benturan yang tidak direncanakan.
- Total durasi adegan sesuai dengan durasi video.
- Berkas keluaran memiliki nama dan format yang didukung.

Pemeriksaan susunan JSON dapat dilakukan dengan aturan skema. Pemeriksaan hubungan antarbagian dan hitungan waktu memerlukan pemeriksaan tambahan dalam kode.

## 9. Perubahan versi

- Perubahan yang tidak mengubah arti atau kewajiban kolom dapat menaikkan angka versi terakhir.
- Penambahan kolom opsional dapat menaikkan angka versi tengah.
- Perubahan yang membuat data lama tidak lagi sesuai harus menaikkan angka versi utama.
- Setiap perubahan harus memperbarui dokumen ini, berkas skema, contoh data, dan pengujian yang terkait.
- Jangan menghapus dukungan versi lama sebelum cara pemindahan data ditetapkan.
