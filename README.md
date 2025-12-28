# China Real Estate Demand Prediction

Analisis komprehensif dan eksplorasi data (EDA) untuk memahami pola permintaan properti real estate di China dengan mengintegrasikan berbagai sumber data.

## 📊 Dataset Overview

Proyek ini menganalisis 6 dataset utama yang mencakup:

- **Land Transactions** - Data transaksi tanah
- **New House Transactions** - Data transaksi rumah baru
- **Pre-owned House Transactions** - Data transaksi rumah bekas
- **City Indicators** - Indikator ekonomi dan demografi kota (100+ fitur)
- **Search Index** - Data pencarian internet dan preferensi pembeli
- **Sector POI** - Data Point of Interest (fasilitas) di sekitar sektor

### 📥 Data Source
Dataset ini berasal dari **Kaggle Competition**:
- **Competition**: [China Real Estate Demand Prediction](https://www.kaggle.com/competitions/china-real-estate-demand-prediction)
- **License**: Kaggle Dataset License
- **Last Updated**: Sesuai dengan update terakhir Kaggle competition

## 🎯 Tujuan

Memahami faktor-faktor yang mempengaruhi:
1. **Volume transaksi properti** di berbagai sektor
2. **Harga properti** dan dinamika pasar
3. **Preferensi pembeli** berdasarkan search behavior
4. **Pengaruh indikator makroekonomi** terhadap pasar properti

## 📁 Project Structure

```
china_real_estate_demand_prediction/
├── Main.ipynb                              # Notebook utama dengan EDA lengkap
├── README.md                               # File ini
├── requirements.txt                        # Python dependencies
├── .gitignore                              # Git ignore rules
└── Real Estate Demand Prediction.pdf       # Report/presentation
```

## 🔄 Workflow & Sections

### 1. **Data Loading & Setup** (Sections 1)
- Koneksi Google Drive
- Pembacaan 6 dataset CSV
- Verifikasi data yang tersedia

### 2. **Data Cleaning & Preprocessing** (Section 2)
- Handling missing values dengan strategi berbeda:
  - **Kolom numerik**: Median imputation
  - **Kolom kategorik**: 'Unknown' imputation
  - **High missing (>60%)**: Column removal
- Interpolasi data time series
- Verifikasi data bersih

### 3. **Text Analysis** (Section 3)
- Analisis top 10 keywords pencarian
- Insights tentang preferensi pembeli:
  - **Dana** - Opsi pembiayaan
  - **Harga** - Value proposition
  - **Pajak** - Beban transaksi
  - **Lokasi Strategis** - Akses & fasilitas

### 4. **Feature Engineering** (Section 4)
- Normalisasi data dengan StandardScaler
- Agregasi 100+ indikator kota ke 8 kategori:
  - Demographics, Economy, Finance, Housing
  - Education, Health, Infrastructure, Technology
- Merge dataset transaksi multi-dimensi
- Agregasi 5 fitur transaksi kunci:
  - total_transactions
  - total_transaction_amount
  - average_price
  - total_nearby_transactions
  - average_nearby_price

### 5. **Text Visualization** (Section 5)
- Word cloud analysis dari keywords
- Identifikasi top search terms

### 6. **Exploratory Data Analysis** (Section 6)
- Time series analysis (2012-2022)
- Correlation analysis antar indikator
- Distribution & descriptive statistics
- Sector comparison & performance
- Seasonality analysis (monthly patterns)

### 7. **Key Insights** (Section 7)
Temuan utama tentang dinamika pasar properti China

## 💡 Key Insights

### Pertumbuhan Positif
- Pasar properti terus meningkat 2017-2022
- Hanya fluktuasi kecil di 2018-2020

### Hubungan Pasar
- Jumlah dan nilai transaksi berkorelasi kuat
- Ada kompetisi antar lokasi (korelasi negatif)
- Pengaruh geografis signifikan

### Faktor Pendorong Utama
1. **Sektor Kesehatan & Pendidikan** - Paling kuat di 2022
2. **Daya Beli (Finance Category)** - Determinan kunci
3. **Infrastruktur & Akses** - Penting untuk lokasi strategis

### Preferensi Pembeli
Fokus pada: Dana → Harga → Pajak → Lokasi Strategis

## 📋 Requirements

### Python Version
- Python 3.7+

### Dependencies
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- plotly
- deep-translator
- wordcloud

### Data Access
Untuk mengakses dataset:
1. Kunjungi [Kaggle Competition](https://www.kaggle.com/competitions/china-real-estate-demand-prediction)
2. Download dataset
3. Extract ke folder `data/train/`

**Alternative**: Gunakan Kaggle API:
```bash
# Install Kaggle CLI
pip install kaggle

# Download dataset
kaggle competitions download -c china-real-estate-demand-prediction
```

## 🚀 Getting Started

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Setup Google Drive Access
Notebook menggunakan Google Colab untuk akses data. Jika ingin menjalankan lokal:
```python
# Ganti path Google Drive dengan path lokal
folder_path = './data/china-real-estate-demand-prediction/train'
```

### 3. Run Notebook
```bash
# Menggunakan Jupyter
jupyter notebook Main.ipynb

# Atau menggunakan Google Colab
# Upload notebook ke Google Colab dan jalankan
```

## 📊 Data Sources

- **City Indicators**: Indikator ekonomi dan demografi dari 2012-2022
- **Transaction Data**: Data transaksi properti bulanan per sektor
- **Search Index**: Data pencarian internet (search volume)
- **POI Data**: Fasilitas umum di sekitar sektor
- **Source**: [Kaggle - China Real Estate Demand Prediction](https://www.kaggle.com/competitions/china-real-estate-demand-prediction)

## 🔧 Tools & Technologies

- **Data Processing**: Pandas, NumPy
- **Feature Engineering**: Scikit-learn
- **Visualization**: Matplotlib, Seaborn, Plotly
- **NLP/Text**: NLTK, Deep-translator, WordCloud
- **Computing**: Google Colab/Jupyter Notebook

## 📝 Notebook Sections

| Section | Description | Cells |
|---------|-------------|-------|
| 1 | Data Loading & Setup | 1-3 |
| 2 | Data Cleaning | 4-7 |
| 3 | Text Analysis | 8-10 |
| 4 | Feature Engineering | 11-21 |
| 5 | Text Visualization | 22-23 |
| 6 | EDA & Analysis | 24-33 |
| 7 | Key Insights | 34 |

## 🎓 Learning Outcomes

Proyek ini mendemonstrasikan:
- ✅ Data preprocessing & cleaning techniques
- ✅ Feature engineering & aggregation
- ✅ Time series analysis
- ✅ Exploratory data analysis (EDA)
- ✅ Text analysis & sentiment
- ✅ Data visualization best practices
- ✅ Statistical analysis & correlation

## 🤝 Contributing

Jika ingin berkontribusi:
1. Fork repository
2. Buat feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

## 📄 License

Proyek ini menggunakan lisensi MIT. Lihat [LICENSE](LICENSE) untuk detail.

## 👤 Author

Data Analyst - China Real Estate Market Analysis

## 📞 Contact & Support

Untuk pertanyaan atau feedback, silakan buat Issue di repository ini.

## 🗺️ Roadmap

### Phase 1 (Current) ✅
- EDA dan data preprocessing
- Feature engineering
- Insight extraction

### Phase 2 (Upcoming)
- Predictive modeling (Time Series Forecasting)
- Price prediction models
- Demand forecasting

### Phase 3 (Future)
- Interactive dashboard (Streamlit/Plotly Dash)
- API development
- Deployment to cloud

## 📚 Related Resources

- [Pandas Documentation](https://pandas.pydata.org/)
- [Scikit-learn Guide](https://scikit-learn.org/)
- [Matplotlib Tutorial](https://matplotlib.org/stable/tutorials/index.html)
- [Time Series Analysis](https://en.wikipedia.org/wiki/Time_series)

---

**Last Updated**: December 28, 2025
**Status**: Data Exploration & Analysis Complete ✅
