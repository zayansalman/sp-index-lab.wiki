# S&P Index Lab — Wiki

**20 stocks. 94.9% of the S&P 500. Now we trade it.**

S&P Index Lab started as a research project proving the S&P 500 is effectively a ~20-stock index. It has evolved into **SP-N Alpha** — an AI-powered hedge fund infrastructure that exploits this concentration inefficiency.

## Key Results

| Metric | Value |
|--------|-------|
| R² at N=20 | **94.9%** |
| SP-20 Mirror CAGR | **15.3%** vs S&P 500 11.3% |
| Annualized Alpha | **+4.0%** |
| Sharpe (Mirror) | **0.68 vs 0.54** |

## Fund Phases

| Phase | Description | Status |
|-------|-------------|--------|
| Phase 1 | Analytics platform + concentration proof | Complete |
| Phase 2 | Paper trading with HRP + LightGBM + HMM | In Progress |
| Phase 3 | Live trading (Alpaca) with $10K seed | Q3 2026 |
| Phase 4 | Scale to IBKR + institutional broker | Q4 2026 |

## SP-N Alpha Strategy

Three strategy pods with strict allocation:

| Pod | Allocation | Strategy |
|-----|-----------|----------|
| Passive Core | 70% | HRP-optimized top-N holdings |
| Vol Overlay | 15% | VIX-based hedging, options (Phase 2) |
| Active Trading | 15% | Pairs trading, mean reversion signals |

> **Public site**: [sp-index-lab.vercel.app](https://sp-index-lab.vercel.app)
> **GitHub**: [github.com/zayansalman/sp-index-lab](https://github.com/zayansalman/sp-index-lab)

---

## Wiki Pages

| Page | What it covers |
|------|---------------|
| [[Architecture]] | 10-layer fund architecture, data flow, design decisions |
| [[Data-Pipeline]] | yfinance + Polygon.io + FRED, Parquet storage |
| [[Research]] | Concentration thesis + active strategy rationale |
| [[Trading-System]] | Strategy pods, signal generation, PodBase ABC |
| [[Execution-Layer]] | BrokerInterface, PaperBroker, order routing |
| [[Risk-Management]] | VaR/CVaR, circuit breakers, RiskSnapshot |
| [[Fund-Operations]] | Paper trading pipeline, tearsheets, go-live checklist |
| [[Frontend-Guide]] | Public site + fund dashboard components |
| [[Development-Setup]] | Local setup for Python, Node, and fund systems |
| [[Deployment-Guide]] | Two Vercel deployments, GitHub Actions workflows |
| [[Roadmap]] | High-level phases and milestone tracker |
| [[Sprint-Roadmap]] | 12-sprint breakdown with issue counts and dependencies |

---

## Project Structure

```
sp-index-lab/
├── src/
│   ├── proof/              # Concentration analytics
│   ├── data/               # Fetcher, storage, FRED loader
│   ├── optimizer/           # HRP, LightGBM factor model
│   ├── indices/             # Mirror, Equal, Alpha, SP-N index classes
│   ├── trading/             # Strategy pods (PassiveCore, VolOverlay, ActiveTrading)
│   ├── execution/           # BrokerInterface ABC, PaperBroker, AlpacaBroker
│   ├── risk/                # VaR/CVaR, circuit breakers, RiskSnapshot
│   ├── reporting/           # Tearsheet PDF, BHB attribution
│   └── backtest/            # Walk-forward engine, metrics
├── scripts/                 # CLI (export, daily_update, paper_trade)
├── frontend/                # Public Next.js analytics site
├── frontend-fund/           # Private fund dashboard (Next.js)
├── data/                    # Parquet files
├── tests/                   # pytest suite
└── .github/workflows/       # daily_update + paper_trading
```

---

## The Thesis in One Sentence

The S&P 500 is a concentrated bet on ~20 mega-cap stocks — we prove it, replicate it cheaper, and build an AI trading system that extracts alpha from the structural inefficiencies this concentration creates.
