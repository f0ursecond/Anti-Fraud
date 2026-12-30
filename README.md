# Deteksi Fraud Klaim Asuransi Kendaraan

Aplikasi Streamlit untuk mendeteksi indikasi fraud pada klaim asuransi kendaraan menggunakan `DecisionTreeClassifier`.

## Menjalankan aplikasi

```bash
python -m venv .venv
.venv\\Scripts\\activate       # Windows
# source .venv/bin/activate     # Linux/macOS
pip install -r requirements.txt
streamlit run app.py
```

## Format dataset

Dataset harus berupa CSV dan memiliki kolom target `fraud_reported`. Label fraud dapat berupa `Y/N`, `Yes/No`, `1/0`, atau `True/False`. Kolom fitur numerik dan kategorikal akan dideteksi otomatis.

Dataset pada `data/claims_sample.csv` adalah data sintetis untuk demo, bukan data klaim nyata.
