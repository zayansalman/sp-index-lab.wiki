# Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        VERCEL (CDN)                              │
│                                                                  │
│   Next.js 16 Static Site ─── React 19 + TypeScript              │
│   ┌───────────┐  ┌──────────────┐  ┌──────────────────────┐    │
│   │  Landing   │  │  Machine Lab │  │   Results Panel       │    │
│   │  Page (/)  │  │  Page (/lab) │  │  Charts + Metrics     │    │
│   └───────────┘  └──────┬───────┘  └──────────┬───────────┘    │
│                          │                      │                │
│                    Static JSON ──── /public/data/*.json          │
│                    (8 files, ~200KB total)                        │
└─────────────────────────┬───────────────────────────────────────┘
                          │ Pre-computed at build time
                          │
┌─────────────────────────┴───────────────────────────────────────┐
│                     BUILD PIPELINE                               │
│   scripts/export_frontend_data.py                                │
│   └── Parquet → analytics → JSON → frontend/public/data/        │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────────┐
│                   DATA LAYER (Python)                             │
│   src/proof/concentration.py ── Core analytics engine            │
│   src/data/storage.py ── load_parquet() / save_parquet()        │
│   src/data/fetcher.py ── yfinance with retry + validation       │
│   src/config.py ── TOP_50_TICKERS, thresholds, inception date   │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────┴───────────────────────────────────────┐
│                   AUTOMATION                                     │
│   GitHub Actions — cron weekdays 22:30 UTC                      │
│   └── fetch prices → update Parquet → export JSON → git push   │
│   Vercel — auto-deploys on every push to main                   │
└──────────────────────────────────────────────────────────────────┘
```

**Core design principle**: everything is pre-computed. The frontend is a static site with zero server-side logic. All analytics run in Python at build time, serialized to JSON, served from CDN. Latency < 200ms because there's no database query at read time.

---

## Stack Decisions

| Layer | Choice | Why |
|-------|--------|-----|
| Frontend | Next.js 16 (App Router) | Static export, Vercel-native, RSC support |
| UI | React 19 + TypeScript strict | Type safety critical for financial data transforms |
| Styling | Tailwind CSS v4 (`@theme inline`) | Utility-first, no runtime, custom tokens |
| Animation | Framer Motion 12 | React-native API, AnimatePresence, spring physics |
| Charts | Recharts 3 | Lightweight (~40KB), declarative, composable |
| Tooltips | Radix UI | Accessible by default, headless |
| Python analytics | pandas + sklearn | Ecosystem maturity, yfinance integration |
| Portfolio optimization | PyPortfolioOpt | HRP + MVO + Black-Litterman out of the box (planned) |
| ML | LightGBM | Fast tabular training, factor model scoring (planned) |
| Regime detection | hmmlearn | Gaussian HMM, scikit-learn API (planned) |
| Database | Supabase | Free PostgreSQL, 500MB, REST API |
| Deployment | Vercel Hobby | Next.js-native, edge CDN, zero-config |
| CI/CD | GitHub Actions | Free 2000 min/month, native integration |
| Package manager | uv (Python), npm (JS) | uv: 10–100× faster than pip |

---

## Data Flow

### Read path (user visits site)
```
Browser → Vercel CDN → Static HTML/JS bundle
        → fetch(/public/data/*.json) from CDN edge cache
        → useLabData hook: snake_case → camelCase transform
        → React renders charts + tables
```
No server round-trip. All data is pre-computed.

### Write path (daily automation)
```
GitHub Actions cron (22:30 UTC, weekdays)
  → python scripts/daily_update.py
    → yfinance.download(TOP_50_TICKERS + benchmarks)
    → validate → update Parquet → write data/
  → python scripts/export_frontend_data.py      ← not yet automated (issue #3)
    → load Parquet → run analytics → write JSON → frontend/public/data/
  → git add + commit + push
  → Vercel auto-deploys on push
```

### Transform layer (JSON → TypeScript)

Python exports `snake_case`; TypeScript expects `camelCase`. Eight transform functions in `hooks/useLabData.ts` handle this boundary.

| Python (JSON) | TypeScript |
|---------------|------------|
| `sp20_mirror` | `sp20Mirror` |
| `r_squared` | `rSquared` |
| `last_updated` | `lastUpdated` |
| `annualised_volatility` | `annualizedVolatility` |
| `max_drawdown` | `maxDrawdown` |
| `sharpe_ratio` | `sharpe` |

---

## Security

| Secret | Stored | Accessed by |
|--------|--------|-------------|
| `SUPABASE_URL` | GitHub Secrets + `.env` | GitHub Actions, local dev |
| `SUPABASE_KEY` | GitHub Secrets + `.env` | GitHub Actions, local dev |
| `SUPABASE_SERVICE_KEY` | GitHub Secrets only | GitHub Actions write ops only |

The frontend is fully static — no server-side secrets are exposed in client JS. `.env` is gitignored; `.env.example` provides the template.

---

## Infrastructure Cost

| Service | Tier | Current cost |
|---------|------|-------------|
| Vercel | Hobby (free) | $0 |
| Supabase | Free | $0 |
| GitHub Actions | Free | $0 |
| yfinance | Free | $0 |
| **Total** | | **$0/month** |
