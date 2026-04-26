# 📈 Global Macro Divergence: US vs. Japan Inflation Analysis

**By Shubham Pawar**

---

## 📊 Automated Macroeconomic Research & Variance Pipeline

---

## 📌 Overview

This project implements a professional-grade data pipeline to analyze the structural decoupling between the United States and Japanese economies. By automating data retrieval from the **FRED (Federal Reserve Economic Data) API**, the project calculates the "Inflation Spread," performs automated "Check and Trace" QA against institutional benchmarks, and exports publication-ready exhibits.

This workflow simulates the day-to-day responsibilities of a **Macro Data Analyst**, focusing on data integrity, vendor API automation, and cross-country financial modeling.

---

## Project Link

[Global Inflation Python Research Project](https://github.com/mjshubham21/Global_Inflation_Macro_Project_Python/blob/main/Inflation_PROJECT.ipynb)

---

## 🛠️ Tools & Tech Stack

- **Python** (Jupyter Notebook)
- **Pandas & NumPy** — Time-series alignment, inner-merging, and rolling volatility calculations.
- **Requests** — Automated API communication with FRED (includes retry logic and error handling).
- **Matplotlib & Seaborn** — Institutional-style static visualizations and correlation heatmaps.
- **Openpyxl** — Automated Excel reporting with institutional blue styling and conditional formatting.
- **Python-Dotenv** — Secure management of API credentials.

---

## 📂 Data Sources & API Setup

- **Source:** [St. Louis Fed (FRED API)](https://fred.stlouisfed.org/)
- **Series IDs Used:** - `CPIAUCSL` (Consumer Price Index for All Urban Consumers: All Items in U.S. City Average)
  - `JPNCPIALLMINMEI` (Consumer Price Index: All Items for Japan)

> ### 🔑 API Configuration
> To run this project, you must obtain a free API key from FRED. 
> 1. Duplicate the `sample.env` file and rename it to `.env`.
> 2. Paste your API key: `FRED_API_KEY=your_api_key_here`.
> 3. The `.env` file is included in `.gitignore` to prevent credential leaks.

---

## 🎯 Key Performance Indicators (KPIs) & QA Metrics

- 🇺🇸 **US CPI Monthly Growth:** Tracking the "sticky" inflation trend in the US.
- 🇯🇵 **Japan CPI Flatline:** Analyzing the multi-decade stagnation in Japanese price levels.
- ↔️ **Inflation Spread:** Measuring the delta between US and Japan inflation rates.
- 📉 **Rolling Volatility:** Identifying shifts in price stability over a 12-month window.
- ✅ **Variance Trace:** Automated QA check comparing API results against a fixed benchmark (Tolerance: < 0.001).

---

## 📈 Key Insights

- **Structural Decoupling:** Since the mid-1980s, Japan has transitioned from a high-growth economy to a "flat" inflation regime, while the US has maintained a consistent upward trajectory.
- **The 2021-2024 Surge:** The "Spread" (US-Japan gap) reached historical peaks during the post-pandemic recovery, driven primarily by US price volatility rather than Japanese movements.
- **Correlation Duality:** While US and Japan CPI show a high long-term correlation (0.89), the **Inflation Spread** is almost entirely driven by US movements (0.96 correlation), making Japan a "constant" in the macro equation.
- **Policy Divergence:** The widening spread explains the recent pressure on the USD/JPY exchange rate and the diverging paths of the Federal Reserve vs. the Bank of Japan.

---

## 🔍 Professional Features (The "Analyst" Edge)

- **Production-Grade Error Handling:** The script includes a retry mechanism for API calls to handle vendor server instability or VPN lag.
- **Automated QA Layer:** A custom validation function "flags" any data point that doesn't tie to institutional benchmarks—mirroring the "Check and Trace" requirements of SP2 Analytics.
- **Publication-Ready Excel:** The final export isn't just a CSV; it is a formatted Excel report with bold headers, institutional color schemes, and red-flagging for outliers (spread > 165).

---

## 📚 Data Story

The US-Japan inflation narrative is a tale of two regimes. While the US economy faces "sticky" inflation requiring aggressive rate hikes, Japan has struggled to exit a "flat" price environment. This project demonstrates how a Python-driven approach can automate the tracking of these divergences, allowing research teams to spend less time on manual data entry and more time on high-level macro strategy.

**Recommendations for Junior Analysts:**
1. Monitor the spread for **Mean Reversion**; a sudden spike in Japan's CPI could trigger a global market shift.
2. Use standardized (Z-score) units when comparing CPI with other factors like GDP or Interest Rates.
3. Always implement a "Verification Layer" in scripts to ensure API data ties to official government releases.

---