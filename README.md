# Cryptocurrency Cross-Sectional Momentum Research
Cryptocurrency cross-sectional momentum strategy with out-of-sample backtesting, portfolio risk analysis and volatility modelling

**Project Overview**
This project investigates cross-sectional momentum strategies in cryptocurrency markets using Python.

The objective is to evaluate whether relative momentum can generate risk-adjusted returns after transaction costs.

**Research Methodology**
Historical cryptocurrency market data
Cross-sectional momentum ranking
Long/short portfolio construction
Volatility-adjusted position sizing
Chronological training/test split
Momentum lookback optimization
Transaction-cost-adjusted backtesting
Out-of-sample performance evaluation
Bitcoin factor regression
Portfolio risk and concentration analysis
**Strategy Configuration**
Selected momentum lookback: 30 days

Out-of-sample period: 23 July 2024 to 10 December 2026

Out-of-sample observations: 871

Transaction cost assumption: 20 basis points per unit of turnover

**Reported Backtest Performance**
Metric	Result
CAGR	34.38%
Annualized Volatility	41.93%
Sharpe Ratio	0.9145
Maximum Drawdown	-34.08%
Daily VaR (95%)	-2.90%
Daily CVaR (95%)	-5.00%
Annualization convention: 365 days.

These results are historical backtest outputs, not live trading performance.

**Technologies**
Python
pandas
NumPy
Matplotlib
statsmodels
scikit-learn
Jupyter Notebook
**Research Limitations**
Historical backtesting does not guarantee future returns.
Portfolio concentration may increase downside risk.
The current long/short implementation retains directional exposure and is not fully market-neutral.
Funding, market impact and some execution costs are not fully modelled.
Survivorship bias may affect the cryptocurrency universe.
**Disclaimer**
This project is for educational and quantitative research purposes only.

It does not constitute investment advice.
