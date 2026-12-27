# Algorithmic Trading & Pair Analysis Bot

An introductory Python project exploring quantitative stock data fetching, rolling technical analysis, correlation matrices, and risk-reward evaluation using Yahoo Finance (`yfinance`).

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](TradingBot.ipynb)

---

## Features

Implemented in [`TradingBot.ipynb`](TradingBot.ipynb):

- **Market Data Ingestion** (`fetch_data`) — Retrieves historical equity prices via `yfinance`.
- **Return & Risk Analysis** (`calculate_returns`, `find_best_pairs`) — Computes asset returns, rolling indicators, and risk-reward ratios.
- **Correlation & Visualization** (`plot_data`, `plot_correlation`, `plot_risk_reward`) — Generates rolling price charts, correlation matrices, and risk-reward plots with `matplotlib`.

---

## Tech Stack

`Python` · `yfinance` · `pandas` · `numpy` · `matplotlib` · `Jupyter Notebook`

---

## Usage

```bash
pip install yfinance pandas numpy matplotlib jupyter
jupyter notebook TradingBot.ipynb
```

---

## Disclaimer

This project is strictly for **educational purposes** and does not constitute financial or investment advice.

---

## Contributors

- **Ashish Joshi** — Data ingestion (`yfinance`), return calculations, risk-reward ratio, correlation matrix, and `main()` integration.
- **Varun** — Project ideation, reference curation, plotting utilities, and `main()` integration.
- **Koshal** — Correlation matrix & risk-reward plotting utilities, and `main()` integration.
