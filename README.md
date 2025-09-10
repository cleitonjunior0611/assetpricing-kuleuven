
# Asset Pricing and Investment Management: German Market Analysis

![Python](https://img.shields.io/badge/Python-3.12-blue.svg)
![License](https://img.shields.io/badge/License-Academic%20Use-lightgrey.svg)

This repository contains the final project for the course **Asset Pricing and Investment Management (HMI21A)** at **KU Leuven**. The project was developed for **BRASUCA Asset Manager**, a Brazilian asset manager pursuing a strategic initiative to extend its presence to European markets, with a focus on Germany.

## 📋 Objective

The objective of this project was to evaluate the applicability of standard asset pricing theories, such as the **Capital Asset Pricing Model (CAPM)**, in the German equity market using the **DAX 40** index as a benchmark. The study included the construction of efficient portfolios and an analysis of investment opportunities based on historical data from 2013 to 2023.

## 📊 Data Sources

*   **Primary Source**: Yahoo Finance API (`yfinance`)
*   **Period**: December 10, 2013, to December 10, 2023 (10 years of daily data)
*   **Assets**: Top 10 DAX 40 constituents by market capitalization:
    *   `SAP.DE`, `LIN.DE`, `SIE.DE`, `DTE.DE`, `AIR.DE`, `ALV.DE`, `MRK.DE`, `MBG.DE`, `SHL.DE`, `VOW3.DE`
*   **Market Benchmark**: `^GDAXI` (DAX 40 Index)
*   **Risk-Free Rate**: Approximated by the German 10-Year Government Bond (Bund) yield, annualized at 2%.

## 🔍 Methodology

1.  **Data Acquisition & Processing**: Downloaded adjusted closing prices and computed daily returns.
2.  **Beta Estimation**: Performed time-series regressions of individual stock returns against DAX 40 returns to estimate systematic risk (beta), alpha, and R-squared for each stock.
3.  **Cross-Sectional Regression**: Tested the core prediction of the CAPM by regressing average stock returns on their estimated betas.
4.  **Portfolio Optimization**: Generated thousands of random portfolios to plot the efficient frontier and identify key portfolios:
    *   Minimum-Variance Portfolio
    *   Optimal Risky Portfolio (Max Sharpe Ratio)
5.  **Factor Analysis**: Investigated the presence of a value effect by analyzing the relationship between alpha and Book-to-Market (BtM) ratios.

## 📈 Key Findings

*   **Beta Analysis**: Betas ranged from 0.60 (Siemens Healthineers) to 1.41 (Mercedes-Benz Group), with a market-value-weighted average beta of 1.00, aligning with the overall market risk.
*   **CAPM Validation Failure**: The cross-sectional regression yielded an intercept significantly higher than the risk-free rate (0.20 vs. 0.02) and a negative, statistically insignificant slope coefficient (-0.04). The low R² (0.023) indicates that beta alone explains very little of the variation in returns, challenging the validity of the CAPM for the German market in this period.
*   **Efficient Portfolios**:
    *   **Optimal Risky Portfolio**: Expected return of **20%** with volatility of **22%**.
    *   **Minimum-Variance Portfolio**: Expected return of **14%** with volatility of **18%**.
*   **Value Effect**: A negative correlation (-0.48) was found between alpha and Book-to-Market ratios, contradicting the traditional value premium hypothesis for this sample of large-cap stocks.

## 🛠️ Technologies Used

*   **Python 3.12**
*   `yfinance` - Market data download
*   `pandas` & `numpy` - Data manipulation and numerical computations
*   `matplotlib` - Data visualization and plotting
*   `statsmodels` - Statistical modeling and regression analysis


## 📚 References

1.  Markowitz, H. (1952). Portfolio Selection. *The Journal of Finance*.
2.  Sharpe, W. F. (1964). Capital Asset Prices: A Theory of Market Equilibrium. *The Journal of Finance*.
3.  Fama, E. F., & French, K. R. (1993). Common Risk Factors in the Returns on Stocks and Bonds. *Journal of Financial Economics*.
4.  Malkiel, B. G. (2003). The Efficient Market Hypothesis and Its Critics. *Journal of Economic Perspectives*.
5.  Roll, R. (1977). A Critique of the Asset Pricing Theory's Tests. *Journal of Financial Economics*.
6.  Yahoo Finance - Market data provider.

## ⚠️ Disclaimer & License

This project was developed for **academic purposes** as part of a university course. The analysis and conclusions are based on historical data and specific methodological choices. They should not be construed as financial advice.
