# 📊 VaR & ES Risk Dashboard — Capstone Project

## Comparative Analysis of Value-at-Risk (VaR) and Expected Shortfall (ES)  
### with Backtesting under Stress Market Conditions + ML Extension

---

## 📁 File Structure

```
capstone/
├── var_es_capstone.ipynb       ← Original 6-phase notebook (your work)
├── var_es_ml_extension.ipynb   ← Phase 7: All 4 ML algorithms
├── app.py                      ← Streamlit deployment app
├── requirements.txt            ← Python dependencies
└── README.md                   ← This file
```

---

## 🤖 ML Algorithms Added

| Algorithm | File | Task |
|-----------|------|------|
| LSTM Neural Network | `var_es_ml_extension.ipynb` | Predict next-day VaR & ES |
| XGBoost Quantile Regression | Both files | Direct 1st-percentile VaR |
| Isolation Forest | Both files | Auto-detect stress regimes |
| Random Forest Classifier | Both files | Predict Basel traffic light zone |

---

## 🚀 Local Setup

### Step 1 — Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 2 — Run the Streamlit App
```bash
streamlit run app.py
```

The app opens at **http://localhost:8501**

### Step 3 — Run the ML Notebook
Open `var_es_ml_extension.ipynb` in Jupyter/Colab **after** running all 6 phases
of `var_es_capstone.ipynb` (so that `returns`, `all_rolling`, `df_backtest`,
`df_point` exist in the kernel).

---

## ☁️ Free Cloud Deployment

### Option A — Streamlit Community Cloud (Recommended, Free)

1. Push your project to a public GitHub repository:
   ```
   GitHub repo structure:
   ├── app.py
   ├── requirements.txt
   └── (other files)
   ```

2. Go to **https://share.streamlit.io**

3. Sign in with GitHub → click **"New app"**

4. Select your repo, branch (`main`), and set **Main file path** = `app.py`

5. Click **Deploy** — your app gets a public URL like:
   `https://your-name-var-es-dashboard.streamlit.app`

> ⚠️ **Note on TensorFlow on Streamlit Cloud:** TF is large (~500MB).
> The ML notebook LSTM is for local/Colab use. The Streamlit app uses
> XGBoost + scikit-learn only (no TF), so it deploys cleanly.

### Option B — Google Colab (for the notebook)

1. Upload `var_es_ml_extension.ipynb` to Google Drive
2. Open in Colab
3. Run the install cell first, then all cells in order
4. Colab provides free GPU which speeds up LSTM training

### Option C — Render.com (Free tier)

1. Push to GitHub
2. Go to **https://render.com** → New → Web Service
3. Connect your repo
4. Set:
   - **Build command:** `pip install -r requirements.txt`
   - **Start command:** `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`
5. Deploy — free URL provided

---

## 🎯 App Features

| Tab | Content |
|-----|---------|
| Phase 1: Data | Return time series, distributions, descriptive stats |
| Phase 2: VaR & ES | Point estimates — all 4 methods, both confidence levels |
| Phase 3: Rolling | Time-varying risk with crisis shading |
| Phase 4: Backtest | Kupiec POF, Christoffersen, Basel Traffic Light heatmap |
| Phase 5: Stress | VaR vs ES vs Max Loss during GFC/COVID/Rate Hike |
| Phase 6: Analysis | Correlation, QQ plots, ES-VaR gap chart |
| ML Models | XGBoost VaR, Isolation Forest stress detection, RF classifier |

---

## 🔧 Configuration

All parameters are adjustable in the **sidebar**:
- Asset selection (preset + custom tickers)
- Date range
- Confidence level: 90% / 95% / 99%
- Rolling window: 100–500 days
- ML model toggles

---

## 📚 References

- Artzner, P. et al. (1999). *Coherent Measures of Risk*. Mathematical Finance.
- BCBS (2016). *Minimum capital requirements for market risk (FRTB)*. Basel III.
- McNeil, A. & Frey, R. (2000). *Estimation of tail-related risk measures*.
- Kupiec, P. (1995). *Techniques for verifying the accuracy of risk measurement models*.
- Christoffersen, P. (1998). *Evaluating interval forecasts*. International Economic Review.
