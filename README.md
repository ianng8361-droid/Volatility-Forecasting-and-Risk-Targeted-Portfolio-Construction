# Volatility Forecasting and Risk-Targeted Portfolio Construction

A Python quant research project that compares EWMA and GARCH(1,1) volatility forecasts and uses them to construct inverse-volatility ETF portfolios. The strategies are compared with a periodically rebalanced equal-weight portfolio.

## Research Questions

- How accurately do EWMA and GARCH(1,1) forecast ETF volatility?
- How does inverse-volatility portfolio weighting affect historical portfolio risk and returns?
- How sensitive are the results to the estimation window, rebalance frequency, position cap, and transaction costs?

## Methods

- **EWMA:** Exponentially weighted moving average volatility with a decay factor of 0.94.
- **GARCH(1,1):** Zero-mean GARCH model with normally distributed innovations, refit at each rebalance date.
- **Portfolio construction:** Long-only inverse-volatility weights, capped at 40% per ETF. Any unallocated capital remains in cash.
- **Rebalancing:** By default, portfolios rebalance every five trading days.
- **Transaction costs:** The backtest charges 5 basis points per dollar of one-way turnover by default.
- **Forecast evaluation:** RMSE, MAE, and QLIKE. Lower forecast loss indicates a better forecast.
- **Portfolio evaluation:** CAGR, annualized volatility, Sharpe ratio, and maximum drawdown.

The volatility forecasts use historical returns available before they are applied. Portfolio weights begin on the next trading day.

## Requirements

- Python 3.10 or later
- An internet connection to download price data from Yahoo Finance

Install the required packages:

```bash
python -m pip install yfinance arch pandas numpy matplotlib
