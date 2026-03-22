# Architecture

## 10-Layer Fund Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│  Layer 10: FRONTENDS                                                │
│  ┌─────────────────────┐  ┌──────────────────────────────────────┐ │
│  │  Public Analytics    │  │  Private Fund Dashboard              │ │
│  │  frontend/           │  │  frontend-fund/                      │ │
│  │  sp-index-lab.vercel │  │  sp-fund.vercel.app (auth-gated)    │ │
│  └─────────────────────┘  └──────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 9: REPORTING — Jinja2 + weasyprint PDF tearsheets           │
│  src/reporting/tearsheet.py, bhb_attribution.py                    │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 8: RISK MANAGEMENT — VaR/CVaR, circuit breakers             │
│  src/risk/var_calculator.py, circuit_breaker.py, risk_snapshot.py  │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 7: EXECUTION — Broker-agnostic order routing                │
│  BrokerInterface ABC → PaperBroker → AlpacaBroker → IBKRBroker    │
│  src/execution/broker.py, paper_broker.py, get_broker()            │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 6: TRADING SYSTEM — 3 strategy pods                         │
│  PodBase ABC → PassiveCore (70%) + VolOverlay (15%) + Active (15%) │
│  src/trading/pods/passive_core.py, vol_overlay.py, active.py       │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 5: OPTIMIZER — Portfolio construction                       │
│  HRP weights, LightGBM factor scoring, ensemble                   │
│  src/optimizer/hrp.py, factor_model.py, ensemble.py                │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 4: REGIME DETECTION — Market state classification           │
│  3-state Gaussian HMM (bull/neutral/bear)                          │
│  src/optimizer/regime.py                                           │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 3: INDEX CONSTRUCTION — 4 derived indices                   │
│  Mirror, Equal, SP-20 Alpha, SP-N Alpha                            │
│  src/indices/mirror.py, equal.py, alpha.py, spn_alpha.py          │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 2: PROOF ENGINE — Concentration analytics                   │
│  Variance decomposition, R² curve, weight analysis                 │
│  src/proof/concentration.py                                        │
├─────────────────────────────────────────────────────────────────────┤
│  Layer 1: DATA PIPELINE — Market data ingestion                    │
│  yfinance (equities) + Polygon.io (options, Phase 2) + FRED       │
│  src/data/fetcher.py, storage.py, fred_loader.py                  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Broker-agnostic execution | ABC interface lets us swap PaperBroker → Alpaca → IBKR without touching strategy code |
| Pod-based strategy architecture | Each pod is independently testable, allocatable, and killable |
| Pre-computed frontend | Zero server-side logic — all analytics serialize to JSON, served from CDN |
| Two separate frontends | Public site for marketing/research; private dashboard for fund ops (different auth, different data) |
| Parquet over CSV | 10-50x compression, type preservation, columnar access for analytics |
| HRP over MVO | HRP doesn't require covariance matrix inversion — more stable with 20-30 stocks |
| Circuit breakers in risk layer | Hard stops at 15% drawdown prevent catastrophic loss before human review |

---

## Data Flow

### Analytics Path (public site)
```
yfinance → Parquet → concentration proof → JSON → Vercel CDN → Browser
```

### Trading Path (fund operations)
```
yfinance → Parquet → regime detection → optimizer → pod signals
  → BrokerInterface.submit_order() → PaperBroker (simulated fills)
  → RiskSnapshot → tearsheet PDF → fund dashboard
```

### Daily Automation
```
GitHub Actions (22:30 UTC weekdays)
  ├── daily_update.yml: prices → Parquet → JSON → git push → Vercel redeploy
  └── paper_trading.yml: signals → orders → fills → risk check → tearsheet
```

---

## Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Frontend | Next.js 16 (App Router) | Static export, Vercel-native |
| Fund dashboard | Next.js + auth middleware | Gated access for fund data |
| Python analytics | pandas + sklearn | Ecosystem maturity |
| Portfolio optimization | PyPortfolioOpt (HRP) | Hierarchical risk parity out of the box |
| ML signals | LightGBM | Fast tabular training, factor model scoring |
| Regime detection | hmmlearn | Gaussian HMM, scikit-learn compatible |
| Reporting | Jinja2 + weasyprint | HTML → PDF tearsheets |
| Broker (paper) | Custom PaperBroker | Simulated fills with slippage model |
| Broker (live) | Alpaca API | Commission-free, REST + WebSocket |
| CI/CD | GitHub Actions | Free tier, two workflows |
| Package manager | uv (Python), npm (JS) | uv: 10-100x faster than pip |

---

## Infrastructure Cost

| Service | Phase 2 (Paper) | Phase 3 (Live) |
|---------|-----------------|----------------|
| Vercel (x2) | $0 (Hobby) | $20/mo (Pro) |
| GitHub Actions | $0 | $0 |
| Polygon.io | $0 (free tier) | $29/mo |
| Alpaca | — | $0 (commission-free) |
| **Total** | **$0/month** | **~$49/month** |
