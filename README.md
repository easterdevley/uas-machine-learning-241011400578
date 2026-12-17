# UAS Machine Learning — K-Means, PCA, & Q-Learning

| | |
|---|---|
| **Nama** | Robbi Darmawan |
| **NIM** | 241011400578 |
| **Kelas** | 05TPLM004 (Reg B) |
| **random_state** | 78 (2 digit terakhir NIM) |

Seluruh model (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`, `draw_grid`) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai pada soal bonus.

## Isi repositori
- `tugas_UAS.ipynb` — notebook lengkap (sudah dijalankan beserta output)
- `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv` — dataset

## Ringkasan hasil

### Bagian A — K-Means (Kopi_Data, 120 pelanggan)
- Inertia K = 4 bergantung inisialisasi: 9 dari 10 `random_state` menghasilkan **23,691**, satu menghasilkan 49,296 (local minimum). `kmeans_best` (10 kali percobaan) mengatasinya.
- **K terpilih = 4**: silhouette tertinggi **0,6325** dan elbow jelas di K = 4.
- Segmen: reguler menengah (31), harian hemat (35), sesekali (30), premium pembelanja besar (24).
- Pelanggan baru P1–P5 → cluster 1, 2, 3, 0, 3; **P5** paling meragukan (rasio jarak 0,83).

### Bagian B — PCA + K-Means (Smartphone_Data, 120 HP, 7 fitur)
- Explained variance: PC1 44,52%, PC2 34,43% → **2 komponen = 78,95%**; **3 komponen = 85,81%** (≥ 80%).
- PC1 = kelas spesifikasi & harga; PC2 = ukuran badan & baterai.
- **K terpilih = 4** (silhouette **0,7101**). Hanya **2 dari 120** HP berbeda cluster dibanding K-Means pada 7 fitur.
- Segmen: Entry-level (30), Mid-range ringan (32), Flagship kamera & performa (28), Performa tinggi berbaterai jumbo (30).
- HP baru H1–H4 → Entry-level, Flagship, Performa tinggi berbaterai jumbo, Mid-range ringan. Tanpa scaling semuanya salah dikelompokkan ke satu cluster.

### Bagian C — Q-Learning (Maze 7 × 9 dengan lumpur)
- Jalur manual: lewat lumpur 8 langkah (reward **4**); memutar 10 langkah (reward **11**) → memutar lebih baik.
- Random agent (1000 episode): goal 50, hole 920, time out 30.
- Q-Learning (500 episode): reward rata-rata 50 episode pertama −50,94 → terakhir **+8,78**; hampir selalu mencapai goal mulai episode 151–200.
- Jalur yang dipelajari (**10 langkah, reward 11, tidak lewat lumpur**): (0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0).
- Reward lumpur −1 / −2 → lewat lumpur; −5 / −10 → memutar. Total reward kedua jalur sama pada reward lumpur **−3**.
- `alpha = 0,01` gagal (time out); `epsilon_decay = 0,999` membuat reward training rendah walau jalur akhirnya benar.

### Bagian D & Bonus
- Jawaban konsep D1–D5 ada di notebook (D5 diverifikasi dengan eksperimen reward langkah +1).
- Bonus: hasil implementasi sendiri identik dengan scikit-learn (inertia, silhouette, explained variance, loading, dan pembagian cluster).
