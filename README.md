<div align="center">

# 📊 India Unemployment Analysis

**Exploratory data analysis of unemployment trends across Indian states — with a focus on the devastating impact of the COVID-19 lockdown on the Indian labour market.**

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-5.20+-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](dashboard/Unemployment_Dashboard.pbix)
[![License: MIT](https://img.shields.io/badge/License-MIT-a78bfa.svg)](LICENSE)

</div>

---

## 📸 Dashboard Preview

| Overview | State Analysis |
|:--------:|:--------------:|
| ![Overview](screenshots/overview.jpeg) | ![State Analysis](screenshots/state_analysis.jpeg) |

| Rural vs Urban | Zone View |
|:--------------:|:---------:|
| ![Rural vs Urban](screenshots/rural_urban.jpeg) | ![Zone View](screenshots/zone_view.jpeg) |

![Deep Dive](screenshots/deep_dive.jpeg)

---

## 🔑 Key Finding

> India's national average unemployment rate spiked from **~7–8%** (pre-COVID) to **~24%** in April 2020 — just weeks after the nationwide lockdown began on **25 March 2020**. Urban areas were hit harder than Rural areas, and states like **Tripura**, **Haryana**, and **Jharkhand** showed the highest overall rates.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📈 **Trend Analysis** | Monthly unemployment rate from May 2019 to Nov 2020 |
| 🏛️ **State Comparison** | All 28 states ranked by average unemployment rate |
| 🔴 **COVID Impact** | Pre vs Post lockdown comparison per state |
| 🏙️ **Rural vs Urban** | Side-by-side breakdown of area-wise unemployment |
| 🌍 **Zone Analysis** | North / South / East / West / Northeast zone trends |
| 🔬 **Labour Market** | Labour participation rate + employed count deep dive |
| 📊 **Power BI Dashboard** | 5-page interactive dashboard with dark theme |

---

## 📁 Project Structure

```
Unemployment-Analysis-with-Python/
│
├── dashboard/
│   └── Unemployment_Dashboard.pbix     # 5-page Power BI dashboard
│
├── screenshots/
│   ├── overview.jpeg
│   ├── state_analysis.jpeg
│   ├── rural_urban.jpeg
│   ├── zone_view.jpeg
│   └── deep_dive.jpeg
│
├── Unemployment_Analysis_with_python.ipynb  # EDA notebook
├── Unemployment in India.csv                # Dataset 1 (768 rows, 28 states)
├── Unemployment_Rate_upto_11_2020.csv       # Dataset 2 (267 rows, with lat/lon)
│
├── requirements.txt
├── .gitignore
├── .gitattributes
└── README.md
```

---

## 📊 Dashboard Pages

| Page | Charts | Key Insight |
|------|--------|-------------|
| **Overview** | KPI cards + trend line + Rural/Urban donut | National avg spiked to 24% in Apr 2020 |
| **State Analysis** | State rankings + Pre vs Post COVID bars | Tripura & Haryana most affected |
| **Rural vs Urban** | Trend lines + state-wise grouped bars | Urban hit harder than Rural |
| **Zone View** | Zone bar chart + zone trend lines | North zone had highest unemployment |
| **Deep Dive** | LPR trend + Employed count + state LPR | Labour participation dropped sharply |

---

## 📂 Datasets

| Dataset | Rows | Period | Source |
|---------|:----:|--------|--------|
| Unemployment in India | 768 | May 2019 – Nov 2020 | CMIE via Kaggle |
| Unemployment Rate upto 11/2020 | 267 | Jan – Oct 2020 | CMIE via Kaggle |

**Features:**
- `Region` — Indian state name
- `Date` — Monthly observation date
- `Estimated Unemployment Rate (%)` — Key metric
- `Estimated Employed` — Number of employed persons
- `Estimated Labour Participation Rate (%)` — % of working-age population active
- `Area` — Rural / Urban
- `Zone` — North / South / East / West / Northeast *(Dataset 2 only)*
- `latitude / longitude` *(Dataset 2 only)*

---

## 🚀 Run the Notebook Locally

```bash
# 1. Clone
git clone https://github.com/kananiisha/Unemployment-Analysis-with-Python.git
cd Unemployment-Analysis-with-Python

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch notebook
jupyter notebook Unemployment_Analysis_with_python.ipynb
```

---

## 📓 Notebook Contents

1. **Data Loading & Cleaning** — handling nulls, fixing date types, renaming columns
2. **EDA — Unemployment Rate** — national trend, state-wise distribution
3. **COVID-19 Impact** — pre vs post lockdown comparison
4. **Rural vs Urban Analysis** — area-wise breakdown
5. **Labour Participation Rate** — correlation with unemployment
6. **Zone Analysis** — regional patterns across India
7. **Key Findings & Conclusions**

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.9+ | Core language |
| Pandas | Data loading, cleaning, transformation |
| NumPy | Numerical operations |
| Matplotlib + Seaborn | Static visualizations in notebook |
| Plotly | Interactive charts in notebook |
| Power BI | 5-page interactive dashboard |
| Jupyter Notebook | EDA environment |

---

## 📄 License

[MIT License](LICENSE) — free to use and modify.

---

<div align="center">

**Built with ❤️ using Python + Power BI**

[📓 Notebook](Unemployment_Analysis_with_python.ipynb) &nbsp;·&nbsp;
[📊 Dashboard](dashboard/Unemployment_Dashboard.pbix) &nbsp;·&nbsp;
[🐛 Issues](https://github.com/kananiisha/Unemployment-Analysis-with-Python/issues)

</div>
