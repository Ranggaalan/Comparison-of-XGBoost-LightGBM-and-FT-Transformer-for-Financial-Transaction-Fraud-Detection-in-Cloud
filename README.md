# Comparison-of-XGBoost-LightGBM-and-FT-Transformer-for-Financial-Transaction-Fraud-Detection-in-Cloud


<img width="1200" height="799" alt="image" src="https://github.com/user-attachments/assets/8de22a66-6a92-4573-8434-13e55a000ef2" />

Comparison of XGBoost, LightGBM, and FT-Transformer for Financial Transaction Fraud Detection in Cloud-Based Big Data
🔍 Skalabilitas Deteksi Fraud: FT-Transformer vs LightGBM vs XGBoost

Perbandingan tiga model deteksi fraud transaksi keuangan pada data 1 jt, 3 jt, dan 6 jt baris (fraud hanya ±0,13%). Pipeline: Kaggle → BigQuery → PySpark → Model, dijalankan di Google Colab (T4 GPU).

🏆 Hasil
XGBoost terbaik di semua skala: PR-AUC 0,947 → 0,952, F1 0,874 → 0,882.
XGBoost juga tercepat: latih 2,7 dtk (1 jt) sampai 13,8 dtk (6 jt), FT-Transformer 163 sampai 329 dtk.
FT-Transformer: precision tertinggi (0,962 pada 6 jt), tetapi recall paling rendah (0,754).
LightGBM: kualitas turun pada 6 jt (PR-AUC 0,840).
Akurasi menyesatkan: menebak semua "normal" sudah 99,87%. Metrik utama: PR-AUC, F1, MCC.

Grafik skalabilitas Kurva PR dan ROC
<img width="1589" height="390" alt="image" src="https://github.com/user-attachments/assets/17c9b816-d612-4e59-ba81-bdfa175267cd" />

<img width="1189" height="440" alt="image" src="https://github.com/user-attachments/assets/497a6ecd-7b6b-4019-a9db-8b73408c8d95" />

📊 Performa (6 juta data)
Model	PR-AUC	Precision	Recall	F1	Waktu latih
XGBoost	0,9523	0,9529	0,8205	0,8817	13,8 dtk
FT-Transformer	0,9241	0,9619	0,7543	0,8455	329,2 dtk
LightGBM	0,8402	0,7836	0,7970	0,7903	32,6 dtk

⚙️ Metode
Data: Fraud Detection (Kaggle), 6.362.620 transaksi.
Fitur: tipe transaksi, jam, log jumlah, tujuan merchant, log saldo asal dan tujuan, rasio jumlah terhadap saldo.
Anti-leakage: kolom newbalanceOrig, newbalanceDest, isFlaggedFraud, dan ID akun dibuang.
Adil: data uji tetap (362 ribu baris) untuk semua model, subset bertingkat dan stratified, threshold dipilih dari data validasi.

🚀 Menjalankan
Buka notebook di Google Colab, pilih Runtime → T4 GPU.
Login Kaggle (kagglehub.login()) dan ganti PROJECT_ID BigQuery dengan milik Anda.
Run all.
