# Review Paper dan GitHub: Klasifikasi Foto Berdasarkan Deskripsi Teks Menggunakan CLIP

**Nama:** Adhitya Hadi Saputra  
**NPM:** 1052600001  
**Mata kuliah:** Implementasi AI – Pertemuan 11

> **Status draf:** isi kajian sudah disusun untuk dipelajari dan disesuaikan dengan pemahaman penulis. Bagian 8 belum memuat hasil eksekusi dan screenshot percobaan mahasiswa. Lengkapi bagian tersebut sebelum pengumpulan.

## 1. Permasalahan

Koleksi foto yang terus bertambah dapat menyulitkan pengguna saat ingin mencari gambar tertentu. Sebagai contoh, pengelola dokumentasi perlu memisahkan foto makanan, hewan, dan kendaraan. Jika setiap foto diperiksa dan diberi kategori secara manual, pekerjaan yang sama harus diulang untuk banyak gambar.

Permasalahan yang dipilih dalam review ini adalah pemberian kategori pada foto berdasarkan daftar deskripsi teks. Masukannya berupa gambar dan beberapa kandidat kategori; keluarannya adalah kategori yang paling sesuai menurut model. CLIP dipelajari sebagai dasar bantuan pelabelan foto, dengan pengguna tetap memeriksa ketepatan hasilnya. Skenario ini merupakan usulan penerapan untuk tugas, belum merupakan aplikasi yang telah diuji.

**Jenis data utama:** gambar. Deskripsi teks digunakan untuk menyatakan kandidat kategori.

## 2. Referensi

| Unsur | Keterangan |
|---|---|
| Judul paper | Learning Transferable Visual Models From Natural Language Supervision |
| Penulis dan tahun | Alec Radford dan rekan-rekan (2021) |
| Jurnal / konferensi | Proceedings of the 38th International Conference on Machine Learning, PMLR 139, halaman 8748–8763 |
| Link publikasi resmi | [Halaman paper di PMLR](https://proceedings.mlr.press/v139/radford21a.html) |
| DOI versi arXiv | [10.48550/arXiv.2103.00020](https://doi.org/10.48550/arXiv.2103.00020) |
| Repositori GitHub acuan | [openai/CLIP](https://github.com/openai/CLIP) |
| Notebook acuan | [Interacting_with_CLIP.ipynb](https://github.com/openai/CLIP/blob/main/notebooks/Interacting_with_CLIP.ipynb) |

Identitas publikasi mengacu pada sumber [1]. Repositori dan notebook resmi tercantum pada sumber [2] dan [3].

## 3. Metode

CLIP, singkatan dari *Contrastive Language–Image Pre-training*, merupakan metode Deep Learning yang menghubungkan gambar dan teks. Model memiliki dua pengolah masukan, yaitu encoder gambar dan encoder teks. Keduanya mengubah masukan menjadi vektor, yaitu sekumpulan angka yang mewakili ciri masukan tersebut. Encoder gambar tersedia dalam varian ResNet dan Vision Transformer, sedangkan encoder teks menggunakan Transformer. [4]

Dalam prapelatihan, pasangan gambar dan teks yang sesuai dibuat memiliki representasi yang lebih dekat, sementara pasangan yang tidak sesuai dibedakan. Proses ini disebut pembelajaran kontrastif. Untuk klasifikasi *zero-shot*, kategori dinyatakan melalui teks dan dibandingkan dengan gambar tanpa pelatihan tambahan khusus pada dataset sasaran. Istilah *zero-shot* tetap mengacu pada model yang sebelumnya sudah dilatih. [1]

Notebook acuan menggunakan model pralatih ViT-B/32. Sebagai ilustrasi, sebuah foto dapat dibandingkan dengan teks “a photo of a cat”, “a photo of a car”, dan “a photo of food”. Sistem memilih kandidat dengan skor tertinggi. Contoh ini menjelaskan mekanisme, bukan hasil percobaan yang sudah diperoleh. [2][3]

## 4. Alur Proses

### a. Data

Paper menggunakan 400 juta pasangan gambar–teks untuk prapelatihan. Data penelitian tersebut berbeda dari gambar contoh pada notebook. Percobaan tugas menggunakan model pralatih dan gambar demonstrasi, sehingga tidak perlu mengumpulkan ulang data prapelatihan. [1][3]

### b. Pra-pemrosesan

Gambar diubah ukurannya, dipotong pada bagian tengah, diubah ke format RGB dan tensor, kemudian dinormalisasi. Untuk ViT-B/32 pada notebook, masukan gambar berukuran 224 × 224 piksel. Deskripsi teks diubah menjadi token melalui fungsi `clip.tokenize()`. Tahapan ini mengikuti fungsi prapemrosesan resmi agar format masukan sesuai dengan model. [3][5]

### c. Pemodelan

Bobot ViT-B/32 dimuat, kemudian gambar dan kandidat teks diteruskan ke encoder masing-masing. Vektor keluarannya dibandingkan menggunakan kemiripan kosinus. Notebook juga menunjukkan konversi skor menjadi nilai relatif dengan *softmax* untuk memilih kategori. Tidak ada pelatihan ulang model pada alur demonstrasi ini. [2][3]

### d. Evaluasi

Tabel 11 paper melaporkan akurasi *zero-shot* ImageNet sebagai berikut. Angka ini merupakan hasil evaluasi peneliti. [1]

| Varian CLIP | Akurasi ImageNet |
|---|---:|
| ViT-B/32 | 63,2% |
| ViT-L/14-336px | 76,2% |

Varian pada notebook adalah ViT-B/32, sehingga angka model lain tidak boleh dianggap sebagai hasil notebook tersebut. Untuk percobaan tugas, evaluasi awal yang direncanakan adalah memeriksa kesesuaian prediksi dengan isi gambar. Jika tersedia kumpulan gambar berlabel, akurasi dapat dihitung sebagai jumlah prediksi benar dibagi jumlah gambar uji. Pemeriksaan beberapa contoh saja belum cukup untuk menyimpulkan kualitas pada seluruh koleksi foto.

## 5. Kelebihan

- **Kategori mudah dinyatakan melalui teks.** Deskripsi kategori menjadi masukan klasifikasi, sehingga metode ini menarik untuk mempelajari pelabelan foto dengan pilihan kategori yang dapat disesuaikan. [1][2]
- **Model pralatih tersedia.** Demonstrasi dapat dimulai dengan memuat bobot yang disediakan, tanpa mengulang prapelatihan. [2]
- **Implementasi dapat dipelajari langsung.** Kode dan notebook memperlihatkan hubungan antara penyiapan masukan, perhitungan kemiripan, dan keluaran klasifikasi. [2][3]
- **Hasil mudah dikaitkan dengan kebutuhan pengguna.** Dalam skenario yang dipilih, keluaran berupa kategori foto dapat diperiksa kembali oleh manusia. Ini merupakan pertimbangan penerapan dalam review ini, bukan bukti bahwa sistem sudah layak digunakan secara otomatis.

## 6. Keterbatasan

- **Rancangan kategori memengaruhi hasil.** Model card menjelaskan bahwa pilihan kategori dapat mengubah perilaku model. Karena itu, daftar kategori perlu sesuai dengan foto yang akan diperiksa. [4]
- **Masih memiliki kesulitan pada tugas tertentu.** Klasifikasi yang sangat rinci dan penghitungan objek termasuk keterbatasan yang disebutkan pengembang. [4]
- **Bahasa perlu diperhatikan.** Model card menyatakan model tidak secara khusus dilatih atau dievaluasi untuk bahasa selain Inggris. Percobaan awal sebaiknya memakai deskripsi Inggris, sementara laporan tetap berbahasa Indonesia. [4]
- **Reproduksi pelatihan penuh terbatas.** Dataset prapelatihan tidak dirilis, walaupun kode dan bobot model tersedia. [4]
- **Belum teruji pada koleksi foto sasaran.** Review ini belum menyediakan hasil percobaan pada foto pengguna. Kelayakan penerapan perlu dinilai melalui pengujian pada gambar yang mewakili kebutuhan tersebut.

## 7. Insight

Pelajaran utama dari metode ini adalah bahwa pemilihan kategori merupakan bagian dari perancangan sistem. Misalnya, ketika foto sepeda hanya dibandingkan dengan kategori kucing, mobil, dan makanan, tetap ada satu kandidat dengan skor tertinggi. Namun, kandidat tertinggi tersebut belum tentu merupakan label yang tepat. Karena itu, daftar kandidat perlu mencakup objek yang relevan dan hasil yang meragukan perlu diperiksa.

Skor keluaran pada satu gambar juga berbeda dari akurasi pada sekumpulan gambar. Sebuah skor yang tinggi belum membuktikan bahwa sistem akan benar pada semua foto. Untuk pengembangan mini project, rancangan evaluasi yang masuk akal adalah menyiapkan kumpulan foto berlabel, menetapkan kategori terlebih dahulu, lalu mencatat keberhasilan serta jenis kesalahannya.

Review ini juga membedakan dua kegiatan: menggunakan model pralatih untuk melakukan prediksi dan mereproduksi keseluruhan penelitian. Percobaan notebook merupakan langkah belajar yang berguna, tetapi belum menjadi pengulangan semua pengujian pada paper.

## 8. Uji Coba di Google Colab

**Notebook acuan:** [Interacting_with_CLIP.ipynb](https://github.com/openai/CLIP/blob/main/notebooks/Interacting_with_CLIP.ipynb).  
**Tautan untuk menjalankan:** [Buka notebook resmi di Google Colab](https://colab.research.google.com/github/openai/CLIP/blob/main/notebooks/Interacting_with_CLIP.ipynb).  
**Model pada notebook:** ViT-B/32.

**Status aktual:** belum tersedia hasil eksekusi mahasiswa. Pada pemeriksaan akses awal dengan bantuan asisten tanggal 20 Desember 2026, notebook berhasil dibuka. Ketika tombol untuk menjalankan sel instalasi pertama ditekan, Colab menampilkan:

> Google sign-in required — You must be logged in with a Google Account to continue.

Pesan tersebut merupakan kebutuhan masuk akun sebelum eksekusi, bukan error model. Belum dilakukan instalasi, pemuatan model, atau prediksi dalam sesi tersebut. Keluaran bawaan yang sudah tersimpan di notebook acuan tidak digunakan sebagai hasil percobaan sendiri. Belum ada perbaikan kode yang dicoba.

### Langkah yang masih harus dilakukan

1. Masuk ke akun Google, buka notebook resmi, lalu simpan salinan untuk percobaan.
2. Ikuti petunjuk notebook untuk memilih runtime GPU dan jalankan sel secara berurutan.
3. Catat keluaran yang benar-benar muncul. Jika gagal, simpan pesan error lengkap dan catat tindakan yang benar-benar sudah dicoba.
4. Ambil screenshot keluaran atau error dari percobaan tersebut, lalu unggah ke bagian ini pada README.
5. Ganti status dan tabel isian di bawah dengan laporan percobaan yang sebenarnya.

| Catatan percobaan mahasiswa | Isian setelah menjalankan |
|---|---|
| Tanggal dan runtime | [Isi setelah percobaan] |
| Sel / tahap yang berhasil dijalankan | [Isi setelah percobaan] |
| Gambar dan kandidat kategori yang digunakan | [Isi setelah percobaan] |
| Hasil prediksi atau pesan error | [Isi sesuai keluaran asli] |
| Upaya perbaikan yang dilakukan | [Isi tindakan nyata; jika tidak ada, tulis tidak ada] |
| Pengamatan terhadap hasil | [Jelaskan hasil dan batas percobaan] |

**Screenshot:** belum tersedia. Tempelkan screenshot asli di sini sebelum membuat PDF akhir. Setelah bukti lengkap, hapus petunjuk pengisian dan catatan status draf agar bagian ini menjadi laporan percobaan yang rapi.

## 9. Sumber

1. Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). *Learning Transferable Visual Models From Natural Language Supervision*. Proceedings of the 38th International Conference on Machine Learning, PMLR, 139, 8748–8763. [Publikasi resmi](https://proceedings.mlr.press/v139/radford21a.html). [Teks lengkap dan Tabel 11](https://arxiv.org/html/2103.00020v1). DOI versi arXiv: [10.48550/arXiv.2103.00020](https://doi.org/10.48550/arXiv.2103.00020).
2. OpenAI. *CLIP: Repositori resmi*. [https://github.com/openai/CLIP](https://github.com/openai/CLIP).
3. OpenAI. *Interacting with CLIP*. [Notebook resmi](https://github.com/openai/CLIP/blob/main/notebooks/Interacting_with_CLIP.ipynb).
4. OpenAI. *Model Card: CLIP*. [Dokumentasi kemampuan dan keterbatasan](https://github.com/openai/CLIP/blob/main/model-card.md).
5. OpenAI. *clip/clip.py*. [Kode pemuatan model dan prapemrosesan](https://github.com/openai/CLIP/blob/main/clip/clip.py).

Sumber daring diperiksa pada 20 Desember 2026. Uraian skenario penerapan, rencana evaluasi, dan insight merupakan analisis dalam review ini; hasil percobaan mahasiswa masih perlu dilengkapi.
"# review-m11-adhityahadisaputra" 
