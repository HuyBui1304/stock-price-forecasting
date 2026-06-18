# Stock Price Forecasting with ARIMA

Time series analysis and forecasting of daily stock closing prices using the ARIMA model.

## Overview

This project applies the ARIMA (AutoRegressive Integrated Moving Average) model to forecast stock prices. It covers the full pipeline: stationarity testing, parameter selection via Auto-ARIMA, model fitting, and out-of-sample evaluation.

**Dataset:** ACG stock — 3,201 daily records (Feb 2005 – Nov 2017)  
**Model:** ARIMA(1,1,2) selected by Auto-ARIMA (AIC = −16,557)  
**Test RMSE:** 0.106 (log scale, 90/10 train-test split)

## Project Structure

```
stock-price-forecasting-arima/
├── ARIMA_Forecasting.ipynb   # Main analysis notebook
├── myfunction.py             # ADF & KPSS stationarity test utilities
├── data/
│   └── ACG.csv               # Daily stock price data (2005–2017)
└── README.md
```

## Methodology

1. **Exploratory Analysis** — plot closing price trend, check for seasonality
2. **Stationarity Testing** — ADF test + KPSS test (both required for confirmation)
3. **Differencing** — first-order differencing to achieve stationarity
4. **ACF / PACF Analysis** — visual identification of AR and MA order candidates
5. **Auto-ARIMA** — automated parameter search minimising AIC
6. **Model Fitting** — ARIMA(1,1,2) fit on 90% of data
7. **Forecasting & Evaluation** — predict on 10% holdout; compute RMSE; plot with 95% confidence intervals

## Results

| Metric | Value |
|---|---|
| Best model | ARIMA(1,1,2) |
| AIC | −16,557.26 |
| Test RMSE (log scale) | 0.106 |
| Train / Test split | 90% / 10% |

## Setup

```bash
pip install pandas numpy matplotlib statsmodels pmdarima scikit-learn
jupyter notebook ARIMA_Forecasting.ipynb
```
