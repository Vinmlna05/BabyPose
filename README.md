# Klasifikasi Temporal Pola Postur Ekstremitas Bayi Prematur Menggunakan LSTM dengan Estimasi Ketidakpastian dan Evaluasi Efisiensi Inferensi

Repositori ini berisi dataset dan notebook penelitian **“Klasifikasi Temporal Pola Postur Ekstremitas Bayi Prematur Menggunakan LSTM dengan Estimasi Ketidakpastian dan Evaluasi Efisiensi Inferensi”**. Penelitian mengevaluasi kemampuan Bidirectional LSTM dengan Backpropagation Through Time (BPTT) dan Deep Ensemble dalam mengklasifikasikan pola postur ekstremitas bayi prematur, serta membandingkannya dengan Random Forest dan CatBoost dari sisi kinerja klasifikasi, ketahanan terhadap kehilangan koordinat, ketidakpastian prediksi, dan efisiensi inferensi.

## Dataset

Data terdiri atas **1.200 sampel dataset BabyPose** dari **16 bayi prematur**, dengan **12 titik sendi** dan **76 fitur per frame**. Data dibagi menjadi **960 frame latih** dan **240 frame uji** ke dalam tiga kelas postur: fleksi minimal, fleksi ringan, dan fleksi tanpa adduksi. Pembentukan jendela temporal sepanjang tiga sampel menghasilkan **880 jendela latih** dan **192 jendela uji**, sedangkan pemisahan data untuk LSTM menghasilkan **562 jendela pelatihan** dan **318 jendela validasi**.

| Berkas | Isi |
|---|---|
| `babyPose-train_fix.xlsx` | 960 frame latih dari 16 bayi prematur |
| `babyPose-test_fix.xlsx` | 240 frame uji dari 16 bayi prematur |
| `eksperimen_gabungan.ipynb` | Notebook prapemrosesan, pelatihan, dan evaluasi seluruh model |

Pelabelan dilakukan secara manual dengan mengadaptasi karakteristik fleksi dan adduksi pada New Ballard Score. Dataset berasal dari dataset BabyPose publik. Data latih dan data uji berasal dari identitas bayi yang sama, sehingga hasil pengujian merepresentasikan kemampuan model pada frame berbeda, bukan kemampuan generalisasi terhadap bayi baru.

## Konfigurasi Eksperimen

- **Random Forest:** 400 pohon, `min_samples_leaf=2`, `class_weight=balanced_subsample`.
- **CatBoost:** 400 iterasi, `depth=5`, `learning_rate=0,03`, regularisasi L2, dan pembobotan kelas otomatis.
- **LSTM Ensemble:** BiLSTM dua lapis dengan 64 unit tersembunyi, jendela temporal tiga sampel, BPTT, dan 16 model Deep Ensemble.
- **LSTM Ensemble + Penyesuaian Skor:** Deep Ensemble dengan faktor pengali 1,25 pada kelas fleksi ringan berdasarkan hasil validasi.

Seluruh model menggunakan representasi **76 fitur per frame** yang sama. Random Forest dan CatBoost menerima satu frame, sedangkan LSTM menerima rangkaian tiga frame berurutan.

## Cara Menjalankan

1. Unduh repositori dan pastikan kedua berkas XLSX serta notebook berada pada direktori utama.
2. Instal Python dan pustaka yang digunakan:

   ```bash
   pip install numpy pandas torch scikit-learn catboost matplotlib openpyxl notebook
   ```

3. Buka Jupyter Notebook dari direktori utama:

   ```bash
   jupyter notebook
   ```

4. Buka dan jalankan notebook `eksperimen_gabungan.ipynb` secara berurutan dari atas ke bawah.

Notebook menangani seluruh tahapan, mulai dari prapemrosesan data, pembentukan jendela temporal, pelatihan baseline, pemilihan epoch, pelatihan 16 model LSTM, hingga evaluasi dan visualisasi hasil. Seluruh hasil ditampilkan langsung di dalam notebook; tidak ada direktori `result/` terpisah. Pelatihan 16 model LSTM membutuhkan waktu cukup lama, dan penggunaan GPU bersifat opsional.

## Ringkasan Hasil

Hasil pengujian pada 192 target uji yang sama menunjukkan:

| Konfigurasi | Accuracy | Macro-F1 |
|---|---:|---:|
| Random Forest | 64,58% | 0,6073 |
| CatBoost | 59,90% | 0,5590 |
| LSTM Ensemble | 64,06% | 0,6024 |
| LSTM Ensemble + Penyesuaian Skor | 65,10% | 0,6126 |

**LSTM Ensemble + Penyesuaian Skor** menghasilkan akurasi dan macro-F1 tertinggi, masing-masing sebesar 65,10% dan 0,6126. Meskipun demikian, selisih macro-F1 terhadap Random Forest hanya 0,0053 dan belum diuji signifikansi statistiknya. Pendekatan LSTM juga mampu mempertahankan kinerja yang lebih baik hingga tingkat kehilangan koordinat 30%, tetapi entropi prediktif belum konsisten membedakan prediksi benar dan salah. Dari sisi komputasi, penggunaan 16 model ensemble meningkatkan median latensi inferensi dari 1,01 ms menjadi 11,73 ms dibandingkan satu model LSTM.
