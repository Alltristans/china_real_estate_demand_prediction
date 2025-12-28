# Setup Guide - China Real Estate Demand Prediction

Panduan lengkap untuk setup dan menjalankan proyek ini.

## 📋 Prasyarat

- Python 3.7 atau lebih tinggi
- pip atau conda (package manager)
- Git (untuk version control)
- 2GB+ RAM minimum
- Internet connection (untuk download dependencies)

## 🔧 Instalasi

### Opsi 1: Google Colab (Recommended)

**Keuntungan:**
- Tidak perlu install apapun
- GPU support gratis
- Akses langsung ke Google Drive

**Langkah:**
1. Buka [Google Colab](https://colab.research.google.com/)
2. Upload notebook `Main.ipynb`
3. Jalankan cell pertama untuk mount Google Drive
4. Sesuaikan path ke dataset Anda
5. Run notebook dari atas ke bawah

### Opsi 2: Local Installation (Jupyter/JupyterLab)

#### Step 1: Clone Repository
```bash
git clone https://github.com/your-username/china_real_estate_demand_prediction.git
cd china_real_estate_demand_prediction
```

#### Step 2: Create Virtual Environment (Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

#### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

#### Step 4: Prepare Data
- Buat folder `data/` di project root
- Copy dataset CSV ke folder tersebut
- Update path di notebook sesuai struktur lokal

#### Step 5: Run Notebook
```bash
jupyter notebook Main.ipynb
```

### Opsi 3: Conda Environment (Alternative)

```bash
# Create environment dari requirements
conda create -n real_estate python=3.9
conda activate real_estate
pip install -r requirements.txt
```

## 📊 Data Setup

### Struktur Folder Data (Google Drive)
```
MyDrive/
└── china-real-estate-demand-prediction/
    └── train/
        ├── city_indexes.csv
        ├── city_search_index.csv
        ├── land_transactions.csv
        ├── land_transactions_nearby_sectors.csv
        ├── new_house_transactions.csv
        ├── new_house_transactions_nearby_sectors.csv
        ├── pre_owned_house_transactions.csv
        ├── pre_owned_house_transactions_nearby_sectors.csv
        └── sector_POI.csv
```

### Struktur Folder Data (Local)
```
china_real_estate_demand_prediction/
├── Main.ipynb
├── data/
│   └── train/
│       ├── city_indexes.csv
│       ├── city_search_index.csv
│       └── ... (other CSV files)
├── requirements.txt
└── README.md
```

## 🚀 Running the Notebook

### Full Execution
```bash
# Option 1: Run all cells
jupyter notebook Main.ipynb
# Kemudian press Kernel → Run All Cells

# Option 2: Run cell by cell
# Tekan Shift+Enter pada setiap cell
```

### Expected Runtime
- **Total Execution Time**: 10-20 minutes (depends on system)
- **Data Loading**: 2-3 minutes
- **Data Cleaning**: 1-2 minutes
- **Visualizations**: 5-10 minutes

### Output
- Console outputs (statistics, counts)
- Visualizations (plots, heatmaps, histograms)
- Word cloud images
- Time series charts

## ⚙️ Configuration

### Google Colab Settings
```python
# Jika menggunakan Colab, uncomment baris ini di cell pertama:
from google.colab import drive
drive.mount('/content/drive')

# Sesuaikan folder_path:
folder_path = '/content/drive/MyDrive/china-real-estate-demand-prediction/train'
```

### Local Settings
```python
# Update path untuk local data:
folder_path = './data/train'  # atau path absolut
file_pattern = folder_path + '/*.csv'
```

## 🔍 Troubleshooting

### Issue 1: ModuleNotFoundError
```bash
# Solution: Install missing package
pip install package_name

# Atau reinstall all requirements
pip install -r requirements.txt --force-reinstall
```

### Issue 2: Data Not Found
- ✅ Verify folder path is correct
- ✅ Check CSV files exist in folder
- ✅ Check file naming matches expected names
- ✅ Verify Google Drive access (if using Colab)

### Issue 3: Memory Error
```python
# If notebook runs out of memory:
# 1. Restart kernel (Kernel → Restart)
# 2. Run cells one section at a time
# 3. Clear outputs if needed
```

### Issue 4: Graph Display Issues
```python
# Add this at beginning if graphs don't show:
import matplotlib.pyplot as plt
%matplotlib inline
```

### Issue 5: Deep Translator Fails
```bash
# If translation fails, update library:
pip install --upgrade deep-translator

# Or skip translation by commenting the cell
```

## 📈 Performance Tips

### Optimize Memory Usage
```python
# Close unused plots
plt.close('all')

# Clear variables if needed
del large_dataframe
```

### Speed Up Execution
```bash
# Use conda for faster package management
# Or use mamba (faster alternative)
conda install mamba
mamba install -r requirements.txt
```

## 🧪 Validation Checks

Setelah instalasi, jalankan checks ini:

```python
# Check 1: Import all libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
print("✅ All libraries imported successfully")

# Check 2: Verify data files
import os
files = os.listdir('./data/train')
print(f"✅ Found {len(files)} CSV files")

# Check 3: Load single file
df = pd.read_csv('./data/train/city_indexes.csv')
print(f"✅ Data loaded: {df.shape}")
```

## 📱 IDE Recommendations

### Visual Studio Code
- **Extensions**: Python, Jupyter, Pylance
- **Setup**: Easy local development

### PyCharm Community
- **Features**: Excellent debugging
- **Setup**: Full IDE with integrated Jupyter

### JupyterLab (Recommended for Notebooks)
```bash
pip install jupyterlab
jupyter lab
```

### Google Colab (Easiest)
- No setup required
- Browser-based
- Free GPU access

## 📚 Additional Resources

### Documentation
- [Pandas Docs](https://pandas.pydata.org/docs/)
- [Scikit-learn Docs](https://scikit-learn.org/stable/)
- [Matplotlib Docs](https://matplotlib.org/stable/index.html)

### Learning Materials
- [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)
- [Pandas Tutorial](https://pandas.pydata.org/docs/getting_started/index.html)

## 🤔 FAQ

**Q: Can I run this on Windows?**
A: Yes! All code is cross-platform compatible.

**Q: Do I need GPU?**
A: No, CPU is sufficient for this analysis. GPU speeds up visualization rendering.

**Q: How do I update dependencies?**
A: Run `pip install --upgrade -r requirements.txt`

**Q: Can I modify the notebook?**
A: Yes! Feel free to experiment and modify for learning purposes.

## ✅ Checklist

- [ ] Python 3.7+ installed
- [ ] Virtual environment created
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] Data files ready in correct location
- [ ] Jupyter installed and can launch
- [ ] First cell runs without errors
- [ ] Can import all required libraries

## 🎯 Next Steps

After successful setup:

1. **Explore the Data**: Run section 1-2 to understand data structure
2. **Review EDA**: Check visualizations in section 6
3. **Experiment**: Modify cells to answer your own questions
4. **Learn**: Study the code and understand each step

---

**Need Help?**
- Check [README.md](README.md) for project overview
- Review cell comments in notebook
- Check error messages carefully
- Google the error message

**Happy Learning! 🎉**
