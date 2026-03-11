# S&P Index Lab — Wiki

**20 stocks. 94.9% of the S&P 500. Better returns.**

S&P Index Lab is an AI-powered portfolio analytics platform that proves the S&P 500 is effectively a ~20-stock index, then builds optimized derived indices that outperform it.

## Key Results

| Metric | Value |
|--------|-------|
| R² at N=20 | **94.9%** |
| SP-20 Mirror CAGR | **15.3%** |
| S&P 500 CAGR | **11.3%** |
| Annualized Alpha | **+4.0%** |
| Sharpe (Mirror) | **0.68 vs 0.54** |

> **Live site**: [sp-index-lab.vercel.app](https://sp-index-lab.vercel.app)
> **GitHub**: [github.com/zayansalman/sp-index-lab](https://github.com/zayansalman/sp-index-lab)

---

## Wiki Pages

| Page | What it covers |
|------|---------------|
| [[Architecture]] | System design, stack decisions, data flow, infrastructure |
| [[Data-Pipeline]] | How data flows from yfinance → Parquet → JSON → frontend |
| [[Frontend-Guide]] | Component map, animation system, design tokens, state machine |
| [[Research]] | Concentration thesis, methodology, results, known limitations |
| [[Development-Setup]] | Local setup for both Python backend and React frontend |
| [[Deployment-Guide]] | Vercel config, GitHub Actions CI/CD, environment secrets |
| [[Roadmap]] | Issue tracker, phases, future ML optimizer and backtesting engine |

---

## Project Structure

```
sp-index-lab/
├── src/                    # Python analytics (proof, data, optimizer)
├── scripts/                # CLI scripts (export, daily update, backfill)
├── frontend/               # Next.js 16 React app
│   ├── app/                # App Router pages (/, /lab)
│   ├── components/         # Machine visualization + results panel
│   ├── hooks/              # useLabData, useMachineState
│   └── public/data/        # Pre-computed JSON (8 files)
├── data/                   # Parquet files (gitignored except .gitkeep)
├── tests/                  # pytest test suite
└── .github/workflows/      # Daily price update automation
```

---

## The Thesis in One Sentence

When you buy an S&P 500 index fund, you're making a concentrated bet on ~20 mega-cap stocks — the other 480 add less than 5% of explanatory power. This project quantifies that, builds a better product, and shows an AI optimizer can extract alpha from the inefficiency.

See [[Research]] for the full breakdown.
