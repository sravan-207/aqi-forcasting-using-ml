# Vizag AQI Forecasting

Predicting Air Quality Index for Visakhapatnam 3 days ahead
using 7 years of CPCB sensor data and machine learning.

## Overview
- **Data:** GVM Corporation station, Visakhapatnam (2019-2025)
- **Source:** Central Pollution Control Board of India (CPCB)
- **Models:** Naive baseline, Linear Regression, Random Forest, XGBoost, Prophet
- **Best result:** XGBoost beats naive baseline at Day+3 (MAE 38.83 vs 41.31)
- **Monsoon performance:** 20% improvement over naive at Day+3

## Key Findings
- Air quality during monsoon (Jun-Sep) is highly forecastable
  due to consistent rainfall-driven AQI suppression
- Winter 2025 showed anomalously high AQI (315-320),
  an out-of-distribution event that highlights the need
  for satellite and NWP data in future work
- Prophet revealed clear seasonality: +35% AQI in January,
  -20% in August, with a visible COVID-2020 dip

## Results

| Model | Day+1 MAE | Day+2 MAE | Day+3 MAE |
|---|---|---|---|
| Naive Baseline | 24.77 | 36.49 | 41.31 |
| XGBoost | 32.90 | 37.22 | **38.83** |
| Prophet | 46.42 | 46.42 | 46.42 |

## How to Run
pip install -r requirements.txt
# Download data from CPCB portal for GVM Station, Visakhapatnam

## Tech Stack
Python, Pandas, XGBoost, Prophet, Scikit-learn, Matplotlib
