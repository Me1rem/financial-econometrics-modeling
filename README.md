Financial Econometrics: Modeling Non-Stationarity, Equilibrium, and Multicollinearity
https://img.shields.io/badge/License-MIT-yellow.svg
https://img.shields.io/badge/python-3.8+-blue.svg
https://img.shields.io/badge/statsmodels-0.14+-critical.svg
https://img.shields.io/badge/yfinance-0.2+-darkgreen.svg

 Project Overview
This project demonstrates two fundamental challenges in financial econometrics: Modeling Non-Stationarity and Finding Equilibrium (Challenge 1) and Multicollinearity (Challenge 3). Through empirical analysis using real-world financial and economic data, I showcase advanced time series techniques and diagnostic tools essential for quantitative research in finance.

The project is structured around two independent but complementary case studies:

Challenge 1: Inflation-Interest Rate Dynamics
Analyzes the long-run relationship between Consumer Price Index (CPI) and Federal Funds Rate

Applies Vector Error Correction Model (VECM) to identify cointegration and equilibrium dynamics

Demonstrates how monetary policy variables interact over time

Challenge 3: Multicollinearity in Asset Returns
Uses NASDAQ 100 ETFs (QQQ, QQQM) and First Trust Nasdaq 100 ETF (FTQI) to illustrate near-perfect multicollinearity

Calculates Variance Inflation Factors (VIF) exceeding 600, far above the critical threshold of 10

Shows why correlated predictors make coefficient interpretation unreliable

 Key Financial Econometrics Concepts Demonstrated
1. Non-Stationarity & Unit Root Testing
Augmented Dickey-Fuller (ADF) Test: Identifies whether time series are stationary

CPI: p-value = 0.9976 → Non-stationary (contains unit root)

Interest Rate: p-value = 0.0117 → Stationary (reject unit root)

2. Cointegration & Equilibrium
Johansen Cointegration Test: Tests for long-run relationships between non-stationary variables

Test statistic: 12.25 > critical value → Evidence of cointegration

Implies CPI and Interest Rates move together in the long-run despite short-term deviations

3. Vector Error Correction Model (VECM)
Models both short-term dynamics and long-term equilibrium adjustment

Error Correction Term (ECT): Shows how quickly variables return to equilibrium

CPI adjustment: 0.0011 (significant, p < 0.001)

Interest Rate adjustment: -1.407e-05 (not significant, p = 0.707)

Cointegrating Equation: CPI = 1.0 + 9.7363*(Interest Rate)

4. Multicollinearity Detection & Remediation
Variance Inflation Factor (VIF) Analysis:

QQQ VIF: 607.38 → Severe multicollinearity

QQQM VIF: 607.38 → Near-perfect correlation with QQQ

Visual Diagnostics:

Correlation heatmap: Off-diagonal correlations ≈ 0.8

Scatter plot: Perfect linear relationship between QQQ and QQQM

Residual plots: Confirm model assumptions are violated

 Technologies & Libraries
Category	Libraries
Data Acquisition	pandas_datareader (FRED), yfinance
Time Series Analysis	statsmodels.tsa.vector_ar.vecm, statsmodels.tsa.stattools
Statistical Modeling	statsmodels.api, statsmodels.formula.api
Diagnostics	statsmodels.stats.outliers_influence
Visualization	matplotlib, seaborn
Data Manipulation	pandas, numpy

 Key Results & Findings
Challenge 1: Inflation-Interest Rate Cointegration
Test/Metric	Result	Interpretation
ADF Test (CPI)	p = 0.9976	CPI is non-stationary (contains unit root)
ADF Test (Interest Rate)	p = 0.0117	Interest Rate is stationary
Johansen Test	Trace Statistic = 12.25	Evidence of cointegration (1 cointegrating vector)
Error Correction (CPI)	α = 0.0011 (p < 0.001)	CPI adjusts to restore equilibrium
Error Correction (Interest Rate)	α = -1.407e-05 (p = 0.707)	Interest Rate does NOT adjust to equilibrium
Cointegrating Equation	CPI = 1.0 + 9.7363*(Rate)	Long-run relationship
Economic Interpretation:

CPI is non-stationary while interest rates are stationary, suggesting monetary policy responds to inflation

The significant error correction term for CPI indicates inflation adjusts to bring the system back to equilibrium

Interest rates show no adjustment, consistent with the Federal Reserve's role in setting rates exogenously

Challenge 3: Multicollinearity in ETF Returns
Metric	Result	Threshold	Interpretation
QQQ VIF	607.38	> 10	Severe multicollinearity
QQQM VIF	607.38	> 10	Severe multicollinearity
Correlation (QQQ vs QQQM)	> 0.99	< 0.8 recommended	Near-perfect correlation
Model R²	High	-	Good fit but unstable coefficients
Financial Interpretation:

QQQ and QQQM track the same index (NASDAQ 100), making them redundant predictors

Including both creates impossible-to-interpret regression coefficients

Recommendation: Use only one ETF or combine them into a single factor

🚀 How to Run the Project
Prerequisites
bash
Python 3.8+
Installation
bash
pip install pandas numpy statsmodels pandas-datareader yfinance matplotlib seaborn
Usage
Challenge 1: Inflation-Interest Rate Analysis
python
# Run the notebook cell by cell
# The code will:
# 1. Download CPI and Federal Funds Rate from FRED
# 2. Perform ADF tests for stationarity
# 3. Apply Johansen cointegration test
# 4. Fit VECM and interpret results
Challenge 3: Multicollinearity Analysis
python
# Run the notebook cell by cell
# The code will:
# 1. Download QQQ, QQQM, and FTQI data from Yahoo Finance
# 2. Calculate daily returns
# 3. Generate visualizations (line plot, scatter plot, heatmap)
# 4. Calculate VIF and interpret results
# 5. Fit regression and analyze residuals
 Project Structure
text
Financial_Econometrics_GWP/
├── Financial_Econometrics_GWP_2.ipynb   # Main Jupyter Notebook
├── inflation_interest.csv               # Generated dataset (CPI + Interest Rate)
├── README.md                            # This file
└── requirements.txt                     # (Optional) Dependencies
🔮 Key Takeaways for Quantitative Research
For Financial Engineering & Risk Management:
Stationarity is Critical:

Many financial time series are non-stationary, requiring differencing or cointegration analysis

Models built on non-stationary data produce spurious regressions

Cointegration Provides Economic Insight:

Identifies long-run equilibrium relationships

VECM captures both short-term dynamics and long-term adjustment

Essential for pairs trading and statistical arbitrage strategies

Multicollinearity Undermines Interpretability:

High VIF indicates redundant predictors

Coefficient estimates become unstable and unreliable

Model selection must account for correlated factors

Practical Applications:

Pairs Trading: Use cointegration to identify mean-reverting spreads

Factor Investing: Avoid redundant factors in multi-factor models

Monetary Policy Analysis: Understand transmission mechanisms

Risk Management: Identify correlated asset movements

