# Multi-Factor Asset Recommendation System

An explainable financial decision-support system that combines market data and news
sentiment to generate **Buy / Hold / Avoid** recommendations for equities and ETFs.

---

##  Overview

This project implements a **multi-factor asset recommendation framework** inspired by
professional portfolio screening and asset allocation workflows.

Instead of predicting prices, the system focuses on **risk-adjusted decision making**
by combining:
- Market momentum
- Downside risk metrics
- Risk-adjusted performance
- News-based sentiment signals

The result is a **transparent and interpretable ranking system** suitable for financial
analysis and portfolio construction.

---

##  Objectives

- Integrate heterogeneous data sources (prices + news)
- Engineer financial and sentiment-based features
- Normalize and align risk/return signals
- Produce interpretable Buy / Hold / Avoid recommendations
- Avoid black-box machine learning in favor of explainability

---

##  Project Structure

├── data/

│ ├── prices.csv

│ ├── news.csv

│

│  01_data_collection.ipynb

│  02_feature_engineering.ipynb

│ 03_scoring_and_signals.ipynb

│ 04_evaluation_and_visuals.ipynb

├── README.md

└── requirements.txt


---

##  Asset Universe

The system evaluates a diversified set of assets, including:

- **Large-cap equities**: AAPL, GOOGL, MSFT, AMZN, NVDA, META  
- **Financials**: JPM, GS, V  
- **ETFs**: SPY, QQQ, DIA, IWM, GLD, TLT  
- **High-volatility assets**: TSLA, PLTR, COIN  

This mix allows the model to distinguish between defensive, growth, and speculative assets.

---

##  Methodology

### Phase 1 — Data Collection
- Historical OHLCV price data via `yfinance`
- News headlines collected using NewsAPI
- Ticker-level aggregation of news articles

---

### Phase 2 — Feature Engineering

**Market Features**
- 30-day return
- 90-day return
- Volatility
- Maximum drawdown
- Sharpe ratio
- Average trading volume (30-day)

**Sentiment Features**
- Mean sentiment score
- Sentiment standard deviation
- Number of news articles
- Percentage of positive articles

---

### Phase 3 — Normalization & Scoring

To combine heterogeneous features:

- Min–Max scaling applied to all variables
- Risk features (volatility and drawdown) directionally inverted
- Composite recommendation score computed using weighted aggregation of:
  - Momentum
  - Risk-adjusted performance
  - Sentiment
  - Risk penalties

This produces a continuous, interpretable ranking score for each asset.

---

### Phase 4 — Signal Generation

Assets are ranked by their composite score and categorized using percentile thresholds:

- **Buy** → Top-ranked assets  
- **Hold** → Neutral assets  
- **Avoid** → Risk-dominated assets  

This ensures balanced and economically consistent recommendations.

---

##  Sample Output

| Ticker | Recommendation Score | Signal |
|------|---------------------|--------|
| GLD | 0.61 | Buy |
| GOOGL | 0.57 | Buy |
| AAPL | 0.51 | Buy |
| SPY | 0.38 | Hold |
| TSLA | 0.35 | Hold |
| COIN | 0.09 | Avoid |

---

##  Case Studies

### GLD — Buy
- Low volatility and drawdown
- Strong Sharpe ratio
- Positive news sentiment
- Defensive asset profile

---

##  Evaluation & Visualization

- Asset ranking bar charts
- Feature heatmaps
- Signal distribution analysis
- Qualitative sanity checks for economic consistency

---

##  Limitations

- No price prediction or forecasting
- No transaction costs or slippage
- Static feature weights
- No macro-regime detection
- Short-to-medium-term analysis window

This system is designed as a **decision-support tool**, not a trading bot.

---

##  Future Improvements

- Backtesting with rolling windows
- Dynamic weighting based on market regimes
- Sector-neutral scoring
- Interactive Streamlit dashboard
- Integration with portfolio optimization methods

---

##  Tech Stack

- Python
- Pandas, NumPy
- yfinance
- NewsAPI
- scikit-learn
- Matplotlib, Seaborn

---

##  Author

**Achraf**  
AI & Data Engineering student  
Interests: Finance, Data Science, Explainable Models

---

##  Key Takeaway

This project demonstrates how transparent multi-factor models can transform raw market
and textual data into interpretable investment recommendations.


