# Electricity Consumption Analysis and Demand Prediction (Uttarakhand, India)

A student-level Data Science project analyzing daily electricity consumption patterns in **Uttarakhand, India** (`2013–2024`) and building leak-free next-day and multi-step demand forecasting models evaluated against simple baselines.

## Dataset & Source
* **Official Source:** [Zenodo Record 14983362 — Daily electricity demand data for Indian states (2014–2024)](https://zenodo.org/records/14983362) (CC BY 4.0; derived from Grid-India / POSOCO daily reports, compiled by Kieran Hunt & Hannah Bloomfield).
* **Raw Data (`data/raw/`):**
  * `corrected_daily_energy_met_MU.csv` — daily electricity supplied in Million Units (`MU` / GWh)
  * `corrected_peak_met_MW.csv` — daily peak power supplied (`MW`)
  * `peak_unmet_MW.csv` — daily peak power deficit (`MW`)
  * `Uttarakhand.csv` — daily min/mean/max temperature, dewpoint, wind components, solar radiation, cloud cover, and UTCI
* **Cleaned Data (`data/processed/`):** `uttarakhand_daily_cleaned.csv` (`4,045` continuous daily rows from `2013-03-31` to `2024-04-26`, with `154` short-gap imputed days flagged via `is_demand_imputed`).

## Project Structure

```text
.
├── data/
│   ├── raw/                  # Original Zenodo CSV files
│   └── processed/            # Cleaned Uttarakhand daily dataset
├── figures/                  # Exported EDA, forecast, residual, and interval plots
├── notebooks/
│   └── 01_electricity_analysis_and_forecasting.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Key Verified Results (Observed Test Period: `2022-09-02` to `2024-04-26`, `600` Observed Days)
* **Daily Energy Supplied (`energy_met_MU`):** `Ridge (alpha=1.0)` (23 features) achieved **`MAE = 1.297 MU`**, **`RMSE = 2.003 MU`**, and **`MAPE = 3.273%`** — outperforming `HistGradientBoosting` (`1.462 MU`), `RandomForest` (`1.482 MU`), `Naive (t-1)` (`1.792 MU`), and `Seasonal Naive (t-7)` (`2.609 MU`).
* **Holiday & Thermal Features (`27` features):** Reduced Test RMSE from `2.003` to **`1.941 MU`** (`MAE = 1.343 MU`), trimmed festival over-predictions, and beat `Naive (t-1)` across all 5 expanding walk-forward CV folds (`MAE = 1.417 ± 0.106 MU` vs. `1.787 ± 0.070 MU`).
* **Daily Peak Power (`peak_met_MW`):** `Ridge (alpha=1.0)` achieved **`MAE = 69.296 MW`**, **`RMSE = 92.477 MW`**, and **`MAPE = 3.435%`** (vs. `Naive (t-1)` `92.807 MW`).
* **Uncertainty Bounds:** Validation-calibrated **90% conformal intervals** (`± 2.72 MU`) achieved **`89.17%`** empirical coverage on the Test set.

## Setup Instructions (Windows PowerShell)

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
