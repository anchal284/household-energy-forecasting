# Time-Series Analysis and Comparative Forecasting of Household Electricity Consumption
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24856317.svg)](https://doi.org/10.5281/zenodo.24856317)

## Research Paper
Kashyap, A. (2026). *Time-Series Analysis and Comparative Forecasting of Household Electricity Consumption: A Python-Based Case Study.* Zenodo. https://doi.org/10.5281/zenodo.24856317

**A Python-Based Data Science Technical Case Study**

## 📌 Overview

This project analyses historical household electricity consumption and compares five one-day-ahead forecasting models on daily data: three simple baselines (Naive, Seasonal Naive, Moving Average), one statistical model (ARIMA) and one machine learning model (Random Forest).

The study examines yearly and weekly consumption patterns, evaluates forecasting accuracy using three error metrics, and compares the models on computation time.

## 🎯 Research Objectives

- Analyse household electricity consumption patterns.
- Identify trends, seasonality and temporal variations.
- Compare statistical and machine learning forecasting models.
- Evaluate forecasting performance using MAE, RMSE and sMAPE.
- Examine which inputs matter most for prediction accuracy (Random Forest feature importance).
- Compare model accuracy and computational efficiency.

## 📂 Dataset

**Dataset:** Individual Household Electric Power Consumption
**Source:** UCI Machine Learning Repository

| Detail | Value |
|---|---|
| Observations | 2,075,259 one-minute readings |
| Period | December 2006 to November 2010 |
| Variable used | `Global_active_power` (kW) |

The dataset is not included in this repository because of its size. Download it here:
https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

## 🛠️ Technologies

- Python (Google Colab)
- Pandas, NumPy
- Matplotlib
- Statsmodels (ARIMA)
- Scikit-learn (Random Forest)

## ⚙️ Methodology

### 1. Data Preparation
- Combined `Date` and `Time` into a datetime index and kept `Global_active_power`.
- Short gaps (up to 2 consecutive minutes) were filled using time-based interpolation (104 values); remaining missing minutes were left as they are.
- Minute-level data was aggregated into daily consumption: mean power (kW) multiplied by 24 gives kWh per day.
- Days with fewer than 90% of expected minute readings (fewer than 1,296 of 1,440) were removed.
- This left 1,418 days out of a 1,440-day range. The 22 missing days (about 1.5%, in 7 separate gaps, longest 6 days) were filled with linear interpolation.
- Final series: 1,440 consecutive daily values, mean 26.19 kWh/day, range 4.17 to 79.56 kWh/day (before gap filling).

### 2. Exploratory Data Analysis
- Daily consumption line plot over the full period.
- Average consumption by month and by day of week.

### 3. Forecasting Setup
- Task: one-day-ahead forecasting (predict today's consumption from data up to yesterday).
- Chronological 80:20 split: 1,152 training days (17 Dec 2006 to 10 Feb 2010) and 288 test days (11 Feb to 25 Nov 2010).

### 4. Models

| Model | Category | Description |
|---|---|---|
| Naive | Baseline | Yesterday's value |
| Seasonal Naive | Baseline | Value from 7 days earlier |
| Moving Average | Statistical baseline | Mean of the previous 7 days |
| ARIMA(1,1,1) | Statistical | Fitted on training data only, then applied to the test period |
| Random Forest | Machine Learning | 100 trees, `random_state=42`; inputs: previous 7 days, day of week, month |

### 5. Evaluation
- MAE, RMSE and sMAPE on the same 288 test days for every model.
- Computation time (train and predict) for every model.

## 📊 Results

| Model | MAE (kWh) | RMSE (kWh) | sMAPE (%) | Time (sec) |
|---|---|---|---|---|
| Random Forest | 3.874 | 5.270 | 16.756 | 1.6905 |
| ARIMA | 4.007 | 5.503 | 17.248 | 0.4584 |
| Moving Average | 4.133 | 5.706 | 17.610 | 0.0034 |
| Naive | 4.584 | 6.508 | 18.473 | 0.0032 |
| Seasonal Naive | 5.881 | 7.919 | 25.358 | 0.0006 |

Full results are in `model_metrics.csv`. Timings may vary slightly between runs.

## 🔍 Key Findings

- **Yearly seasonality is strong:** average daily consumption is highest in December and January (about 35 kWh) and lowest in August (about 14 kWh). The yearly cycle repeats in each of the four years.
- **Weekly pattern is moderate:** Saturday and Sunday are higher (about 29 to 30 kWh) than weekdays (about 23.5 to 26 kWh); Thursday is the lowest.
- **Trend:** the plot suggests a possible slight decline over the period; this was not tested statistically.
- **Best model:** Random Forest had the lowest error on all three metrics, followed closely by ARIMA. The gap between the top three models is small.
- **Naive beat Seasonal Naive** (MAE 4.58 vs 5.88), likely because consumption changes gradually from day to day while the weekly pattern is only moderate.
- **Speed:** Random Forest was the slowest (about 1.7 sec) but all models finished within seconds on daily data.
- **Feature importance (Random Forest):** yesterday's value (lag 1, 0.420) and the value 7 days earlier (lag 7, 0.156) were the most important inputs; month (0.048) and day of week (0.039) contributed less.
- **Error pattern:** the best models follow the overall level but underestimate sudden daily spikes and dips.

## ⚠️ Limitations

- The test period (Feb to Nov 2010) does not include the winter peak months (December and January).
- ARIMA and Random Forest were run with one fixed setting each, without hyperparameter tuning.
- Results come from a single train-test split.
- No statistical significance testing was performed, so small differences between the top models should be interpreted cautiously.
- No formal time-series tests (such as stationarity tests or decomposition) were carried out.
- Only one household and one variable (`Global_active_power`) were studied.

## 📁 Repository Contents

```text
household-energy-forecasting/
│
├── household.ipynb            # Full code (Google Colab notebook)
├── model_metrics.csv          # Model comparison results
├── daily_consumption.png      # Daily consumption plot
├── monthly_avg.png            # Average consumption by month
├── weekly_avg.png             # Average consumption by day of week
├── actual_vs_predicted.png    # Actual vs predicted (Random Forest, ARIMA)
├── model_comparison_mae.png   # MAE comparison chart
├── feature_importance.png     # Random Forest feature importance
├── requirements.txt
├── LICENSE
└── README.md
```

## ▶️ How to Reproduce

1. Download the dataset from the UCI link above and extract `household_power_consumption.txt`.
2. Open `household.ipynb` in Google Colab.
3. Upload the dataset file to Colab (the notebook expects `/content/household_power_consumption.txt`).
4. Install dependencies if needed: `pip install -r requirements.txt`
5. Run all cells in order.

## 🚧 Project Status

**Completed:** data preparation, exploratory analysis, five forecasting models, evaluation, figures and results.

**Possible extensions:** rolling-origin evaluation, formal time-series tests (ADF, decomposition, ACF/PACF), SARIMA, hyperparameter tuning and additional ML models.

## 🎓 Significance

This project shows an end-to-end, reproducible forecasting workflow on a real-world energy dataset, including honest reporting of limitations. It is intended as an independent technical case study rather than a peer-reviewed study.

## 📚 Dataset Reference

UCI Machine Learning Repository: Individual Household Electric Power Consumption
https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

## 👩‍💻 Author

Anchal Kashyap, independent data science project.

## 📄 License

Code is released under the MIT License. See `LICENSE`.
