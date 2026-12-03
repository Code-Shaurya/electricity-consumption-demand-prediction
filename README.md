# Electricity Consumption Analysis and Demand Prediction (Uttarakhand, India)

A Data Science project analyzing **11+ years** of daily electricity consumption and weather patterns in **Uttarakhand, India** (`2013–2024`), and building leak-free **next-day** and **multi-step** demand forecasting models evaluated against simple baselines.

> **Highlights (`600` Observed Test Days: `2022-09-02` to `2024-04-26`)**
> * **Best 1-Day `energy_met_MU` Model:** `Ridge (alpha=1.0)` — **`MAE = 1.297 MU`**, **`RMSE = 2.003 MU`**, **`MAPE = 3.273%`** (`+27.61%` MAE improvement over `Naive (t-1)`)
> * **Holiday + Thermal Features (`27` features):** Cut Test `RMSE` to **`1.941 MU`** and beat `Naive (t-1)` across **all 5** expanding walk-forward CV folds (`MAE = 1.417 ± 0.106 MU`)
> * **Daily Peak Power (`peak_met_MW`):** `Ridge (alpha=1.0)` — **`MAE = 69.296 MW`**, **`RMSE = 92.477 MW`**, **`MAPE = 3.435%`**
> * **Uncertainty Quantification:** Validation-calibrated **90% conformal intervals** (`± 2.72 MU`) achieved **`89.17%`** empirical Test coverage

---

## Visual Showcase

### 1. Long-Term Electricity Demand Over Time (`2013–2024`)
Annual mean consumption climbed from `31.09 MU` (`2013`) to `42.29 MU` (`2023`), with a sharp lockdown dip in `2020` (`34.70 MU`) and recurring seasonal waves.

![Uttarakhand Daily Electricity Consumption Over Time](figures/01_timeseries_overview.png)

---

### 2. Monthly Seasonality & Day-of-Week Profiles
Demand follows a **dual-season** pattern—peaking in summer (**June** `41.12 MU`) with a secondary winter rise (**January** `38.62 MU`)—while **Sunday** averages (`35.17 MU`) sit below Monday–Saturday (`36.85–37.61 MU`).

![Monthly and Day-of-Week Electricity Consumption](figures/03_monthly_and_weekly_profiles.png)

---

### 3. Temperature Sensitivity (U-Shaped Heating & Cooling Curve)
Both cold winter days and warm summer days lift electricity demand, explaining why linear temperature correlation (`0.260`) is modest despite strong thermal sensitivity.

![Temperature vs Daily Energy Met](figures/04_temperature_vs_demand.png)

---

### 4. Held-Out Test Forecast: Actual vs. Predicted (`2022-09-02` to `2024-04-26`)
`Ridge (alpha=1.0)` tracks daily and seasonal swings closely across unseen 2022–2024 demand levels, with the largest misses coinciding with sharp single-day drops (such as major festival dates).

![Actual vs Predicted Daily Energy Met](figures/06_actual_vs_predicted_test.png)

---

### 5. Forecast Uncertainty & Multi-Step Horizon Backtest
Adding Uttarakhand/India holiday and thermal degree-day features with Validation-calibrated **90% conformal intervals** (`± 2.72 MU`) achieved **`89.17%`** Test coverage, while a 7-day recursive demand + holiday + calendar backtest shows error scaling from `1.388 MU` (Day `+1`) to `2.621 MU` (Day `+7`).

![Enhanced Ridge Forecast with 90% Conformal Intervals](figures/10_forecast_with_intervals.png)

![Multi-Step Recursive Forecast Error (1 to 7 Days)](figures/09_multistep_horizon_error.png)

---

## Dataset & Source
* **Official Source:** [Zenodo Record 14983362 — Daily electricity demand data for Indian states (2014–2024)](https://zenodo.org/records/14983362) (CC BY 4.0; derived from **Grid-India / POSOCO** daily reports, compiled by Kieran Hunt & Hannah Bloomfield).
* **Raw Files (`data/raw/`):**
  * `corrected_daily_energy_met_MU.csv` — daily electricity supplied in Million Units (`MU` / GWh)
  * `corrected_peak_met_MW.csv` — daily peak power supplied (`MW`)
  * `peak_unmet_MW.csv` — daily peak power deficit (`MW`)
  * `Uttarakhand.csv` — daily min/mean/max temperature, dewpoint, wind components, solar radiation, cloud cover, and UTCI
* **Cleaned Dataset (`data/processed/uttarakhand_daily_cleaned.csv`):** `4,045` continuous daily rows (`2013-03-31` to `2024-04-26`), with `154` short-gap imputed days (`3.81%`) explicitly tracked via `is_demand_imputed` and excluded from evaluation metrics.

---

## Model Comparison (Observed Test Days: `600`)

### Daily Energy Supplied (`energy_met_MU`)
| Model | MAE (MU) | RMSE (MU) | MAPE (%) |
| :--- | :---: | :---: | :---: |
| **`Ridge (orig 23 feat, alpha=1.0)`** | **`1.297`** | `2.003` | **`3.273%`** |
| **`Ridge (27 feat w/ holidays + thermal)`** | `1.343` | **`1.941`** | `3.341%` |
| `HistGradientBoosting (27 feat)` | `1.438` | `2.015` | `3.521%` |
| `RandomForest (27 feat)` | `1.474` | `2.110` | `3.644%` |
| `Baseline: Naive (t-1)` | `1.792` | `2.588` | `4.475%` |
| `Baseline: Seasonal Naive (t-7)` | `2.609` | `3.701` | `6.519%` |

### Daily Peak Power (`peak_met_MW`)
| Model | MAE (MW) | RMSE (MW) | MAPE (%) |
| :--- | :---: | :---: | :---: |
| **`Ridge (alpha=1.0)`** | **`69.296`** | **`92.477`** | **`3.435%`** |
| `HistGradientBoosting (lr=0.03, depth=6)` | `73.822` | `97.847` | `3.609%` |
| `RandomForest (depth=10)` | `76.894` | `103.284` | `3.778%` |
| `Baseline: Naive (t-1)` | `92.807` | `124.985` | `4.587%` |
| `Baseline: Seasonal Naive (t-7)` | `126.420` | `167.426` | `6.273%` |

---

## Project Structure

```text
.
├── data/
│   ├── raw/                  # Original Zenodo CSV files
│   └── processed/            # Cleaned Uttarakhand daily dataset
├── figures/                  # All 10 exported EDA, forecast, residual, and interval plots
├── notebooks/
│   └── 01_electricity_analysis_and_forecasting.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup & Reproduce (Windows PowerShell)

```powershell
# 1. Create a virtual environment
python -m venv .venv

# 2. Activate the virtual environment
.\.venv\Scripts\Activate.ps1

# 3. Install required packages
pip install -r requirements.txt

# 4. Launch Jupyter Notebook
jupyter notebook
```
