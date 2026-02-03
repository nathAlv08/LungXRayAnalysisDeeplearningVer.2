# Proyek Klasifikasi Gambar X-Ray Paru-paru (COVID-19 Radiography)
Submission Dicoding: Belajar Pengembangan Machine Learning

## 🏆 HIGHLIGHT PERFORMA
- **Test Accuracy (dengan TTA Strategy): 95.35%** ⭐
- **Test Accuracy (Standard):** 93.49%
- **Train Accuracy:** ~95.17%
- **Validation Accuracy:** ~92.26%

## 📖 Deskripsi Proyek
Model ini menggunakan arsitektur **MobileNetV2** yang di-finetune dengan optimizer SGD Momentum.
Mencapai akurasi pengujian >95% pada *Unseen Data* (Test Set) menggunakan teknik **Test Time Augmentation (TTA)** sederhana (Horizontal Flip Averaging).

## 📂 Struktur Submission
1. `notebook.ipynb`: Kode pelatihan & Eksperimen TTA.
2. `tflite/`: Model MobileNetV2 (Float32) siap deploy.
3. `tfjs_model/`: Model format Web.
4. `saved_model/`: Format Protobuf.
5. `requirements.txt`: Dependensi library.

## 🛠 Cara Replikasi Hasil 95%
Lihat bagian paling bawah `notebook.ipynb` pada section "FINAL EXAM (TTA)".
Strategi: `Final Prediction = (Prediction + Flip_Prediction) / 2`.
