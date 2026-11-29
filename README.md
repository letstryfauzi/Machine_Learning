# Machine Learning

Kumpulan notebook Pertemuan mata kuliah **Machine Learning**, dikerjakan di Google Colab menggunakan Python, scikit-learn, dan Keras.

**Nama:** Muhammad Fauzi Darussalam  
**NPM:** 202343500066  
**Kelas:** R7A  
**Program Studi:** Teknik Informatika

## Daftar Notebook

| Pertemuan | Topik | Dataset | Berkas |
|---|---|---|---|
| Pertemuan 1 | Pengenalan alur kerja ML (KNN) | Iris | [Notebook](Pertemuan_01_Pengenalan_ML_Iris_KNN.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_01_Pengenalan_ML_Iris_KNN.ipynb) |
| Pertemuan 2 | Learning curve dan diagnosis bias-variance | Sintetis | [Notebook](Pertemuan_02_Learning_Curve_Bias_Variance.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_02_Learning_Curve_Bias_Variance.ipynb) |
| Pertemuan 3 | Learning curve dengan Decision Tree | Sintetis | [Notebook](Pertemuan_03_Learning_Curve_Decision_Tree.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_03_Learning_Curve_Decision_Tree.ipynb) |
| Pertemuan 4 | Feature engineering dan Pipeline (prediksi harga rumah) | Sintetis | [Notebook](Pertemuan_04_Feature_Engineering_Pipeline.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_04_Feature_Engineering_Pipeline.ipynb) |
| Pertemuan 5 | Decision Tree: pre-pruning dan post-pruning | Breast Cancer | [Notebook](Pertemuan_05_Decision_Tree_Pruning.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_05_Decision_Tree_Pruning.ipynb) |
| Pertemuan 6 | KNN dan Naive Bayes | Wine, Breast Cancer | [Notebook](Pertemuan_06_KNN_Naive_Bayes.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_06_KNN_Naive_Bayes.ipynb) |
| Pertemuan 7 | Evaluasi model klasifikasi (ROC, PR, Stratified k-Fold) | Sintetis, Breast Cancer | [Notebook](Pertemuan_07_Evaluasi_Model.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_07_Evaluasi_Model.ipynb) |
| Pertemuan 9 | SVM dan hyperparameter tuning (GridSearchCV) | Breast Cancer | [Notebook](Pertemuan_09_SVM_Hyperparameter_Tuning.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_09_SVM_Hyperparameter_Tuning.ipynb) |
| Pertemuan 10 | Ensemble Learning (Random Forest, AdaBoost, Gradient Boosting) | Wine | [Notebook](Pertemuan_10_Ensemble_Learning.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_10_Ensemble_Learning.ipynb) |
| Pertemuan 11 | Reduksi dimensi: PCA, t-SNE, dan LDA | Digits | [Notebook](Pertemuan_11_PCA_tSNE_LDA.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_11_PCA_tSNE_LDA.ipynb) |
| Pertemuan 12 | Neural Network (MLP) dengan Keras | Digits | [Notebook](Pertemuan_12_Neural_Network_MLP.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_12_Neural_Network_MLP.ipynb) |
| Pertemuan 13 | CNN dan Transfer Learning (MobileNetV2) | Bunga (tf_flowers), CIFAR-10 | [Notebook](Pertemuan_13_CNN_Transfer_Learning.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_13_CNN_Transfer_Learning.ipynb) |
| Pertemuan 14 | Mini project end-to-end: komparasi model, tuning, dan deployment Streamlit (gagal bayar pinjaman) | Sintetis (pinjaman) | [Notebook](Pertemuan_14_Mini_Project_Deployment.ipynb) · [Colab](https://colab.research.google.com/github/letstryfauzi/Machine_Learning/blob/main/Pertemuan_14_Mini_Project_Deployment.ipynb) |

## Cara Menjalankan

1. Klik tautan **Colab** pada tabel di atas untuk membuka notebook langsung di Google Colab.
2. Jalankan seluruh sel lewat **Runtime → Run all**.
3. **Pertemuan 14** memakai data sintetis agar langsung berjalan, lalu menghasilkan `model_terbaik.pkl` dan `app.py` (Streamlit). Aplikasinya dijalankan di komputer sendiri dengan `streamlit run app.py`; langkah detailnya ada di bagian akhir notebook.
4. Untuk **Pertemuan 12 dan 13** (TensorFlow/Keras), aktifkan GPU lewat **Runtime → Change runtime type → GPU**. Pertemuan 13 membutuhkan internet karena mengunduh dataset dan bobot ImageNet.

## Library yang Digunakan

`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `tensorflow` (Keras) untuk Pertemuan 12 dan 13, serta `joblib` dan `streamlit` untuk Pertemuan 14. Semuanya sudah tersedia di Google Colab, kecuali `streamlit` yang perlu dipasang (`pip install streamlit`) jika Anda ingin menjalankan aplikasinya.