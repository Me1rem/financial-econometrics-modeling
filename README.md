# Financial Econometrics: Modeling Non-Stationarity, Equilibrium, and Multicollinearity

![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Statsmodels](https://img.shields.io/badge/statsmodels-0.14+-critical.svg)
![yfinance](https://img.shields.io/badge/yfinance-0.2+-darkgreen.svg)

## 📚 Project Overview

This project demonstrates two fundamental challenges in financial econometrics:

1. **Modeling Non-Stationarity and Finding Equilibrium (Challenge 1)**
2. **Multicollinearity (Challenge 3)**

Through empirical analysis using real-world financial and economic data, this project showcases advanced time series techniques and diagnostic tools essential for quantitative research in finance.

The project is structured around two independent but complementary case studies.

---

## Challenge 1: Inflation-Interest Rate Dynamics

* Analyzes the long-run relationship between Consumer Price Index (CPI) and Federal Funds Rate.
* Applies a **Vector Error Correction Model (VECM)** to identify cointegration and equilibrium dynamics.
* Demonstrates how monetary policy variables interact over time.

---

## Challenge 3: Multicollinearity in Asset Returns

* Uses NASDAQ-100 ETFs (**QQQ**, **QQQM**) and First Trust Nasdaq 100 ETF (**FTQI**) to illustrate near-perfect multicollinearity.
* Calculates **Variance Inflation Factors (VIF)** exceeding **600**, far above the critical threshold of **10**.
* Demonstrates why highly correlated predictors make coefficient interpretation unreliable.

---

# 🎯 Key Financial Econometrics Concepts Demonstrated

## 1. Non-Stationarity & Unit Root Testing

### Augmented Dickey-Fuller (ADF) Test

Identifies whether time series are stationary.

* **CPI:** p-value = 0.9976 → Non-stationary (contains a unit root)
* **Interest Rate:** p-value = 0.0117 → Stationary (reject unit root)

---

## 2. Cointegration & Equilibrium

### Johansen Cointegration Test

Tests for long-run relationships between variables.

* Test Statistic = **12.25**
* Evidence of cointegration
* Indicates CPI and Interest Rates move together in the long run despite short-term deviations

---

## 3. Vector Error Correction Model (VECM)

Models both short-term dynamics and long-term equilibrium adjustment.

### Error Correction Term (ECT)

* CPI adjustment = **0.0011** *(significant, p < 0.001)*
* Interest Rate adjustment = **−1.407e−05** *(not significant, p = 0.707)*

### Cointegrating Equation

```text
CPI = 1.0 + 9.7363 × (Interest Rate)
```

---

## 4. Multicollinearity Detection & Remediation

### Variance Inflation Factor (VIF)

| Variable | VIF    | Interpretation           |
| -------- | ------ | ------------------------ |
| QQQ      | 607.38 | Severe multicollinearity |
| QQQM     | 607.38 | Near-perfect correlation |

### Visual Diagnostics

* Correlation heatmap
* Scatter plot showing near-perfect linear relationship
* Residual plots highlighting model instability

---

# 🛠️ Technologies & Libraries

| Category             | Libraries                                                 |
| -------------------- | --------------------------------------------------------- |
| Data Acquisition     | pandas_datareader (FRED), yfinance                        |
| Time Series Analysis | statsmodels.tsa.vector_ar.vecm, statsmodels.tsa.stattools |
| Statistical Modeling | statsmodels.api, statsmodels.formula.api                  |
| Diagnostics          | statsmodels.stats.outliers_influence                      |
| Visualization        | matplotlib, seaborn                                       |
| Data Manipulation    | pandas, numpy                                             |

---

# 📊 Key Results & Findings

## Challenge 1: Inflation-Interest Rate Cointegration

| Test / Metric                    | Result                     | Interpretation                     |
| -------------------------------- | -------------------------- | ---------------------------------- |
| ADF Test (CPI)                   | p = 0.9976                 | CPI is non-stationary              |
| ADF Test (Interest Rate)         | p = 0.0117                 | Interest Rate is stationary        |
| Johansen Test                    | Trace Statistic = 12.25    | Evidence of cointegration          |
| Error Correction (CPI)           | α = 0.0011 (p < 0.001)     | CPI adjusts to restore equilibrium |
| Error Correction (Interest Rate) | α = -1.407e-05 (p = 0.707) | No significant adjustment          |
| Cointegrating Equation           | CPI = 1.0 + 9.7363 × Rate  | Long-run relationship              |

### Economic Interpretation

* CPI is non-stationary while interest rates are stationary.
* Inflation adjusts to restore equilibrium.
* Interest rates show little adjustment, consistent with the Federal Reserve's role in setting rates.

---

## Challenge 3: Multicollinearity in ETF Returns

| Metric                    | Result | Threshold         | Interpretation                     |
| ------------------------- | ------ | ----------------- | ---------------------------------- |
| QQQ VIF                   | 607.38 | > 10              | Severe multicollinearity           |
| QQQM VIF                  | 607.38 | > 10              | Severe multicollinearity           |
| Correlation (QQQ vs QQQM) | > 0.99 | < 0.8 recommended | Near-perfect correlation           |
| Model R²                  | High   | —                 | Good fit but unstable coefficients |

### Financial Interpretation

* QQQ and QQQM track the same NASDAQ-100 index.
* Including both as predictors creates redundant information.
* Regression coefficients become unstable and difficult to interpret.
* Recommendation: Use one ETF or construct a combined factor.

---

# 🚀 How to Run the Project

## Prerequisites

```bash
Python 3.8+
```

## Installation

```bash
pip install pandas numpy statsmodels pandas-datareader yfinance matplotlib seaborn
```

---

## Usage

### Challenge 1: Inflation-Interest Rate Analysis

```python
# Run the notebook cell by cell

# The code will:
# 1. Download CPI and Federal Funds Rate data from FRED
# 2. Perform ADF stationarity tests
# 3. Conduct Johansen cointegration analysis
# 4. Fit a VECM model
# 5. Interpret long-run equilibrium relationships
```

### Challenge 3: Multicollinearity Analysis

```python
# Run the notebook cell by cell

# The code will:
# 1. Download QQQ, QQQM, and FTQI data
# 2. Calculate daily returns
# 3. Generate visualizations
# 4. Calculate VIF statistics
# 5. Fit regression models
# 6. Analyze residual diagnostics
```

---

# 📁 Project Structure

```text
Financial_Econometrics_GWP/
├── Financial_Econometrics_GWP_2.ipynb
├── inflation_interest.csv
├── README.md
└── requirements.txt
```

---

# 🔮 Key Takeaways for Quantitative Research

## Stationarity is Critical

* Many financial time series are non-stationary.
* Non-stationary data can produce spurious regressions.
* Proper transformations and testing are essential.

## Cointegration Provides Economic Insight

* Reveals long-run equilibrium relationships.
* VECM captures both short-term dynamics and long-term adjustment.
* Widely used in pairs trading and statistical arbitrage.

## Multicollinearity Undermines Interpretability

* High VIF values indicate redundant predictors.
* Coefficients become unstable and unreliable.
* Feature selection is critical in quantitative models.

## Practical Applications

* **Pairs Trading:** Identify mean-reverting spreads.
* **Factor Investing:** Avoid redundant factors.
* **Monetary Policy Analysis:** Understand transmission mechanisms.
* **Risk Management:** Monitor correlated asset movements.

--

Feel free to fork, star, and contribute to the project.

