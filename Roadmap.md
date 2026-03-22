# Roadmap

## Fund Phases

| Phase | Description | Target | Status |
|-------|-------------|--------|--------|
| Phase 1 | Analytics platform + concentration proof | Complete | Done |
| Phase 2 | Paper trading infrastructure | Q2 2026 | In Progress |
| Phase 3 | Live trading (Alpaca, $10K seed) | Q3 2026 | Planned |
| Phase 4 | Scale (IBKR, institutional) | Q4 2026 | Planned |

---

## 12-Sprint Overview

Sprints are 2-week cycles. See [[Sprint-Roadmap]] for the detailed breakdown with issue counts.

| Sprint | Name | Priority | Target |
|--------|------|----------|--------|
| S1 | Foundation + HRP Optimizer | P0 | Apr 1-14 |
| S2 | Factor Model + Regime Detection | P0 | Apr 15-28 |
| S3 | Index Classes + Backtesting | P0 | Apr 29 - May 12 |
| S4 | Paper Trading Core | P0 | May 13-26 |
| S5 | Risk Management | P0 | May 27 - Jun 9 |
| S6 | Reporting + Tearsheets | P1 | Jun 10-23 |
| S7 | Fund Dashboard MVP | P1 | Jun 24 - Jul 7 |
| S8 | Vol Overlay + Options | P1 | Jul 8-21 |
| S9 | Active Trading Pod | P1 | Jul 22 - Aug 4 |
| S10 | 90-Day Paper Validation | P1 | Aug 5-18 |
| S11 | Live Trading Prep | P2 | Aug 19 - Sep 1 |
| S12 | Go-Live + Monitoring | P2 | Sep 2-15 |

---

## Milestone Gates

Each phase transition requires passing a gate:

**Phase 1 → 2**: Concentration proof published, public site live, daily automation working.

**Phase 2 → 3**: 90-day paper trading with Sharpe > 0.5, max drawdown < 20%, all circuit breakers tested, tearsheet generation automated.

**Phase 3 → 4**: 6-month live track record, consistent alpha generation, risk systems proven in production.

---

## Completed Work (Phase 1)

- Data pipeline (yfinance → Parquet → JSON)
- Concentration proof (R²=94.9% at N=20)
- Mirror + Equal index construction
- Public Next.js frontend with machine visualization
- Vercel deployment + daily GitHub Actions automation
- Wiki documentation

---

## Technical Debt

Items to address before Phase 3:
- `src/optimizer/__init__.py` — stub, needs HRP implementation
- `src/indices/__init__.py` — stub, needs index class hierarchy
- `src/backtest/__init__.py` — stub, needs walk-forward engine
- Test coverage target: 80% for all trading/execution/risk modules
- Point-in-time constituent data to fix survivorship bias
