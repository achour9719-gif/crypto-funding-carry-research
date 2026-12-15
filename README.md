# BTC spot–perpetual funding carry

## Research question

Can forecasts of the next funding payment improve the **net** outcome of a continuously hedged BTC spot–perpetual carry strategy?

A long BTC spot and short BTCUSDT USDT-margined perpetual position can receive funding when perpetual longs pay shorts. The position is not risk-free. Changes in the basis, negative funding, trading costs, and collateral requirements all affect the result.

## Experiments

The Jupyter notebook contains a full historical study with one portfolio accounting engine shared by every strategy.

1. Retrieve and cache public Binance hourly spot, perpetual, mark-price, and funding data.
2. Evaluate the continuous carry strategy and reconcile funding, basis P&L, and execution costs.
3. Prepare event-time funding features without using future labels.
4. Compare persistence and rolling-mean baselines with logistic regression, histogram gradient boosting, XGBoost, and a small PyTorch LSTM.
5. Test raw signals and two- or three-event confirmation rules under the same position-sizing and transaction-cost assumptions.
6. Select a primary ML policy on validation data, refit on available pre-test observations, and evaluate against continuous carry on the later test period.
7. Investigate execution-cost sensitivity and a one-month hourly versus 15-minute sampling comparison.

## Data and evaluation

- Instrument: **BTCUSDT** spot and USDT-margined perpetual.
- Date coverage: **2019-10-01 to 2026-11-30** in UTC, subject to provider availability and data validation.
- Development: through **2024-12-31**.
- Validation: **2025-01-01 to 2025-06-30**.
- Final test: **2025-07-01 to 2026-11-30**.
- Data are retrieved from public Binance APIs. No exchange keys or orders are needed.

The notebook contains explanation blocks immediately after each major table and chart. The tables and conclusions are computed when it runs, and the repository does not include invented results.

## How to run

1. Create a Python environment, for example Python 3.11 or 3.12.
2. Install dependencies with `pip install -r requirements.txt`.
3. Open `Crypto_Funding_Carry_Research.ipynb` in VS Code or Jupyter.
4. Run all cells in order. The first run downloads historical data, while later runs reuse completed cached datasets.

The notebook also attempts to install missing Python packages automatically when run. Downloaded files are stored under `data/` and computed tables under `outputs/`. Both folders are intentionally excluded from Git.

The collection of several years of candles and funding records may require a long first run. If the exchange API denies access or has missing history, the notebook reports the issue rather than silently treating missing candles as observations.

## Important simulation assumptions

The study uses hourly opening prices for hypothetical trades and applies explicit scenario costs. Historical bid/ask quotes and exchange fills are unavailable. Funding uses published settlement records and identified price proxies when necessary. The accounting imposes a simple collateral reserve and does not reconstruct intra-hour liquidation, margin transfers, historical fee tiers, or exchange outages.

Confirmation rules reduce signal turnover but are not independent predictive models. The primary ML policy is selected using validation net P&L, not test performance. Any apparent advantage must be interpreted in light of model-selection and execution uncertainty.

## Data references

- [Binance Spot Market Data](https://developers.binance.com/docs/binance-spot-api-docs/rest-api/market-data-endpoints)
- [Binance USD-M Funding Rate History](https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Get-Funding-Rate-History)
- [Binance Mark Price Candles](https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/rest-api/Mark-Price-Kline-Candlestick-Data)
- [Binance Public Data Archives](https://github.com/binance/binance-public-data)

**Research only.** This project is not a live execution system or a claim of arbitrage.
