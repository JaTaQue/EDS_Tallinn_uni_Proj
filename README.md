# Home Energy Management System (HEMS) — ITS8080 Semester Project

**Author:** Jaime Tarazona Querol (`266056IV`)  
**Course:** ITS8080 — Energy Data Science, Tallinn University of Technology (TalTech)

This repository contains the complete data science workflow for an individual household energy dataset (`266056`), progressing from exploratory analysis and data cleaning to feature engineering, statistical/ML demand forecasting, and 24-hour MILP battery storage optimization.

---

## Repository Structure

```text
.
├── 266056/                     # Individual household datasets (training, forecast, optimization)
├── task1_intro.ipynb           # Task 1: Data dictionary, multi-day plots, digitalization & solar data
├── Task2.ipynb                 # Task 2: Additive classical decomposition, typical profiles, variance share
├── Task4.ipynb                 # Task 4: Visualisations & deliberately misleading histogram comparison
├── Task5FB.ipynb               # Task 5: Missingness mechanisms (MCAR/MAR/MNAR) & imputation comparison
├── Task6.ipynb                 # Task 6: Distributions, transformations, leak-free features & ranking
├── Task7.ipynb                 # Task 7: Temporal split, 7-day walk-forward protocol & naive baselines
├── Task8.ipynb                 # Task 8: Stationarity (ADF), ACF/PACF, AR(1), SARIMA & SARIMAX (+temp_lag24)
├── Task9.ipynb                 # Task 9: Random Forest vs. Linear Regression & 12-step feature ablation
├── Task10.ipynb                # Task 10: 7-day rolling forecast (SARIMAX, Task 9 RF, Direct 24-model RF) & 80% PIs
├── Task11.ipynb                # Task 11: 24h MILP HEMS optimization, PV_low vs. PV_high, forecast-error cost & RMSE counterexample
├── export_env.ipynb            # Utility notebook to export the active Python environment to requirements.txt
├── requirements.txt            # Pinned Python dependencies
└── README.md                   # Project overview & reproduction instructions
```

*(Note: Task 3 is the conceptual Data Science Lifecycle project plan included in the PDF report.)*

---

## Setup & Reproduction

All notebooks use **relative paths** (`266056/...`), **UTC timestamps** (`00:00–23:00 UTC`), and fixed random seeds (`SEED = 42`) so they run top-to-bottom in a clean Python environment.

### 1. Create a virtual environment and install dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Run the notebooks
Launch Jupyter or VS Code using the `.venv` kernel and run notebooks in order (`task1_intro.ipynb` → `Task11.ipynb`):
```bash
jupyter notebook
```

> **Note on Dependencies Between Notebooks:**  
> `Task9.ipynb` exports the best walk-forward Random Forest model (`walk_forward_forest_model[lag24, hour_sin, hour_cos, temp_lag24, hdd_lag24].joblib`), which is loaded directly by `Task10.ipynb` and `Task11.ipynb`. Run `Task9.ipynb` before `Task10.ipynb` and `Task11.ipynb` if the `.joblib` file is not already present.

### 3. Regenerate `requirements.txt` (optional)
Run [export_env.ipynb](export_env.ipynb) from your active Jupyter kernel to snapshot either the core project packages (`requirements.txt`) or the full environment (`requirements_full.txt`).
