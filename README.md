# Real-Time Crypto/Stock Data ETL & Analysis  
**Duration:** May 2024 – Jul 2024  
**Type:** Data Science Project | Remote  

---

## Overview  
This project involves developing a **real-time ETL pipeline** in Python to ingest streaming cryptocurrency market data via **Binance WebSocket APIs**. The pipeline converts raw trade data into structured **OHLCV (Open–High–Low–Close–Volume)** candles and stores them in **SQLite** for downstream analytics. It focuses on efficient data engineering, time-series analysis, and trading strategy evaluation through data-driven metrics.

---

## Key Features  
- **Real-Time Data Ingestion:** Captured continuous cryptocurrency trade data from Binance WebSocket streams.  
- **ETL Pipeline:** Transformed raw trades into structured OHLCV datasets for analytical processing.  
- **Optimized Storage:** Used batch inserts, indexing, and schema tuning in SQLite for high-performance querying.  
- **Technical Indicator Analysis:** Computed SMA, EMA, and RSI to uncover price movement trends.  
- **A/B Testing on Strategies:** Defined and evaluated key performance metrics such as win rate and return volatility.  
- **Automated Data Export:** Generated reports in Excel, CSV, and Parquet formats for visualization and further analysis.

---

## Tech Stack  
- **Languages:** Python, SQL  
- **Libraries:** Pandas, NumPy, SQLite3, WebSocket, Matplotlib  
- **Tools:** Jupyter Notebook / VS Code  

---

## Workflow  
1. **Ingest:** Stream live market trades via Binance WebSocket.  
2. **Transform:** Aggregate trade ticks into OHLCV candles for defined intervals.  
3. **Load:** Store processed candles in SQLite using optimized batch inserts.  
4. **Analyze:** Compute indicators (SMA, EMA, RSI) and evaluate A/B test results.  
5. **Export:** Automate export of analytical outputs into multiple data formats.

---

## Outcomes  
- Designed a real-time ETL system integrating data ingestion, transformation, and analytics.  
- Improved data storage efficiency through schema and indexing optimization.  
- Enabled quantitative evaluation of trading strategies through automated A/B testing.

---

## Future Improvements  
- Extend support for stock market APIs (e.g., Alpha Vantage, Polygon).  
- Integrate a live visualization dashboard for monitoring performance metrics.  
- Experiment with machine learning–based signal detection for adaptive strategy tuning.

---

## Repository  
[GitHub Repository](https://github.com/Swaraj-10/Real-Time-Crypto-Stock-Data-ETL-Analysis)
