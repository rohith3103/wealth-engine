# Wealth Intelligence Monitor

Automated Python market-intelligence monitoring loop that tracks macro-sensitive news, fetches 15-minute market data, scores news/price divergence, logs cycle history to DuckDB, visualizes metrics in a Streamlit dashboard, generates plain-English summaries with Gemini, and sends optional Telegram alerts.

Includes a standalone IPO Grey Market Premium (GMP) scanner and scheduled execution workflows via GitHub Actions and Windows PowerShell helpers.

> **Disclaimer:** This project does **not** place trades or submit orders to any brokerage (e.g., Zerodha). Confidence scores are heuristic and do not guarantee edge or execution quality. All API keys are loaded from environment variables or a local `.env` file and are never hardcoded.

## Overview & Key Features

- **Macro News Ingestion (`wealth_monitor/news.py`):** Pulls market-moving headlines via NewsAPI using configurable lookback hours and headline limits.
- **Market Data & Weekend Mode (`wealth_monitor/markets.py`):** Fetches 15-minute market snapshots via `yfinance`. On Saturdays and Sundays (`weekday >= 5`), automatically switches to a weekend Monday-gap workflow and scrapes a public GIFT NIFTY quote page (configurable via `GIFT_NIFTY_URL`) for the latest available weekend reference.
- **Assessment Engine & Risk Sizing (`wealth_monitor/engine.py`, `wealth_monitor/screener.py`):** Evaluates news/price divergence, sizes intraday setups using `AVAILABLE_CAPITAL`, `RISK_PER_TRADE`, and `RISK_CAP_PCT`, and applies a conservative kill-switch (`STATUS: MONITORING - NO TRADE`) when confidence is below threshold or risk checks fire.
- **Reporting & Alerts (`wealth_monitor/reporting.py`):** Writes timestamped Markdown, JSON, and plain-English summary files (generated via `google-genai`) under `reports/`, and pushes summaries to Telegram when credentials are configured.
- **DuckDB Storage & Streamlit Dashboard (`wealth_monitor/database.py`, `dashboard.py`):** Logs cycle history (timestamp, fear score, dominant theme, India VIX, recommended asset, action taken, position size) in `wealth_logs.duckdb` and visualizes fear-score trends and recent actions via Streamlit.
- **Standalone IPO Scanner (`ipo_scanner.py`):** Scrapes `ipowatch.in` for upcoming mainboard IPOs and Grey Market Premium (GMP) data using `requests` and `BeautifulSoup`, generates a plain-English summary via Gemini (with fallback summary), optionally sends a Telegram alert, and saves `ipo_scan_*.json` and `ipo_summary_*.txt` reports under `reports/`.
- **Offline Demo Mode (`wealth_monitor/demo.py`):** Supports end-to-end verification using synthetic data without requiring external API keys (`python run_cycle.py --demo`).

## Tech Stack

- **Language:** Python
- **Market & Web Data:** `yfinance`, `requests`, `beautifulsoup4`
- **LLM Synthesis:** `google-genai` (Gemini API)
- **Storage & Analytics:** `duckdb`, `pandas`, `matplotlib`
- **Dashboard:** `streamlit`
- **Automation:** GitHub Actions (`.github/workflows/market_loop.yml`, `.github/workflows/ipo_scanner.yml`), PowerShell (`run_loop.ps1`, `register_task.ps1`)
- **Notifications:** Telegram Bot API (optional)

## Project Structure

```text
wealth-engine/
├── .github/workflows/
│   ├── ipo_scanner.yml
│   └── market_loop.yml
├── wealth_monitor/
│   ├── __init__.py
│   ├── config.py
│   ├── database.py
│   ├── demo.py
│   ├── engine.py
│   ├── markets.py
│   ├── models.py
│   ├── news.py
│   ├── reporting.py
│   └── screener.py
├── .env.example
├── .gitignore
├── README.md
├── dashboard.py
├── ipo_scanner.py
├── register_task.ps1
├── requirements.txt
├── run_cycle.py
└── run_loop.ps1
```

## Environment Variables

Copy `.env.example` to `.env` (or export these variables in your shell/CI secrets):

| Variable | Example / Default | Purpose |
| --- | --- | --- |
| `NEWSAPI_KEY` | `replace_me` | API key for NewsAPI headline ingestion |
| `GEMINI_API_KEY` | `replace_me` | API key for Gemini summary generation (`google-genai`) |
| `TELEGRAM_BOT_TOKEN` | `replace_me` | Optional Telegram bot token for alerts |
| `TELEGRAM_CHAT_ID` | `replace_me` | Optional Telegram chat ID for alerts |
| `TIMEZONE` | `Asia/Kolkata` | Timezone used for timestamps and weekend detection |
| `NEWS_LOOKBACK_HOURS` | `12` | Lookback window for news queries |
| `NEWS_LIMIT` | `20` | Maximum number of headlines fetched per cycle |
| `AVAILABLE_CAPITAL` | `50000` | Capital input for intraday position sizing |
| `RISK_PER_TRADE` | `0.02` | Fractional risk per trade |
| `RISK_CAP_PCT` | `1.5` | Risk cap percentage |
| `GIFT_NIFTY_URL` | `https://www.icicidirect.com/equity/index/gift-nifty` | Public URL scraped for weekend GIFT NIFTY quotes |

## Setup & Usage

### 1. Create a virtual environment and install dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configure environment variables

```powershell
copy .env.example .env
# Edit .env with your API keys and preferred settings
```

### 3. Run commands

```powershell
# Run a demo monitoring cycle using synthetic data (no external APIs required)
python run_cycle.py --demo

# Run a live market-monitoring cycle
python run_cycle.py

# Run the standalone IPO GMP scanner
python ipo_scanner.py

# Launch the Streamlit analytics dashboard (reads wealth_logs.duckdb)
streamlit run dashboard.py
```

### 4. Local 15-Minute Scheduling (Windows, Optional)

- `run_loop.ps1` keeps the monitoring process running and triggers a cycle every 15 minutes.
- `register_task.ps1` registers a Windows Scheduled Task that runs every 15 minutes.

Neither helper is auto-enabled.

## Outputs

Each monitoring cycle writes timestamped files under `reports/`:

- `cycle_YYYYMMDD_HHMMSS.md`
- `cycle_YYYYMMDD_HHMMSS.json`
- `english_summary_YYYYMMDD_HHMMSS.txt`

The IPO scanner writes:

- `ipo_scan_YYYYMMDD_HHMMSS.json`
- `ipo_summary_YYYYMMDD_HHMMSS.txt`
