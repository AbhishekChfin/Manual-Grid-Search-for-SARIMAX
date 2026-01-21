# Industrial Time Series Forecasting with SARIMA

This repository contains my solution to an **industrial time-series forecasting problem** from a Kaggle competition.  
The dataset consists of **six different time series** that share similar seasonality but exhibit different autoregressive and moving-average behaviors. Each series is modeled independently using a diagnostics-driven **SARIMA** approach.

The focus of this project is on **statistical rigor, interpretability, and controlled model selection**, rather than automated or black-box forecasting.

---

## Problem Overview

- Multiple industrial time series
- Shared seasonality, different AR/MA dynamics
- Goal: build reliable, interpretable forecasts for each series
- Constraint: avoid overfitting and improper differencing

---

## Methodology (High Level)

### 1. Seasonality Detection
- Applied **STL decomposition** on differenced series
- Tested seasonal periods manually
- Selected seasonal period (`m`) based on **stability and visual consistency**, ignoring noisy patterns

### 2. Differencing Strategy
- Implemented a function to generate **all reasonable differenced versions** of each series
- Maximum differencing orders capped at `d ≤ 2` and `D ≤ 2`
- Seasonal periods set based on data frequency (`m = 7` for weekly, `m = 12` for monthly)

### 3. Stationarity Checks
- Evaluated transformed series using the **ADF test**
- Differencing decisions guided by **ADF–KPSS intuition**:
  - trend-stationary vs difference-stationary behavior
  - avoided unnecessary over-differencing

### 4. AR / MA Order Selection
- Interpreted **ACF and PACF** across stationary variants
- Aggregated lag importance using a voting-style mechanism to reduce subjectivity

### 5. SARIMA Grid Search
- Defined a controlled parameter space for `(p, d, q)` and `(P, D, Q, m)`
- Performed a **manual grid search** (72 combinations)
- Tracked:
  - RMSE, MAE, MAPE
  - AIC and BIC for model parsimony

### 6. Model Selection & Diagnostics
- Selected top models based on **error–complexity trade-off**
- Validated residuals using:
  - **Ljung–Box test** (autocorrelation)
  - **ARCH test** (heteroskedasticity)
- Added a deterministic trend term (`trend='t'`) when residual diagnostics indicated remaining structure

---

## Results

- Stable and interpretable forecasts across all six series
- Residuals behaved close to white noise with constant variance
- Demonstrates effective application of classical time-series methods to real industrial data

---

## Detailed Walkthrough

All implementation details, diagnostics, plots, and explanations are documented step by step in the notebook:

📘 **`grid-search-sarimax.ipynb`**

If you want to understand:
- how differencing was selected
- how ACF/PACF signals were aggregated
- how SARIMA parameters were searched and compared
- how residual diagnostics informed final model choice

**Start with that notebook.**

---

## Key Takeaways

- Emphasis on statistical diagnostics over automation
- Controlled SARIMA search to avoid overfitting
- Reproducible and interpretable forecasting workflow

---

## Tech Stack

- Python
- NumPy, Pandas
- statsmodels
- matplotlib / seaborn

---

## Notes

This project intentionally avoids `auto_arima`-style automation to highlight
how classical time-series models can be built and validated systematically.
