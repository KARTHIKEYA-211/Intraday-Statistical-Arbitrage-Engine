# Intraday Statistical Arbitrage Backtesting Pipeline
This project provides a robust backtesting pipeline for **intraday statistical arbitrage** strategies. It integrates both **traditional spread models** and **continuous-time stochastic processes** to identify and exploit short-term mean-reverting opportunities in financial markets.

## Scripts
- `data`: intraday data files, including stocks, options, and dual listing stocks
- `utils`: arbitrage tool functions including cointegration tests and regression analysis
- `models`: simulations and parameter estimations for stochastic models and option greeks
  - `BM.py`: brownian motion related functions
  - `Vasicek.py`: OU-process related functions
  - `BS_model.py`: Black-Scholes model and option greeks
- `statistical_arbitrage`: notebook for realizing pair trading based on limit orderbook stock data
- `res`: results for positions, thresholds, and PnLs


## Backtesting
#### Spread Portfolios
<img src="./report/figures/res_HH_JJ.png" width="400">

#### Threshold Analysis
<img src="./report/figures/res_thre_BB_HH.png" width="400">

#### Position Analysis
<img src="./report/figures/pos_BB_JJ.png" width="400">


<img src="./report/figures/pos_DD_HH.png" width="600">


#### PnL Visualization
<img src="./report/figures/all_pnl_after.png" width="700">
<img src="./report/figures/all_pnl_before.png" width="700">


## Notes

- **Transaction Costs**:  
  - Directly proportional to optimal arbitrage entry points  
  - Inversely proportional to trading frequency

- **Sensitivity Analysis**:  
  - Heavily influenced by the level of transaction costs, including:
    - Market impact
    - Bid-ask spread
    - Commission fees