# UAS Machine Learning: K-Means, PCA, dan Q-Learning

- **Nama** : Ahmad Budi Santoso
- **NIM**  : 241011400514
- **Kelas** : Reg B
- **random_state** : 14 (2 digit terakhir NIM)

Notebook lengkap (sudah dijalankan, semua output terlihat): [`tugas_UAS.ipynb`](tugas_UAS.ipynb).
Semua model dan metrik dibuat sendiri dengan NumPy; scikit-learn hanya dipakai pada soal bonus.

## Ringkasan hasil

### Bagian A - K-Means (`Kopi_Data.csv`)
- Inertia berbeda-beda antar `random_state` (4 nilai berbeda dari 10 percobaan, 23,69 s.d. 45,41) karena local minimum, jadi dipakai `kmeans_best` (n_init = 10).
- K terpilih = **4** (elbow di K = 4 dan silhouette tertinggi 0,6325; inertia 23,69).
- Segmen: reguler menengah (31), premium jarang datang (24), sesekali (30), harian hemat (35).
- Pelanggan baru paling meragukan: P5 (selisih jarak ke dua centroid hanya 0,169).

### Bagian B - PCA + K-Means (`Smartphone_Data.csv`)
- Explained variance: PC1 44,5%, PC2 34,4%; 2 komponen = 78,9%, 3 komponen = 85,8% (>= 80%).
- PC1 = kelas spesifikasi/harga, PC2 = ukuran fisik dan baterai.
- K = **4** pada data PCA (silhouette 0,7091). Dibandingkan K-Means 7 fitur: 117 dari 120 data sama, 3 berbeda.
- Segmen: Flagship (27), Mid-range ringkas (33), Performa + baterai besar (30), Entry-level (30).
- HP baru: H1 entry-level, H2 flagship, H3 performa + baterai besar, H4 mid-range ringkas.

### Bagian C - Q-Learning (`Maze_Map.csv`)
- Jalur manual: lewat lumpur 8 langkah (reward 4), memutar 10 langkah (reward 11).
- Training (alpha 0,1, gamma 0,9, 500 episode): reward rata-rata 50 episode pertama -50,94, 50 terakhir +8,50.
- Jalur yang dipelajari: **10 langkah, tidak lewat lumpur, total reward 11** (sama dengan perhitungan manual).
- Eksperimen reward lumpur: -1 dan -2 lewat lumpur, -5 dan -10 memutar; titik impas -3.
- Alpha 0,01 terlalu kecil (policy gagal, time out); epsilon_decay 0,999 membuat reward training rendah (-21,58) walau jalur akhir benar.

### Bagian D dan Bonus
- Jawaban konsep ada di notebook. Bonus: hasil NumPy identik dengan scikit-learn (scaler, inertia, silhouette, explained variance, loading); selisih kecil hanya pada K-Means di data PCA (inertia 57,985 vs 57,962) karena inisialisasi.

## Isi repositori
`README.md`, `tugas_UAS.ipynb`, `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv`
