# Review Paper dan GitHub: Klasifikasi Foto Berdasarkan Deskripsi Teks Menggunakan CLIP

**Nama:** Adhitya Hadi Saputra  
**NPM:** 1052600001  
**Mata kuliah:** Implementasi AI – Pertemuan 11

**Repositori tugas:** [AdhityaHadiSaputra/review-m11-adhityahadisaputra](https://github.com/AdhityaHadiSaputra/review-m11-adhityahadisaputra)

> **Cakupan uji coba:** percobaan di Google Colab sudah didokumentasikan melalui screenshot error dan hasil setelah perbaikan. Bukti menunjukkan keberhasilan tahap pemuatan serta visualisasi gambar contoh; hasil prediksi dan akurasi CLIP belum ditampilkan pada bukti tersebut.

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

Varian pada notebook adalah ViT-B/32, sehingga angka model lain tidak boleh dianggap sebagai hasil notebook tersebut. Pada percobaan tugas yang didokumentasikan di bagian 8, pemeriksaan baru mencakup pemuatan dan visualisasi gambar setelah perbaikan error. Belum tersedia keluaran prediksi atau perhitungan akurasi percobaan ini. Jika dilanjutkan dengan kumpulan gambar berlabel, akurasi dapat dihitung sebagai jumlah prediksi benar dibagi jumlah gambar uji. Pemeriksaan beberapa contoh saja belum cukup untuk menyimpulkan kualitas pada seluruh koleksi foto.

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
- **Belum teruji pada koleksi foto sasaran.** Bukti percobaan masih menggunakan gambar contoh. Kelayakan penerapan perlu dinilai melalui pengujian pada foto yang mewakili kebutuhan pengguna.

## 7. Insight

Pelajaran utama dari metode ini adalah bahwa pemilihan kategori merupakan bagian dari perancangan sistem. Misalnya, ketika foto sepeda hanya dibandingkan dengan kategori kucing, mobil, dan makanan, tetap ada satu kandidat dengan skor tertinggi. Namun, kandidat tertinggi tersebut belum tentu merupakan label yang tepat. Karena itu, daftar kandidat perlu mencakup objek yang relevan dan hasil yang meragukan perlu diperiksa.

Skor keluaran pada satu gambar juga berbeda dari akurasi pada sekumpulan gambar. Sebuah skor yang tinggi belum membuktikan bahwa sistem akan benar pada semua foto. Untuk pengembangan mini project, rancangan evaluasi yang masuk akal adalah menyiapkan kumpulan foto berlabel, menetapkan kategori terlebih dahulu, lalu mencatat keberhasilan serta jenis kesalahannya.

Review ini juga membedakan dua kegiatan: menggunakan model pralatih untuk melakukan prediksi dan mereproduksi keseluruhan penelitian. Percobaan notebook merupakan langkah belajar yang berguna, tetapi belum menjadi pengulangan semua pengujian pada paper.

Percobaan pemuatan gambar memberi pelajaran tambahan: kode yang sudah berjalan perlu diperiksa juga kebenaran datanya. Setelah error diperbaiki, gambar contoh dapat ditampilkan, tetapi panel `motorcycle_right` masih berisi foto roket. Artinya, kesesuaian gambar dan deskripsi perlu diperiksa sebelum melanjutkan perhitungan kemiripan. Kesalahan penyiapan masukan dapat membuat penilaian hasil model menjadi keliru.

## 8. Uji Coba di Google Colab

**Notebook acuan:** [Interacting_with_CLIP.ipynb](https://github.com/openai/CLIP/blob/main/notebooks/Interacting_with_CLIP.ipynb).  
**Notebook percobaan:** [Salinan notebook pada repositori tugas](https://github.com/AdhityaHadiSaputra/review-m11-adhityahadisaputra/blob/main/Interacting_with_CLIP.ipynb).  
**Tautan Colab:** [Buka salinan notebook di Google Colab](https://colab.research.google.com/github/AdhityaHadiSaputra/review-m11-adhityahadisaputra/blob/main/Interacting_with_CLIP.ipynb).  
**Runtime pada screenshot:** T4 (Python 3).  
**Model dalam notebook acuan:** ViT-B/32.

### a. Percobaan awal dan error

Pada percobaan awal, sel penyiapan gambar mengalami `FileNotFoundError` ketika menjalankan `os.listdir(skimage.data_dir)`. Sel tersebut mencoba memperoleh daftar berkas gambar dari sebuah direktori, kemudian membaca gambarnya menggunakan `Image.open(...)`. Bagian akhir traceback tidak terlihat pada screenshot, sehingga nama direktori yang hilang dan rincian pesan akhirnya tidak dicantumkan.

![Gambar 1. FileNotFoundError pada tahap pembacaan direktori gambar di Google Colab.](assets/colab_error.webp)

**Gambar 1.** Bukti percobaan awal yang gagal pada pemuatan data gambar. Sumber: screenshot percobaan Adhitya Hadi Saputra.

### b. Perbaikan yang dilakukan

Cara pemuatan gambar diubah dengan memanggil fungsi yang disimpan dalam `data_functions`. Hasil berupa array kemudian dikonversi menjadi gambar PIL berformat RGB. Bagian kode yang terlihat pada screenshot setelah perbaikan adalah:

```python
img_array = data_functions[name]()
image = Image.fromarray(img_array).convert("RGB")
```

Gambar selanjutnya ditampilkan, diteruskan ke `preprocess(image)`, dan disimpan bersama deskripsinya. Definisi lengkap pemetaan `data_functions` tidak tampak dalam screenshot. Dokumentasi scikit-image menyediakan fungsi untuk memuat gambar contoh melalui `skimage.data`; pendekatan pemuatan melalui fungsi dapat diperiksa pada sumber [6].

### c. Hasil setelah perbaikan

Setelah perubahan tersebut, sel berhasil menampilkan delapan panel: `page`, `chelsea`, `astronaut`, `rocket`, `motorcycle_right`, `camera`, `horse`, dan `coffee`. Screenshot hasil tidak lagi menampilkan traceback pada sel yang diperlihatkan. Hal ini mendukung kesimpulan bahwa tahap pemuatan dan visualisasi gambar contoh sudah berhasil dijalankan.

![Gambar 2. Delapan panel gambar contoh tampil setelah cara pemuatan data diperbaiki.](assets/colab_setelah_perbaikan.webp)

**Gambar 2.** Hasil pemuatan dan visualisasi setelah perbaikan. Panel `motorcycle_right` masih menampilkan roket, sehingga kesesuaian gambar dengan deskripsinya perlu diperiksa. Sumber: screenshot percobaan Adhitya Hadi Saputra.

### d. Pengamatan dan batas hasil

| Aspek | Hasil yang terdokumentasi |
|---|---|
| Error awal | `FileNotFoundError` pada `os.listdir(skimage.data_dir)` |
| Perbaikan yang terlihat | Pemanggilan `data_functions[name]()` dan konversi array ke gambar RGB |
| Tahap yang berhasil | Pemuatan dan visualisasi delapan panel gambar contoh |
| Ketidaksesuaian data | Panel `motorcycle_right` berisi roket walaupun deskripsinya menyebut sepeda motor |
| Prediksi, skor kemiripan, dan akurasi | Belum ditampilkan pada kedua screenshot |

Judul panel berasal dari `plt.title(...)` yang memasang nama dan deskripsi masukan. Judul tersebut bukan prediksi CLIP. Karena itu, ketidaksesuaian panel sepeda motor tidak dapat disebut sebagai kesalahan klasifikasi model.

Kesimpulan percobaan ini adalah perbaikan cara pemuatan data telah memungkinkan contoh gambar ditampilkan. Pemetaan gambar–deskripsi, terutama pada `motorcycle_right`, masih perlu diperiksa. Perhitungan fitur, kemiripan gambar–teks, dan keluaran klasifikasi merupakan tahap lanjutan yang belum dibuktikan oleh screenshot ini.

## 9. Sumber

1. Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). *Learning Transferable Visual Models From Natural Language Supervision*. Proceedings of the 38th International Conference on Machine Learning, PMLR, 139, 8748–8763. [Publikasi resmi](https://proceedings.mlr.press/v139/radford21a.html). [Teks lengkap dan Tabel 11](https://arxiv.org/html/2103.00020v1). DOI versi arXiv: [10.48550/arXiv.2103.00020](https://doi.org/10.48550/arXiv.2103.00020).
2. OpenAI. *CLIP: Repositori resmi*. [https://github.com/openai/CLIP](https://github.com/openai/CLIP).
3. OpenAI. *Interacting with CLIP*. [Notebook resmi](https://github.com/openai/CLIP/blob/main/notebooks/Interacting_with_CLIP.ipynb).
4. OpenAI. *Model Card: CLIP*. [Dokumentasi kemampuan dan keterbatasan](https://github.com/openai/CLIP/blob/main/model-card.md).
5. OpenAI. *clip/clip.py*. [Kode pemuatan model dan prapemrosesan](https://github.com/openai/CLIP/blob/main/clip/clip.py).
6. scikit-image contributors. *skimage.data: Example images and datasets*. [Dokumentasi resmi pemuatan gambar contoh](https://scikit-image.org/docs/stable/api/skimage.data.html).
7. Saputra, A. H. (2026). *Dokumentasi percobaan notebook CLIP di Google Colab*. Dua screenshot pribadi yang disertakan sebagai Gambar 1 dan Gambar 2 pada bagian 8.

Sumber daring diperiksa pada 20 Desember 2026. Uraian skenario penerapan dan insight merupakan analisis dalam review ini. Dokumentasi percobaan dibatasi pada tahap yang terlihat dalam screenshot; angka evaluasi paper tetap dibedakan dari hasil percobaan pribadi.
