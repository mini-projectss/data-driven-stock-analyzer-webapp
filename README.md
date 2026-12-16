<div align="center">
  <img src="assets/logo1.png" alt="Data-Driven Stock Analyzer Logo" width="120" height="120" />
  <h1>Data-Driven Stock Analyzer & Quantitative Forecasting Engine</h1>
  <p><strong>Full-Stack Financial Intelligence, Indian Equity Analytics (NSE/BSE 500), & Deep-Learning Price Forecasting Platform</strong></p>

  <!-- Hero Identity Matrix (style=for-the-badge — Ref 1) -->
  <p>
    <img src="https://img.shields.io/badge/MARKETS-NSE_%7C_BSE_500-0052CC?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Markets NSE BSE 500" />
    <img src="https://img.shields.io/badge/ARCHITECTURE-4--LAYER_FULL--STACK-1E293B?style=for-the-badge&logo=stackshare&logoColor=white" alt="4-Layer Architecture" />
    <img src="https://img.shields.io/badge/FRONTEND-REACT_18_%2B_TYPESCRIPT-0284C7?style=for-the-badge&logo=react&logoColor=white" alt="React TypeScript" />
    <img src="https://img.shields.io/badge/BACKEND-FASTAPI_%2B_SQLITE-059669?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI SQLite" />
    <img src="https://img.shields.io/badge/AUTH-FIREBASE_AUTH-D97706?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase Auth" />
  </p>
</div>

---

## Overview

The **Data-Driven Stock Analyzer** is an end-to-end quantitative market intelligence and equity forecasting platform tailored for Indian capital markets (**NSE 500** and **BSE 500**). It combines real-time market telemetry, corporate insider & political trading disclosures, Google Trends retail sentiment tracking, financial news aggregation, and machine-learning price trajectory forecasting into a unified, responsive web interface.

---

## Key Platform Capabilities

* **Interactive Market Dashboard (`DashboardPage.tsx`)**
  * Real-time market index overview cards (`IndexCards.tsx`), interactive historical candlestick/line charts (`MainChart.tsx`), sector/market-cap heatmaps (`Treemap.tsx`), and filterable equity data tables (`DataTable.tsx`).
* **AI Price Prediction & Forecasting Engine (`PredictionEnginePage.tsx`)**
  * Powered by `prediction.py` and `predict_forecast.py`, generating multi-horizon equity price projections stored as structured CSV artifacts (`*_NS_prediction.csv`, `*_BO_prediction.csv`) and served via `prediction_api.py`.
  * Includes an algorithmic **Market Screener** (`MarketScreener.tsx`), interactive forecast confidence bands (`PredictionChart.tsx`), and granular tabular projections (`PredictionDataTable.tsx`).
* **Corporate Insider & Political Trading Tracker (`PoliticalTradingPage.tsx`)**
  * Parses multi-year institutional and corporate insider equity disclosures (`CF-Insider-Trading-equities-27-10-2024-to-27-10-2025.csv` & `insider.json`) alongside political trade feeds (`political_api.py`) with dynamic filtering (`FiltersBar.tsx`) and sentiment summaries (`TrendSummaryCard.tsx`).
* **Retail Search Momentum & Google Trends (`GoogleTrendsPage.tsx`)**
  * Tracks search interest spikes across NSE/BSE tickers to correlate retail attention with price and volume anomalies (`TrendsChart.tsx`, `TrendsTable.tsx`).
* **Financial News & Catalyst Feed (`NewsFeedPage.tsx`)**
  * Aggregates real-time market-moving headlines and ticker-specific news catalysts via `news_api.py` and `NewsTable.tsx`.
* **User Authentication & Persistent Watchlists (`AuthPage.tsx`, `ProfilePage.tsx`)**
  * Secure authentication via Firebase (`src/firebase.ts`) with personalized watchlists (`EnhancedWatchlist.tsx`, `Watchlist.tsx`) and account management (`AccountSettings.tsx`).

---

## 4-Layer System Architecture

<p>
  <!-- Tech Stack & Runtimes (style=flat with logos — Ref 3) -->
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/FastAPI-0.110+-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PyTorch_%2F_ML-Forecasting-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch ML" />
  <img src="https://img.shields.io/badge/SQLite-stocks.db-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/React-18.x-61DAFB?style=flat&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-Bundler-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-UI-06B6D4?style=flat&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Firebase-Auth-FFCA28?style=flat&logo=firebase&logoColor=black" alt="Firebase" />
</p>

```text
+-----------------------------------------------------------------------------------+
| LAYER 1: PRESENTATION & VISUALIZATION (React + TypeScript + Vite + Tailwind/Radix)|
|  ├── Landing & Auth: LandingPage.tsx, AuthPage.tsx, Firebase Auth                 |
|  ├── Analytics Views: DashboardPage, PredictionEnginePage, GoogleTrendsPage       |
|  └── Intelligence Feeds: PoliticalTradingPage, NewsFeedPage, ProfilePage          |
+-----------------------------------------------------------------------------------+
                                         │ REST / JSON
                                         ▼
+-----------------------------------------------------------------------------------+
| LAYER 2: API GATEWAY & MICRO-ROUTERS (FastAPI — stock-analyzer-backend/)          |
|  ├── Core Market: main.py, header_api.py, indices_api.py, treemap_api.py          |
|  ├── Screening & ML: prediction_api.py, marketscreener_api.py, datatable_api.py   |
|  └── Alternative Data: political_api.py, news_api.py, watchlist_api.py            |
+-----------------------------------------------------------------------------------+
                                         │ Batch & Inference
                                         ▼
+-----------------------------------------------------------------------------------+
| LAYER 3: QUANTITATIVE & ML PIPELINE (Root Python Engines)                         |
|  ├── Forecasting Core: prediction.py (44.8 KB), predict_forecast.py               |
|  └── Data Ingestion & Sync: updater.py (22.5 KB), update_data.py                  |
+-----------------------------------------------------------------------------------+
                                         │ Persistence & Cache
                                         ▼
+-----------------------------------------------------------------------------------+
| LAYER 4: STORAGE & TICKER UNIVERSE (SQLite + CSV Datasets)                        |
|  ├── Relational Store: data/stocks.db (5.76 MB historical OHLCV & fundamentals)   |
|  ├── Forecast Cache: stock-analyzer-backend/data/temp/predictions/*.csv           |
|  └── Universe & Filings: ind_nse500list.csv, ind_bse500list.csv, Insider CSVs     |
+-----------------------------------------------------------------------------------+
```

---

## Metrics & Telemetry Benchmarks

<!-- AI Benchmarks & Telemetry Strip (style=flat-square — Ref 2) -->
<p>
  <img src="https://img.shields.io/badge/EQUITY_UNIVERSE-NSE_500_%2B_BSE_500-1D4ED8?style=flat-square" alt="Equity Universe" />
  <img src="https://img.shields.io/badge/HISTORICAL_DB-5.76_MB_SQLITE-047857?style=flat-square" alt="Historical DB" />
  <img src="https://img.shields.io/badge/INSIDER_FILINGS-5.31_MB_(12--MONTH_WINDOW)-B45309?style=flat-square" alt="Insider Filings" />
  <img src="https://img.shields.io/badge/API_MODULES-11_FASTAPI_ROUTERS-6D28D9?style=flat-square" alt="API Modules" />
  <img src="https://img.shields.io/badge/UI_PRIMITIVES-45%2B_SHADCN%2FRADIX_COMPONENTS-BE123C?style=flat-square" alt="UI Primitives" />
</p>

| Telemetry Dimension | Specification / Coverage | Source Artifact |
| :--- | :--- | :--- |
| **Tracked Ticker Universe** | Full NSE 500 & BSE 500 equity lists + extended NSE ticker mapping (`152 KB`) | `ind_nse500list.csv`, `ind_bse500list.csv`, `nse_tickers.csv` |
| **Core Market Database** | Local SQLite relational store (`5.76 MB`) for low-latency OHLCV queries | `data/stocks.db` |
| **Insider Disclosure Dataset** | 1-year corporate insider equity transactions (`27-10-2024` to `27-10-2025`, `5.31 MB`) | `CF-Insider-Trading-equities-27-10-2024-to-27-10-2025.csv` |
| **Pre-Computed Forecast Store** | Ticker-level `.NS` and `.BO` prediction time-series CSV caches | `stock-analyzer-backend/data/temp/predictions/` |
| **Backend API Surface** | Modular REST endpoints for indices, treemaps, screeners, news, political trades & forecasts | `stock-analyzer-backend/*.py` |

---

## Repository Structure

```text
data-driven-stock-analyzer-webapp-main/
├── assets/                          # Brand assets (logo1.png)
├── data/
│   ├── stocks.db                    # Primary SQLite market database
│   └── temp/predictions/            # Cached forecast CSV outputs
├── public/                          # Static ticker lists (tickersnse.txt, tickersbse.txt)
├── src/
│   ├── components/
│   │   ├── auth/                    # AuthForm.tsx
│   │   ├── dashboard/               # DashboardHeader, IndexCards, MainChart, Treemap, DataTable
│   │   ├── landing/                 # HeroSection, FeaturesSection, TrustBand
│   │   ├── layout/                  # Header.tsx
│   │   ├── news/                    # NewsTable.tsx
│   │   ├── political/               # FiltersBar, TradesList, TrendSummaryCard
│   │   ├── prediction/              # MarketScreener, PredictionChart, PredictionDataTable, Watchlist
│   │   ├── profile/                 # AccountSettings, EnhancedWatchlist, UserProfile
│   │   ├── trends/                  # TrendsChart, TrendsTable
│   │   └── ui/                      # 45+ accessible Shadcn/Radix UI components
│   ├── pages/                       # Top-level route views (Dashboard, PredictionEngine, Trends, etc.)
│   ├── styles/                      # Global CSS & Tailwind configurations
│   ├── utils/                       # tickerLoader.ts
│   ├── App.tsx                      # Root application router & layout shell
│   └── firebase.ts                  # Firebase client initialization
├── stock-analyzer-backend/
│   ├── data/temp/predictions/       # Per-ticker NSE (_NS) & BSE (_BO) prediction CSVs
│   ├── main.py                      # FastAPI application entrypoint
│   ├── prediction_api.py            # ML forecast serving & screening endpoints
│   ├── header_api.py                # Ticker metadata & live quote header service
│   ├── marketscreener_api.py        # Multi-factor technical & fundamental screener
│   ├── political_api.py             # Insider & political trade analytics API
│   ├── news_api.py                  # Financial news aggregator API
│   ├── indices_api.py               # Benchmark index telemetry API
│   ├── treemap_api.py               # Sector heatmap aggregation API
│   ├── datatable_api.py             # Paginated equity table API
│   ├── watchlist_api.py             # User watchlist persistence API
│   └── requirements.txt             # Python backend dependencies
├── prediction.py                    # Core ML training & inference pipeline
├── predict_forecast.py              # CLI / batch forecast runner
├── updater.py                       # Automated market & filing data ingestion engine
├── update_data.py                   # Incremental database synchronization script
├── package.json                     # Frontend dependencies & Vite scripts
└── vite.config.ts                   # Vite build & proxy configuration
```

---

## Getting Started

### Prerequisites

* **Node.js** `v18+` and `npm`
* **Python** `3.11+` and `pip`
* A configured **Firebase Project** (for Authentication)

### 1. Environment Configuration

Create or verify the `.env` file in the project root with your Firebase and API keys:

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_API_BASE_URL=http://localhost:8000
```

### 2. Backend & ML Pipeline Setup

```bash
# Navigate to the FastAPI backend directory
cd stock-analyzer-backend

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt

# Launch the FastAPI server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

*(Optional)* To refresh market data in `data/stocks.db` or regenerate ticker forecasts from the project root:

```bash
python update_data.py
python predict_forecast.py
```

### 3. Frontend Setup

```bash
# From the repository root
npm install

# Start the Vite development server
npm run dev
```

The application will be available at `http://localhost:5173` (or the port configured in `vite.config.ts`).

---

## Data Attribution & Disclaimer

* **Market & Disclosure Data:** Equity symbols and insider transaction records are sourced from NSE/BSE public disclosures (`ind_nse500list.csv`, `ind_bse500list.csv`, and corporate filing archives). See `src/Attributions.md` for third-party asset and library notices.
* **Financial Disclaimer:** This software is intended strictly for quantitative research, educational analysis, and informational purposes. Machine-learning price forecasts (`prediction.py`) do not constitute financial or investment advice.
