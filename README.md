# 🇮🇳 India Unemployment Analysis (2000–2026)

End-to-end data analysis project studying unemployment trends across 30 Indian states,
130+ cities, and 24 years — with a focus on COVID-19, Demonetisation, and the 2008 GFC.

---

## 📁 Repository Structure

```
Unemployment analysis/
│
├── 1_Dataset and Cleaning/
│   ├── india_unemployment.csv               # Raw dataset (79,292 rows × 37 columns)
│   ├── Cleaned_india_unemployment.csv       # Cleaned dataset (post-processing)
│   └── data_loading_and_cleaning.ipynb      # Data cleaning notebook
│
├── 2_Exploratory Data Analysis/
│   ├── EDA.ipynb                            # EDA notebook
│   └── fig1_overview.png                    # Overview dashboard
│
├── 3_Covid Analysis/
│   ├── Covid_Analysis.ipynb                 # COVID-19 impact notebook
│   ├── fig2_covid_impact.png                # COVID shock & recovery
│   └── fig3_economic_shocks.png             # GFC, Demonetisation, COVID
│
├── 4_Trends Analysis/
│   ├── Trends.ipynb                         # Seasonal & demographic trends notebook
│   ├── fig4_seasonal_trends.png             # Seasonality heatmap & rolling mean
│   ├── fig5_demographics.png                # Age, gender, education, LFPR
│   └── fig6_regional.png                    # Zone & state-level analysis
│
├── 5_Conclusion/
│   ├── Correlation Analysis and Conclusion.ipynb   # Correlations & policy insights
│   ├── fig7_correlations.png                # Correlation matrix & Okun's Law
│   └── fig8_education_paradox.png           # Graduate vs illiterate UR paradox
│
└── README.md
```

---

## 📊 Dataset Overview

| Property | Details |
|---|---|
| Rows | 79,292 |
| Columns | 37 |
| Coverage | Jan 2000 – Jun 2024 |
| States | 30 |
| Cities | 130+ |
| Zones | 6 (North, South, East, West, Central, Northeast) |

**Key columns:**
- `UR_Overall`, `UR_Male`, `UR_Female` — gender-wise unemployment rates
- `UR_Youth_15_29`, `UR_Adult_30_59` — age-group rates
- `UR_Agriculture`, `UR_Industry`, `UR_IT_Tech` — sector-wise rates
- `UR_Graduate_plus`, `UR_Illiterate` — education-level rates
- `GDP_Growth_Rate`, `Inflation_CPI`, `Avg_Monthly_Income` — macro indicators
- `COVID_Period`, `Demonetisation`, `GFC_Period` — economic shock flags

---

## 🔧 Data Cleaning

- Removed **176 duplicate rows**
- Resolved **15,000+ missing values** via group-wise linear interpolation
- Clipped unemployment rates to `[0, 55]` range
- Parsed and sorted dates; fixed integer dtypes for Year and Month
- Engineered 4 derived columns:
  - `Gender_Gap` — Female minus Male UR
  - `Youth_Premium` — Youth UR minus Overall UR
  - `Edu_Gap` — Graduate UR minus Illiterate UR
  - `Urban_Rural_Gap` — Rural minus Urban UR

---

## 📈 Analysis Sections

### 1. Overview Dashboard
- National unemployment trend (2000–2024) with smoothed trendline
- KPI cards: Pre-COVID avg, COVID peak, latest rate, recovery delta
- Gender comparison and zone-wise boxplot
- Sector bar chart: Pre-COVID vs COVID peak vs Post-COVID

### 2. COVID-19 Impact
- Phase-wise statistics: Pre-COVID → Lockdown → Recovery → 2nd Wave → 2023+
- National UR surged from **8.9% to ~27%** during April 2020 lockdown (+18 pp)
- Demographic vulnerability ranking during COVID peak
- Urban vs Rural divergence during and after lockdown

### 3. All Economic Shocks
- Side-by-side comparison: **2008 GFC**, **2016 Demonetisation**, **2020 COVID-19**
- Demonetisation caused a 3–4 pp spike in cash-dependent informal sectors
- GFC recovery took ~2 years; COVID recovery was faster but uneven

### 4. Seasonal Trends
- Monthly seasonality bar chart (excluding COVID distortion)
- Unemployment peaks in **March**, troughs in **October** (agricultural cycle)
- Annual average bar chart highlighting shock years
- Month × Year heatmap and 12-month rolling mean ± std deviation

### 5. Demographics
- Youth (15–29) unemployment runs **~10–12 pp above** the overall rate
- Female LFPR (~22%) among Asia's lowest; widens sharply during COVID
- Age-group comparison: Youth vs Prime-Age vs Senior

### 6. Regional Analysis
- Zone-level time series across all 6 zones
- State-wise average unemployment ranking (best to worst)

### 7. Correlation Analysis
- Correlation matrix across 11 macro and unemployment variables
- Okun's Law scatter (GDP vs UR) with OLS fit — normal vs shock periods marked

### 8. Education Paradox
- **Graduate UR consistently exceeds Illiterate UR** by 5+ pp
- Reflects demand-supply mismatch in formal jobs — a uniquely Indian structural issue
- Validated across Pre-COVID, COVID peak, and Post-COVID phases

---

## 💡 Key Findings

| Finding | Value |
|---|---|
| Pre-COVID avg UR | ~8–9% |
| COVID peak UR (Apr 2020) | ~25–27% |
| Post-COVID avg UR (2023+) | ~8–9% |
| Female–Male gap | +4–5 pp |
| Youth premium | +10–12 pp |
| Rural–Urban gap | +2–3 pp |
| Graduate vs Illiterate UR | Graduates higher (paradox) |
| GDP–UR correlation | r ≈ −0.4 |

---

## 🏛️ Policy Recommendations

1. **Youth** — Scale Skill India, expand apprenticeships, incentivise MSME hiring
2. **Women** — Subsidised childcare, MUDRA loans, flexible work norms
3. **Education** — Align curricula with industry demand; expand vocational pathways
4. **Rural** — Increase MGNREGA funding; develop post-harvest value chains
5. **Informal sector** — Social protection and digital infrastructure before policy shocks
6. **COVID resilience** — Portable unemployment benefits for informal workers

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Base plotting |
| Seaborn | Statistical visualisations |
| SciPy | Correlation, OLS regression |
| Jupyter Notebook | Interactive analysis environment |

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/vishesh1603/india-unemployment-analysis.git
cd india-unemployment-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn scipy jupyter

# Launch the notebook
jupyter notebook India_Unemployment_Analysis.ipynb
```

---

## 📌 Note

This project uses a **synthetic dataset** modelled after real-world India unemployment
patterns (CMIE, PLFS, NSO-style structure). All economic shocks, demographic ratios,
and macro correlations are calibrated to reflect realistic trends — suitable for
academic, portfolio, and analytical practice purposes.

---

## 👤 Author

**Vishesh Chaturvedi**  
B.Tech CSE — Maharishi Dayanand University  
B.Sc Data Science — IIT Madras  
[linkedin.com/in/vishesh-chaturvedi1603-2718b12a3](https://www.linkedin.com/in/vishesh-chaturvedi1603-2718b12a3)
