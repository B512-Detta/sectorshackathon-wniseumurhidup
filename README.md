---
title: Anomali IDX API
emoji: 📈
colorFrom: green
colorTo: gray
sdk: docker
app_port: 7860
pinned: false
---

# Anomali IDX + Valuation Gap

A daily watchlist that flags unusual trading volume on the Indonesia Stock Exchange (IDX) and compares each stock's valuation with its peers. Built for a Sectors hackathon using the [Sectors API](https://sectors.app).

> **Status:** the live demo is offline because the Sectors API used by this project is no longer available. The screenshot below shows the app while it was running.

<img src="web/screenshots/desktop.png" alt="Watchlist and stock detail view" width="600">

## Features
- Scans the 50 most traded stocks, skipping illiquid ones and likely corporate actions
- Detects volume anomalies with a modified z-score (median and MAD)
- Measures how far a stock's daily return diverges from its subsector peers
- Labels valuation using P/E, P/BV, and ROE against similar-sized peers
- Writes a short narrative in Indonesian with Gemini, with a template fallback

## How it works
`Sectors API → SQLite cache → scoring → FastAPI → React`

| Step | Rule |
|---|---|
| Liquidity | at least 20 days of data and average traded value of IDR 1 billion |
| Corporate action filter | skip a stock with a daily price move above 35% |
| Volume anomaly | absolute modified z-score above 3.5 against the previous 20 days |
| Composite score | 50% volume score, 50% peer divergence score |
| Explained / Unexplained | whether the anomaly is within 2 days of a quarterly financial data date |
| Valuation label | Potentially Undervalued, Value Trap Risk, Priced for Quality, or Overvalued Risk |

Detailed reports are fetched only for the top 15 candidates to limit API usage.

## Tech stack
Python, FastAPI, pandas, NumPy, SQLite, Google Gemini, React, Vite, Docker, Hugging Face Spaces, Vercel

## Project structure
```
src/        API client, pipeline, scoring, narrator, FastAPI app
web/        React frontend
scripts/    initial subsector cache
tests/      scoring unit tests
app.py      earlier Streamlit version of the UI
```

## Run locally

> Fetching data needs a working Sectors API, so the app cannot load new data at the moment. The unit tests still run without it.

Requirements: Python 3.11+, Node.js 20.19+ or 22.12+, and a Sectors API key.

Create a `.env` file in the project root:
```
SECTORS_API_KEY=your_key
GEMINI_API_KEY=            # optional, a template narrative is used if empty
ADMIN_TOKEN=               # optional, needed to force a data refresh
```

Backend:
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python scripts/init_cache.py          # once, fetches company names and subsectors
uvicorn src.api:app --reload --port 8000
```

Frontend, in a second terminal:
```bash
cd web
npm install
npm run dev                           # http://localhost:5173
```

Tests:
```bash
pip install pytest
python -m pytest
```

## API
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/watchlist` | Ranked watchlist |
| GET | `/api/stocks/{ticker}` | Stock detail, volume series, and narrative |
| POST | `/api/refresh` | Force a refresh (`X-Admin-Token` header) |

## Deployment
- **Backend:** Docker on Hugging Face Spaces. Set the keys as Space secrets.
- **Frontend:** Vercel, with `web` as the root directory and `VITE_API_BASE` pointing to the backend.
- **CORS:** set `ALLOWED_ORIGINS` if the frontend uses another domain.

## Limitations
- The Explained tag only compares dates. It does not check news or filings, or the date a report was published.
- The container does not run `init_cache.py`, so on a fresh deploy company names are missing and all stocks are treated as one peer group.
- Stocks without a mapped subsector are compared with each other, not with real sector peers.
- This is not investment advice.
