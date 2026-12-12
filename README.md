![Stock Charts · Streamlit · yfinance · Plotly](docs/assets/readme/hero.svg)

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#what-runs-locally"><strong>Data sources</strong></a> &nbsp; · &nbsp;
  <a href="app.py"><strong>Source</strong></a>
</p>

# Stock charts and market indicators

Select an NSE, NASDAQ or LSE ticker to explore historical prices. [The Streamlit app](app.py) combines Yahoo Finance data with a separate, optional direction classifier for supported stocks.

## Reading a price chart

| View | What to look for |
| --- | --- |
| Candlesticks | Compare open and close within one bar, then locate the high and low. |
| Bollinger bands | Change the moving average from 10 to 20 observations while leaving the symbol and dates unchanged. |
| Direction classifier | Check for a matching estimator and scaler before selecting a stock. |

**Why does the line start late?** [The chart code](app.py) takes the rolling mean of closing prices and adds or subtracts twice the rolling standard deviation. With a 20-row window, the first 19 rows have no complete window. Choose a longer range if the bands disappear.

## Quickstart

Run these commands from the repository root on macOS or Linux. In PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`.

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt streamlit plotly requests
```

### 2. Start the app

```bash
python -m streamlit run app.py
```

The charting interface also imports Streamlit and Plotly, which are absent from the dependency list.

Choose the market, ticker and date range in the sidebar. Start with the candlestick view. Change the moving-average window in the Bollinger band view to see how the reference changes for the same price series.

## What runs locally

![Choose a ticker → Load price bars → Plot indicators](docs/assets/readme/workflow.svg)

| Input | Role |
| --- | --- |
| [NSE](NSE.csv), [NASDAQ](nasdaq-listed.csv) and [LSE](LSE.csv) lists | Populate the market selector |
| Yahoo Finance via yfinance | Supplies historical observations and ticker details over the network |
| `models/` and `modelsNS/` | Store ticker-specific scaler and predictor pairs for NASDAQ and NSE respectively |

**Predict Stock** needs both files for the selected ticker. The LSE path is for charting. A source-only checkout may omit the CSVs and models, so use a full clone for the demo. If the provider returns no rows, check the symbol and date range before troubleshooting the classifier.

[MainTrainer.ipynb](MainTrainer.ipynb) and [ModelTrainer2.ipynb](ModelTrainer2.ipynb) contain the training work. The experimental classifier scores the direction of a price move. It does not measure investment returns.

Created by [Tanuj Jain](https://github.com/TANUJ0751).
