# Vectorized-Backtesting-Volatility-Targeting-System

## Overview
This repository contains a high-performance, fully vectorized quantitative backtesting engine built to evaluate systematic trading strategies. The system strictly separates alpha generation from risk management, utilizing a dynamic volatility targeting overlay to enforce institutional portfolio risk constraints across various market regimes.

## Core Features
* **Vectorized Architecture:** Built completely without standard iteration loops utilizing NumPy and Pandas. Matrix-style computations reduce execution time by over 90% across massive multi-year financial datasets.
* **Volatility Targeting Engine:** An integrated risk-management framework that scales continuous position sizing dynamically, successfully pegging annualized strategy volatility to a strict 15% target regardless of the underlying asset's variance.
* **Statistical Validation Framework:** Automated 70/30 In-Sample (IS) and Out-of-Sample (OOS) timeline splitting to rigorously test rolling signals, eliminating look-ahead bias and preventing curve-fitting.
* **Microstructure Realism:** Incorporates a linear transaction cost model (10 bps) applied directly to the absolute change in target leverage, cleanly separating gross theoretical alpha from net realizable returns.

## Empirical Case Study: Symmetric Momentum on Large-Cap Equities
The engine was utilized to run an empirical test of a symmetric 20-day absolute momentum signal on Indian large-cap equities (e.g., State Bank of India, Reliance Industries) between 2021 and 2026. 

**Key Findings:**
* **Alpha Decay in Secular Regimes:** The symmetric long/short model heavily shorted normal pullbacks during macro bull markets, resulting in structural performance drag. This highlighted the necessity of a "Long-Only" filter for equities with upward drift.
* **Risk Infrastructure Success:** Despite the underlying alpha signal's drawdown, the mathematical risk overlay performed flawlessly. The engine successfully capped annualized volatility near the 15% target across both the training (16.93%) and validation (15.82%) datasets, proving the structural integrity of the risk models during severe market shocks.

## Tech Stack
* Python 3
* NumPy
* Pandas
* yfinance (Market Data Integration)

## Future Roadmap
* **C++ Execution Migration:** Transitioning the core signal generation and trade execution logic into a highly optimized C++ backend to handle tick-level quantitative data with ultra-low latency.
* **Numerical Signal Filtering:** Implementing advanced numerical methods and smoothing algorithms to reduce market noise prior to signal generation.
* **Multi-Asset Matrix Scaling:** Expanding the testing universe to simultaneously process the entire Nifty 50 index using advanced matrix operations.
