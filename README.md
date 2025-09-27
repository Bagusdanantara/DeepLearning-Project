# DeepLearning-Project
Proyek deep learning ini bertujuan untuk membangun dan melatih sebuah model Convolutional Neural Network (CNN) yang mampu mengklasifikasikan berbagai jenis lesi kulit berdasarkan gambar dermatologis. Proyek ini menggunakan dataset HAM10000 yang populer, yang berisi ribuan gambar dari tujuh kategori lesi kulit yang berbeda, termasuk melanoma dan nevus, dengan tujuan untuk membantu diagnosis dini penyakit kulit secara otomatis.

Prosesnya dimulai dengan tahap pra-pemrosesan data yang cermat, meliputi pengubahan ukuran gambar menjadi resolusi yang seragam dan normalisasi nilai piksel. Untuk mengatasi masalah ketidakseimbangan kelas yang umum dalam dataset medis, diterapkan teknik oversampling guna memastikan model tidak bias terhadap kelas mayoritas.

Model CNN kemudian dirancang dengan arsitektur yang terdiri dari beberapa lapisan konvolusi dan pooling untuk ekstraksi fitur visual dari gambar, diikuti oleh lapisan dropout untuk mencegah overfitting. Arsitektur ini diakhiri dengan lapisan dense yang menggunakan fungsi aktivasi Softmax untuk melakukan klasifikasi multikelas ke dalam tujuh kategori lesi yang ada.

Model dilatih menggunakan optimizer Adam dan fungsi loss categorical cross-entropy. Hasil evaluasi menunjukkan bahwa model yang dikembangkan berhasil mencapai akurasi yang menjanjikan dalam membedakan antara kelas-kelas lesi kulit, yang divalidasi melalui analisis confusion matrix dan grafik riwayat pelatihan yang menunjukkan konvergensi yang baik tanpa overfitting yang signifikan.
