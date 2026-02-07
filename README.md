# Global Healthy Diet Cost Analysis (2017–2024)

**The Economics of a Healthy Diet: Global Cost Trends (2017–2024)**

Exploratory data analysis, panel regression, forecasting, and scenario analysis of global healthy diet costs across 175 countries and 4 regions.

---

## Data Source & Credits

**Dataset:** [Price of Healthy Diet (Clean)](https://www.kaggle.com/datasets/hassanjameelahmed/price-of-healthy-diet-clean)  
**Dataset owner:** [Hassan Jameel Ahmed](https://www.kaggle.com/hassanjameelahmed)  

*This project uses the cleaned healthy diet cost dataset published on Kaggle. All analysis and insights are derived from this dataset.*

---

## Repository Contents

| File | Description |
|------|-------------|
| `Global_Healthy_Diet_Cost_EDA.ipynb` | Comprehensive exploratory data analysis: distributions, trends, regional disparities, volatility |
| `Global_Healthy_Diet_Forecasting.ipynb` | Panel regression (Pooled OLS, FE, RE), Hausman test, forecasting to 2030, scenario analysis |
| `price_of_healthy_diet_clean.csv` | Source dataset (1,379 rows × 11 columns) |
| `healthy_diet_forecast_scenarios.csv` | Exported forecast outputs by scenario (Baseline, Optimistic, Pessimistic, Policy Intervention) |

---

## Key Highlights

- **EDA:** 175 countries, 4 regions (Africa, Americas, Asia, Europe), 2017–2024
- **Panel models:** Fixed Effects preferred (Hausman test); significant upward cost trend
- **Forecasts:** Projections to 2030 using linear, log-linear, and panel FE methods
- **Scenarios:** Baseline, Optimistic (50% growth), Pessimistic (150% growth), Policy Intervention
- **Affordability risk:** Top 20 at-risk countries identified; threshold analysis at $3.00 PPP/day

---

## Requirements

- Python 3.9+
- `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`
- `statsmodels`, `linearmodels`, `scikit-learn`, `plotly`

*(The Forecasting notebook auto-checks and installs missing packages.)*

---

## License

Analysis notebooks: MIT-style. Dataset: see [Kaggle dataset license](https://www.kaggle.com/datasets/hassanjameelahmed/price-of-healthy-diet-clean).
