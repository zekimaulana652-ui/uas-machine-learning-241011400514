# Tugas UAS Machine Learning

Repositori ini berisi pengerjaan Ujian Akhir Semester (UAS) mata kuliah Machine Learning untuk implementasi mandiri algoritma **K-Means Clustering**, **PCA + K-Means**, dan **Reinforcement Learning (Q-Learning)** menggunakan Python dan NumPy.

---

## Identitas Mahasiswa
- **Nama:** Hadi Sulaiman
- **NIM:** 241011402572
- **Kelas:** 05TPLM003 (Reguler B)
- **Program Studi:** Teknik Informatika (S-1)
- **Random State:** `72` (2 digit terakhir NIM)

---

## Ringkasan Hasil Pengerjaan

### 1. Bagian A — K-Means Clustering (`Kopi_Data.csv`)
- **Jumlah data:** 120 pelanggan (`Kunjungan`, `Belanja`).
- **Sensitivitas inisialisasi (`n_clusters=4`):** Inertia bervariasi antara `23.6910` (`random_state=73..81`) hingga `45.4071` (`random_state=72`), diatasi dengan fungsi `kmeans_best(n_init=10)`.
- **Pemilihan K:** Elbow Method dan Silhouette Score sama-sama menunjukkan **K = 4** sebagai nilai optimal (**Silhouette Score = 0.6325**, **Inertia = 23.6910**).
- **Profil 4 Segmen Pelanggan:**
  - `Cluster 0` — **Pelanggan Harian Hemat** (35 org): rata-rata 21.80 kunjungan/bln, belanja Rp27.91 rb
  - `Cluster 1` — **Pelanggan Reguler Seimbang** (31 org): rata-rata 13.87 kunjungan/bln, belanja Rp75.81 rb
  - `Cluster 2` — **Pelanggan Sesekali** (30 org): rata-rata 4.47 kunjungan/bln, belanja Rp47.37 rb
  - `Cluster 3` — **Pelanggan Sultan / Premium** (24 org): rata-rata 10.33 kunjungan/bln, belanja Rp121.79 rb
- **Pelanggan baru paling meragukan:** `P5` (`Kunjungan=8, Belanja=95`) dengan selisih jarak ke dua centroid terdekat (`C3` & `C1`) hanya `0.1689`.

### 2. Bagian B — PCA + K-Means (`Smartphone_Data.csv`)
- **Jumlah data:** 120 smartphone dengan 7 fitur (`Harga`, `RAM`, `Storage`, `Kamera`, `Baterai`, `Berat`, `Layar`).
- **Explained Variance:** 3 komponen pertama menyimpan **85.81%** informasi ($\ge 80\%$), sementara **2 komponen pertama** (`PC1 = 44.52%`, `PC2 = 34.43%`) menyimpan **78.95%** informasi.
- **Interpretasi Komponen:**
  - `PC1`: kelas performa & harga (`Harga`, `RAM`, `Storage`, `Kamera`)
  - `PC2`: dimensi fisik & daya tahan (`Berat`, `Baterai`, `Layar`)
- **Clustering pada `X_pca`:** Terpilih **K = 4** (**Silhouette Score = 0.7091**, **Inertia = 57.9853**). Dibandingkan K-Means pada 7 fitur asli ter-scaling, hanya **3 dari 120 smartphone (2.50%)** yang berbeda cluster (kesesuaian **97.50%**).
- **4 Segmen Smartphone:** *Flagship / Premium* (27 HP), *Mid-High Battery / Big Screen* (30 HP), *Mid-Range Seimbang* (33 HP), dan *Entry-Level / Budget* (30 HP).

### 3. Bagian C — Q-Learning (`Maze_Map.csv`)
- **Labirin:** Ukuran `7 x 9` dengan sel lumpur `M` di `(3, 1)` (reward `-10`, episode berlanjut).
- **Random Agent (1000 episode):** 915 `hole`, 53 `goal`, 32 `time out`.
- **Q-Learning (`alpha=0.1, gamma=0.9, epsilon_decay=0.99, n_episodes=500`):**
  - Rata-rata reward 50 episode awal: `-51.08` → 50 episode akhir: **`+9.18`**.
  - Mulai konsisten mencapai `G` sejak episode **151–200**.
  - **Policy Optimal:** **10 langkah**, **Total Reward = +11**, **tidak melewati lumpur** (`[(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)]`).
- **Eksperimen Reward Lumpur:** `M = -1` dan `-2` melewati lumpur (8 langkah, reward `+13` dan `+12`); `M = -5` dan `-10` memutar (10 langkah, reward `+11`). Titik impas di **`M = -3`** (kedua jalur bernilai `+11`).

### 4. Bonus — Perbandingan dengan `scikit-learn`
- Implementasi manual NumPy menghasilkan angka **identik** dengan `scikit-learn` untuk inertia, silhouette score, explained variance ratio, loading PCA, dan pengelompokan seluruh data pada Bagian A maupun Bagian B.

---

## Struktur Repositori
```text
uas-machine-learning-241011402572/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```
