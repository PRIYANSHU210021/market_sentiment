

#  Hyperliquid Trader Sentiment & PnL Analysis

Analysis of Hyperliquid trade history combined with the **Bitcoin Fear & Greed Index** to understand how market sentiment relates to trader performance.

---

##  Project Overview

This project merges two datasets:

1. **Hyperliquid Trading Data** (per-trade level)
2. **Bitcoin Fear & Greed Index** (daily sentiment)

The goal is to see whether trader profitability changes depending on whether the market is in **Fear**, **Greed**, or Neutral sentiment.

---

##  What the Notebook Does

The Jupyter Notebook performs the following steps:

###  1. Loads Both CSV Files

* `historical_data.csv` — Hyperliquid trades
* `fear_greed_index.csv` — market sentiment
  Both files were analyzed after basic cleaning and formatting.

###  2. Cleans & Prepares the Data

* Converts timestamps to proper dates
* Removes invalid or missing values
* Standardizes column names
* Groups trades by **date** to match them with the daily sentiment data

###  3. Merges the Two Datasets

Data is merged on the date column so each day gets its corresponding sentiment score (0–100).

###  4. Calculates Daily Total PnL

For each date, total realized PnL across all trades is computed.
This gives a day-by-day view of how traders performed.

###  5. Creates Visualizations

Two main charts were generated:

####  **Daily PnL Trend**
![alt text](image.png)

Shows spikes, dips, and flat periods in trader profitability.

####  **Annotated PnL Chart (Top 5 Gains & Losses)**
![alt text](plots/daily_sentiment_score.png)


Highlights the biggest positive and negative days.

---

##  Key Insights

* Most days have **very small or near-zero PnL**.
* A handful of days have **very large positive spikes** (big wins).
* A few days show **sharp negative dips** (big losses).
* This suggests that trader performance is **event-driven**, not consistent.
* Initial results indicate that sentiment *may* influence returns, but deeper statistical testing is needed to confirm it.

---

##  Why This Matters

Understanding whether “Fear” or “Greed” conditions affect trader profitability can help:

* Improve risk management
* Reduce exposure on high-risk days
* Build sentiment-aware trading strategies
* Detect abnormal trading behavior

---

##  Tech Stack

* **Python**, **Pandas**, **Matplotlib**
* Jupyter Notebook
* CSV data sources
* Hyperliquid trading dataset
* Fear & Greed Index dataset

---

##  Repository Structure

```
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
├── notebook.ipynb
├── plots/
│   ├── daily_pnl.png
│   └── daily_pnl_annotated.png
└── README.md
```

---

##  Conclusion

The analysis shows that trader PnL is **highly concentrated** around a few big events.
While the sentiment data provides useful context, further statistical testing is needed to conclude if Fear or Greed conditions directly impact trader performance.

This project sets the foundation for deeper research, including per-account PnL analysis, leverage impact, and strategy testing.

---
