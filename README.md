# ACC102 Track 2 Project: WRDS Stock Analysis

## Project Overview
This project analyzes the performance of Apple (AAPL), Microsoft (MSFT), and the S&P 500 index from 2023 to 2025 using financial data from the WRDS/CRSP database. The analysis includes price trends, daily return distributions, cumulative returns, volatility, and Sharpe ratio comparison.

## Data Source
- Database: Wharton Research Data Services (WRDS)
- Dataset: CRSP Daily Stock File (`crsp.dsf`)
- Period: January 1, 2023 – January 1, 2025
- Tickers: AAPL (permno=14593), MSFT (permno=10107), S&P 500 (permno=84694)

## Tools & Libraries
- Python 3.10+
- `wrds`: Connect to the WRDS database
- `pandas`: Data cleaning and analysis
- `numpy`: Volatility and performance metrics
- `matplotlib`: Data visualization

## Analysis & Key Findings
1. **Price Trend**: Both AAPL and MSFT showed strong upward trends over the period, outperforming the S&P 500.
2. **Return & Volatility**: The two stocks have similar levels of volatility, with AAPL slightly lower.
3. **Cumulative Return**: MSFT achieved a higher cumulative return than AAPL over the 2-year period.
4. **Sharpe Ratio**: AAPL has a higher risk-adjusted return, indicating better performance per unit of risk.

## How to Run
1. Install the required packages:
   ```bash
   pip install wrds pandas numpy matplotlib