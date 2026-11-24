# Global Weather Analysis & Predictive Modeling Pipeline (2016–2025)

An end-to-end data science and machine learning pipeline analyzing 10 years of daily meteorological data (**73,060 records**) across **20 global cities** spanning six continents. Built on historical reanalysis data from the Open-Meteo Archive API, this project covers statistical auditing, leakage-free preprocessing, geospatial exploratory analysis, supervised regression and classification modeling, and time-series feature engineering.

---

## How to Run the Notebook

### 1. Prerequisites
Install Python 3.9+ along with the required scientific and visualization libraries:

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn folium requests jupyter
```

### 2. Download & Data Setup
1. Download `Weather_Final.ipynb` to your working directory.
2. Choose one of the two execution modes below:

* **Option A — Fast Offline Execution (Recommended for Evaluators):**
  Create a folder named `contents` in the same directory as `Weather_Final.ipynb` and place `weather_data.csv` inside it (`contents/weather_data.csv`). When executed, the notebook automatically detects the local file, verifies its integrity, and bypasses live API requests.
* **Option B — Live API Extraction:**
  Leave the `contents` folder empty (or omit it). The notebook will automatically query the Open-Meteo Historical Weather Archive API across all 20 cities (`2016-01-01` to `2025-12-31`, `timezone="auto"`) with built-in rate-limit handling and save the raw dataset locally.

### 3. Execute End-to-End
Open `Weather_Final.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and select **Restart & Run All** to reproduce all cleaned datasets, evaluation tables, static figures, and interactive HTML maps.

---

## Core Project Features & Technical Scope

### 1. Multi-Continental Dataset & Integrity Auditing
* **Scale & Coverage:** 20 geographically diverse cities across North America, South America, Europe, Africa, Asia, and Oceania (`73,060` daily rows; `3,653` days per city).
* **Rich Attribute Schema:** Combines continuous meteorological metrics (max/min/mean temperature, precipitation, rain, precipitation hours, wind speed, solar radiation), categorical metadata (city, country, climate zone, hemisphere), and derived calendar features (`year`, `month`, `day`, `day_of_year`, and hemisphere-adjusted `season`).
* **Automated Validation:** Verifies zero date gaps (`max_gap_days = 1`), zero duplicate `(city, time)` keys, physical range bounds, and SHA-256 dataset checksums.

### 2. Leakage-Free Preprocessing & Feature Engineering
* **Strict Chronological Splitting:** Uses an **80:20 time-ordered train-test split per city** (`2016–2023` train, `2024–2025` test) before fitting any imputers, scalers, or transformers to prevent temporal data leakage.
* **Missingness Simulation & Imputation:** Introduces ~5% controlled missingness on a working dataset copy to benchmark and validate imputation quality via before-and-after distribution comparisons.
* **Dual Feature Scaling:** Applies and compares both **Min-Max Normalization** and **Z-Score Standardization** fitted strictly on training folds.
* **Distribution & Outlier Diagnostics:** Quantifies feature skewness with justified transformations and compares two outlier detection methods to distinguish genuine extreme weather events from anomalies.
* **Feature Selection:** Applies both **Forward Feature Selection** and **Backward Feature Elimination** across regression and classification tasks alongside per-city lagged features.

### 3. Exploratory Data Analysis & Geospatial Mapping
* **Statistical & Visual EDA:** Includes distribution histograms, city/season box plots, bivariate scatter plots, multi-year temperature trends, regional bar comparisons, and correlation heatmaps.
* **Interactive Folium Maps:** Generates interactive HTML maps visualizing global city coordinates, regional climate profiles, and spatial model prediction errors.

### 4. Supervised Machine Learning Tasks
* **Next-Day Temperature Forecasting (Regression):** Trains and compares **3 regression models** predicting next-day `temperature_2m_max` from prior-day weather features, evaluated using **MAE, MSE, RMSE, and $R^2$**, time-aware cross-validation, residual diagnostics, and before/after hyperparameter tuning.
* **Rainy Day Prediction (Classification):** Trains and compares **3 classification models** predicting binary rainfall (`precipitation_sum > 0`) while strictly excluding target-leaking variables (`precipitation_sum`, `rain_sum`, `precipitation_hours`, `weather_code`). Evaluated via **Accuracy, Precision, Recall, F1-Score, Confusion Matrix, ROC-AUC**, and class-imbalance analysis.

### 5. Advanced Time-Series Techniques (Before-and-After Validated)
* **Cyclical Temporal Encoding:** Transforms `day_of_year` and `month` into continuous sine/cosine pairs to preserve seasonal continuity across year boundaries.
* **Multi-Day Rolling Window Features:** Engineers per-city rolling means and standard deviations to capture short-term synoptic momentum, validated with direct pre- and post-engineering metric comparisons.

### 6. Methodological Transparency & Limitations
* Explicitly documents the distinction between **gridded meteorological reanalysis outputs** (ERA5/Open-Meteo) and direct point-source weather station measurements, detailing smoothing effects on localized extreme precipitation and microclimates.

## Data Attribution
Meteorological data provided by the **Open-Meteo Historical Weather API** under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.
