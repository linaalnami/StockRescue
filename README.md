# 📦 StockRescue

An AI inventory agent for small multi-branch retailers. Every morning it forecasts 7-day demand for each product in each branch and writes a short report in Arabic: what to **transfer** between branches, what to **order** from the supplier, and what to **discount**. The owner just clicks "Approve".

**Try it live:** https://stockrescue-hypersall.streamlit.app

## 📸 Screenshots
<img width="2120" height="920" alt="home" src="https://github.com/user-attachments/assets/67bdaa14-b021-412d-876e-556f67dca424" />
<img width="2098" height="1388" alt="product" src="https://github.com/user-attachments/assets/a9125cc6-63f4-4c2c-8458-4d1c2cbc7363" />


## ✨ Features
- **Morning report:** what will run out, and today's suggestions.
- **Product status:** running low, thriving, slow-moving, dead stock.
- **Approve-only actions:** transfer, order or discount. Nothing runs without your OK.

## 🧠 How it works
- Demand forecast with **Chronos-Bolt** (`forecast.ipynb` → `forecasts.csv`).
- The agent calls 3 tools first, then writes the report via **Groq** (`gpt-oss-120b`) with a light Saudi touch.
- Every number comes from the code and is checked before it is shown.

## 📊 Results
- Forecast is **13.8% more accurate** than the 28-day average (error 29.7% → 25.6% over 2,400 tests).
- **80.8%** of real sales fell inside the forecast range.
- **0%** invented numbers across 12 agent reports.
- **100%** of urgent products were mentioned in the report.

> Note: the data is synthetic (from Kaggle), tested on "Hyper Sall" with 5 branches.

## 🌅 Brand
Two boxes and a transfer arrow, inspired by the colors of **sunrise**, the moment the owner opens the app before the branches open.

| Color | Hex |
|---|---|
| Espresso | `#1C1310` |
| Sunset violet | `#7B5CE0` |
| Pink | `#E0577F` |
| Amber | `#F2A65A` |

Font: **IBM Plex Sans Arabic** (Medium for titles, Regular for text).

## 🚀 Run locally
1. `pip install -r requirements.txt`
2. Add your key in `.streamlit/secrets.toml`:
   `GROQ_API_KEY = "your-key"`
3. `streamlit run app.py`

## 👥 Team
## 👥 Team
- [Layan Almashhour](https://github.com/LayanAlmashhourCodes)
- [Areej Alassiri](https://github.com/AryjAlassiri)
- [Sarah Mohammed](https://github.com/sara-mohamedQ)
- [Lina Alnami](https://github.com/linaalnami)

