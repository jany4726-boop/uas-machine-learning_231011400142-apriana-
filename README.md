# UAS Machine Learning — K-Means, PCA, dan Q-Learning

## Identitas
- **Nama:** Apriana Bunga Mangngi
- **NIM:** 231011400142
- **Kelas:** Reg B
- **Random state:** `42` (dua digit terakhir NIM)

## Isi repositori
| File | Keterangan |
|---|---|
| `tugas_UAS.ipynb` | Notebook UAS Bagian A–D dan bonus, sudah dijalankan (Run All) |
| `Kopi_Data.csv` | Dataset segmentasi pelanggan kedai kopi |
| `Smartphone_Data.csv` | Dataset spesifikasi smartphone |
| `Maze_Map.csv` | Peta labirin untuk Q-Learning |

## Ringkasan hasil eksperimen

### Bagian A — K-Means (data pelanggan kopi)
- Data berisi **120 pelanggan** dengan fitur Kunjungan dan Belanja.
- StandardScaler NumPy menghasilkan mean `[13.125, 63.925]` dan standar deviasi populasi `[6.994, 35.101]`.
- K terbaik berdasarkan silhouette maksimum adalah **K=4**, dengan silhouette sekitar **0.633** dan inertia sekitar **23.691**.
- Profil cluster dan prediksi pelanggan baru ditampilkan pada notebook. P5 menjadi pelanggan yang paling dekat jaraknya dengan dua centroid terdekat (selisih sekitar **0.169**).

### Bagian B — PCA + K-Means (smartphone)
- Data berisi **120 smartphone** dan **7 fitur**.
- Tiga komponen utama diperlukan untuk menjelaskan minimal 80% variasi (kumulatif sekitar **85.81%**). Dua komponen menjelaskan sekitar **78.95%**.
- K terbaik pada ruang PCA berdasarkan silhouette adalah **K=4**, dengan silhouette sekitar **0.710**.
- Setelah penyelarasan label cluster, dua data berbeda kelompok dibandingkan K-Means pada tujuh fitur. Profil segmen, loading, biplot, dan prediksi empat smartphone baru tersedia di notebook.

### Bagian C — Q-Learning (labirin)
- Peta berukuran **7 × 9**.
- Jalur terpendek tanpa lumpur: **10 langkah**, reward **11**.
- Jalur terpendek melalui lumpur: **8 langkah**, reward **4** ketika reward lumpur -10.
- Pada konfigurasi utama Q-Learning (500 episode), rata-rata reward 50 episode pertama sekitar **-47.56**, sedangkan 50 episode terakhir sekitar **9.42**. Policy yang dipelajari mencapai goal melalui jalur 10 langkah tanpa lumpur dengan reward **11**.
- Reward lumpur yang membuat reward kedua jalur manual sama adalah **-3**. Eksperimen reward lumpur dan hyperparameter dicantumkan di notebook.

### Bagian D dan Bonus
- Bagian D berisi jawaban konsep supervised, unsupervised, reinforcement learning, K-Means, PCA, exploration–exploitation, dan desain reward.
- Bonus membandingkan implementasi NumPy dengan scikit-learn jika library tersedia.

## Cara menjalankan
1. Unduh/clone seluruh repositori.
2. Pastikan tiga file CSV berada satu folder dengan `tugas_UAS.ipynb`.
3. Buka notebook menggunakan Jupyter Notebook, JupyterLab, atau Google Colab.
4. Jalankan **Run All** dari sel pertama hingga terakhir.

Library utama: `numpy`, `pandas`, dan `matplotlib`. Bagian bonus membutuhkan `scikit-learn`.

## Catatan pengumpulan
Buat repositori GitHub bernama **`uas-machine-learning-231011400142`**, atur menjadi **Public**, unggah kelima file ini, lalu kumpulkan URL repositori pada halaman UAS di Mentari. Periksa kembali instruksi dosen dan tenggat Reg B sebelum mengirim.
