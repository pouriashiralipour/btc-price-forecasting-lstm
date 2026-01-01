# Time Series Forecasting with LSTM (Bitcoin Price Prediction)

Forecast **Bitcoin (BTC-USD)** daily closing price using deep learning models built with **Keras/TensorFlow**.  
The project demonstrates an end-to-end workflow: data collection from **Yahoo Finance**, exploratory analysis, model training, and evaluation.

> **Disclaimer**: This repository is for educational purposes and is **not** financial advice.

---

## ✅ What’s Inside
- Download BTC historical data using `yfinance` (Yahoo Finance)
- Exploratory data analysis (plots, correlations)
- Two predictive models:
  - **ANN (Dense Network)**
  - **LSTM (Recurrent Network)**
- Model evaluation with:
  - **R² score**
  - **MSE / MSLE**
  - **MAE**
- Reproducible notebook + Python script

---

## 📦 Dataset
The dataset contains daily OHLCV price data:

- `Open`, `High`, `Low`, `Close`, `Adj Close`, `Volume`
- Sample CSV included: `data.csv` (2852 rows, 7 columns)

Data source: Yahoo Finance via `yfinance` (symbol: `BTC-USD`).  
In the code, the dataset is downloaded and then saved to `data.csv` (update the path if needed). fileciteturn5file2L1-L18

---

## 🧠 Approach

### 1) Train/Test Split
The script splits features and target:
- **X**: all columns except `Close`
- **y**: `Close`

Then performs train/validation/test split. fileciteturn5file2L141-L175

### 2) Models

#### A) ANN (Dense Network)
Architecture (as implemented):
- Dense(45, ReLU)
- Dropout(0.3)
- Dense(60, Linear)
- BatchNormalization
- Dense(40, ReLU)
- Dense(1, Linear) fileciteturn5file2L181-L205

#### B) LSTM (Recurrent Network)
Architecture (as implemented):
- LSTM(128, return_sequences=True)
- LSTM(15)
- Dense(30)
- Dropout(0.25)
- Dense(1) fileciteturn5file2L312-L340

Both models are trained for **100 epochs**. fileciteturn5file2L214-L233

---

## 📊 Results (from the report)
The Persian report documents the following metrics for the two networks:

### ANN
- **R²**: 0.543  
- **MSE**: 1.861  
- **MAE**: 7175.270 fileciteturn5file1L1-L8

### LSTM
- **R²**: 0.458  
- **MSE**: 0.312  
- **MAE**: 5973.618 fileciteturn5file1L1-L8

> Note: The notebook/script also computes metrics using `sklearn` (including MSLE). fileciteturn5file2L250-L276

---

## 🗂️ Suggested Repository Structure
```text
.
├── data/
│   └── data.csv
├── notebooks/
│   └── v2_btc_models.ipynb
├── src/
│   └── v2_btc_models.py
├── reports/
│   └── time series forecasting with lstm.pdf
├── LICENSE
└── README.md
```

---

## ⚙️ Installation

### 1) Create venv
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate
```

### 2) Install requirements
```bash
pip install -U pip
pip install numpy pandas matplotlib seaborn plotly scikit-learn yfinance tensorflow keras
```

---

## ▶️ Usage

### Option A) Run the notebook
Open:
- `notebooks/v2_btc_models.ipynb`

### Option B) Run the script
```bash
python src/v2_btc_models.py
```

### Important Path Fix
The current script saves/reads `data.csv` using a Windows local path (e.g., `D:\Btc\data.csv`).  
Update it to a relative path like:
```python
btc_data.to_csv("data/data.csv")
df = pd.read_csv("data/data.csv")
```
(See the script section that writes/reads CSV.) fileciteturn5file2L52-L90

---

## 🔧 Improvements (optional, recommended)
If you want a more “true” time-series LSTM approach:
- build **sliding windows** (lookback = N days)
- scale numeric features (e.g., MinMaxScaler)
- use `TimeSeriesSplit` or walk-forward validation (instead of random split)
- add baseline models (ARIMA/Prophet) for comparison

---

## 📄 License
This project is licensed under **Apache-2.0** (see `LICENSE`). fileciteturn5file0

---

## 📬 Contact
**Pouria** — Backend (Django/DRF) & Flutter Developer  
LinkedIn: https://linkedin.com/in/pouriashiralipour  
Instagram: https://instagram.com/pouria.shirali
# Time Series Forecasting with LSTM (Bitcoin Price Prediction)

Forecast **Bitcoin (BTC-USD)** daily closing price using deep learning models built with **Keras/TensorFlow**.  
The project demonstrates an end-to-end workflow: data collection from **Yahoo Finance**, exploratory analysis, model training, and evaluation.

> **Disclaimer**: This repository is for educational purposes and is **not** financial advice.

---

## ✅ What’s Inside
- Download BTC historical data using `yfinance` (Yahoo Finance)
- Exploratory data analysis (plots, correlations)
- Two predictive models:
  - **ANN (Dense Network)**
  - **LSTM (Recurrent Network)**
- Model evaluation with:
  - **R² score**
  - **MSE / MSLE**
  - **MAE**
- Reproducible notebook + Python script

---

## 📦 Dataset
The dataset contains daily OHLCV price data:

- `Open`, `High`, `Low`, `Close`, `Adj Close`, `Volume`
- Sample CSV included: `data.csv` (2852 rows, 7 columns)

Data source: Yahoo Finance via `yfinance` (symbol: `BTC-USD`).  
In the code, the dataset is downloaded and then saved to `data.csv` (update the path if needed). fileciteturn5file2L1-L18

---

## 🧠 Approach

### 1) Train/Test Split
The script splits features and target:
- **X**: all columns except `Close`
- **y**: `Close`

Then performs train/validation/test split. fileciteturn5file2L141-L175

### 2) Models

#### A) ANN (Dense Network)
Architecture (as implemented):
- Dense(45, ReLU)
- Dropout(0.3)
- Dense(60, Linear)
- BatchNormalization
- Dense(40, ReLU)
- Dense(1, Linear) fileciteturn5file2L181-L205

#### B) LSTM (Recurrent Network)
Architecture (as implemented):
- LSTM(128, return_sequences=True)
- LSTM(15)
- Dense(30)
- Dropout(0.25)
- Dense(1) fileciteturn5file2L312-L340

Both models are trained for **100 epochs**. fileciteturn5file2L214-L233

---

## 📊 Results (from the report)
The Persian report documents the following metrics for the two networks:

### ANN
- **R²**: 0.543  
- **MSE**: 1.861  
- **MAE**: 7175.270 fileciteturn5file1L1-L8

### LSTM
- **R²**: 0.458  
- **MSE**: 0.312  
- **MAE**: 5973.618 fileciteturn5file1L1-L8

> Note: The notebook/script also computes metrics using `sklearn` (including MSLE). fileciteturn5file2L250-L276

---

## 🗂️ Suggested Repository Structure
```text
.
├── data/
│   └── data.csv
├── notebooks/
│   └── v2_btc_models.ipynb
├── src/
│   └── v2_btc_models.py
├── reports/
│   └── time series forecasting with lstm.pdf
├── LICENSE
└── README.md
```

---

## ⚙️ Installation

### 1) Create venv
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate
```

### 2) Install requirements
```bash
pip install -U pip
pip install numpy pandas matplotlib seaborn plotly scikit-learn yfinance tensorflow keras
```

---

## ▶️ Usage

### Option A) Run the notebook
Open:
- `notebooks/v2_btc_models.ipynb`

### Option B) Run the script
```bash
python src/v2_btc_models.py
```

### Important Path Fix
The current script saves/reads `data.csv` using a Windows local path (e.g., `D:\Btc\data.csv`).  
Update it to a relative path like:
```python
btc_data.to_csv("data/data.csv")
df = pd.read_csv("data/data.csv")
```
(See the script section that writes/reads CSV.) fileciteturn5file2L52-L90

---

## 🔧 Improvements (optional, recommended)
If you want a more “true” time-series LSTM approach:
- build **sliding windows** (lookback = N days)
- scale numeric features (e.g., MinMaxScaler)
- use `TimeSeriesSplit` or walk-forward validation (instead of random split)
- add baseline models (ARIMA/Prophet) for comparison

---

## 📄 License
This project is licensed under **Apache-2.0** (see `LICENSE`). fileciteturn5file0

---

## 📬 Contact
**Pouria** — Backend (Django/DRF) & Flutter Developer  
LinkedIn: https://linkedin.com/in/pouriashiralipour  
Instagram: https://instagram.com/pouria.shirali
