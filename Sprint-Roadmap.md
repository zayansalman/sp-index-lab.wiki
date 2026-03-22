# Sprint Roadmap

12 two-week sprints from April to September 2026. Milestones are tracked as GitHub Milestones with linked issues.

---

## Sprint 1: Foundation + HRP Optimizer (Apr 1-14)

**Priority**: P0 | **Issues**: ~8

| Task | Description |
|------|-------------|
| HRP implementation | `src/optimizer/hrp.py` using PyPortfolioOpt |
| Covariance estimation | Ledoit-Wolf shrinkage for stable estimates |
| Weight constraints | Min 1%, max 20% per position |
| Rebalance logic | Quarterly schedule with drift-triggered interim |
| Unit tests | HRP weights sum to 1.0, constraints respected |
| Integration | HRP plugs into PassiveCore pod |

**Dependency**: None (starting point).

---

## Sprint 2: Factor Model + Regime Detection (Apr 15-28)

**Priority**: P0 | **Issues**: ~7

| Task | Description |
|------|-------------|
| LightGBM factor model | `src/optimizer/factor_model.py` — momentum, value, quality factors |
| Feature engineering | 20+ features from price/volume/fundamentals |
| HMM regime detector | `src/optimizer/regime.py` — 3-state Gaussian HMM |
| Regime integration | Adjust pod allocations based on bull/neutral/bear state |
| Backtesting hooks | Factor scores feed into walk-forward engine |
| Tests | Regime transitions, factor score stability |

**Dependency**: Sprint 1 (HRP feeds regime-adjusted weights).

---

## Sprint 3: Index Classes + Backtesting (Apr 29 - May 12)

**Priority**: P0 | **Issues**: ~8

| Task | Description |
|------|-------------|
| Index class hierarchy | Mirror, Equal, SP-20 Alpha, SP-N Alpha in `src/indices/` |
| Walk-forward backtester | `src/backtest/engine.py` — expanding window, no lookahead |
| Backtest metrics | Sharpe, Sortino, Calmar, max drawdown, turnover |
| Transaction cost model | 5 bps round-trip, quarterly rebalance |
| Backtest report | JSON output compatible with tearsheet renderer |
| Tests | Backtest reproduces known Mirror index results |

**Dependency**: Sprint 2 (factor model + regime for Alpha indices).

---

## Sprint 4: Paper Trading Core (May 13-26)

**Priority**: P0 | **Issues**: ~10

| Task | Description |
|------|-------------|
| PodBase ABC | `src/trading/pods/base.py` |
| PassiveCore pod | Full implementation with HRP + drift rebalancing |
| Signal aggregator | Merge signals from all pods, resolve conflicts |
| PaperBroker | Simulated fills with slippage model |
| BrokerInterface ABC | Abstract interface for broker-agnostic execution |
| get_broker() factory | Environment-based broker selection |
| paper_trade.py script | End-to-end paper trading pipeline |
| Position persistence | Parquet-based position and order history |
| Tests | Full pipeline: signal → order → fill → position update |

**Dependency**: Sprint 3 (index classes define what to trade).

---

## Sprint 5: Risk Management (May 27 - Jun 9)

**Priority**: P0 | **Issues**: ~7

| Task | Description |
|------|-------------|
| VaR/CVaR calculator | Historical simulation, 95% and 99% |
| Circuit breakers | 3-level system (5%/10%/15% drawdown) |
| RiskSnapshot | Point-in-time risk state dataclass |
| Pre-trade risk checks | Position limits, sector concentration, turnover |
| Post-trade risk checks | NAV update, breaker check, snapshot generation |
| Risk history persistence | `data/risk_history.parquet` |
| Tests | Circuit breaker triggers, VaR bounds |

**Dependency**: Sprint 4 (risk wraps around execution layer).

---

## Sprint 6: Reporting + Tearsheets (Jun 10-23)

**Priority**: P1 | **Issues**: ~6

| Task | Description |
|------|-------------|
| Jinja2 tearsheet template | HTML layout for PDF rendering |
| weasyprint PDF generation | `src/reporting/tearsheet.py` |
| BHB attribution | Allocation + selection + interaction decomposition |
| Pod performance attribution | Return contribution by pod |
| Trade log section | Recent orders with fill details |
| Tests | PDF renders without errors, attribution sums to active return |

**Dependency**: Sprint 5 (risk data feeds into tearsheet).

---

## Sprint 7: Fund Dashboard MVP (Jun 24 - Jul 7)

**Priority**: P1 | **Issues**: ~8

| Task | Description |
|------|-------------|
| Next.js scaffold | `frontend-fund/` with auth middleware |
| Dashboard page | NAV chart, daily P&L, key metrics |
| Positions page | Holdings table with drift indicators |
| Risk page | VaR gauges, drawdown chart, circuit breaker status |
| Tearsheet viewer | List + download historical PDFs |
| Vercel deployment | Second project: `sp-fund-dashboard` |
| Auth setup | Middleware-gated routes |

**Dependency**: Sprint 6 (tearsheets to display).

---

## Sprint 8: Vol Overlay + Options (Jul 8-21)

**Priority**: P1 | **Issues**: ~6

| Task | Description |
|------|-------------|
| Polygon.io integration | `src/data/polygon_loader.py` — options chains |
| VIX term structure analysis | Contango/backwardation detection |
| VolOverlay pod | Protective puts (bear), covered calls (bull) |
| Options pricing validation | Compare model vs market IV |
| Tests | Signal generation in each regime state |

**Dependency**: Sprint 4 (pod architecture), external API key.

---

## Sprint 9: Active Trading Pod (Jul 22 - Aug 4)

**Priority**: P1 | **Issues**: ~6

| Task | Description |
|------|-------------|
| Pairs identification | Cointegration tests on top-N pairs |
| Mean reversion signals | Z-score based entry/exit |
| LightGBM scoring | Factor model → stock ranking → tactical trades |
| Position sizing | Kelly criterion with half-Kelly adjustment |
| Max concurrent positions | Hard limit of 5 active trades |
| Tests | Pairs signals, factor scoring accuracy |

**Dependency**: Sprint 2 (factor model), Sprint 4 (pod architecture).

---

## Sprint 10: 90-Day Paper Validation (Aug 5-18)

**Priority**: P1 | **Issues**: ~4

| Task | Description |
|------|-------------|
| Monitoring automation | Daily risk checks, weekly summaries |
| Anomaly detection | Flag unusual fills, slippage, or risk metrics |
| Performance tracking | Running Sharpe, drawdown, alpha vs benchmark |
| Go/no-go decision | Review at day 45 and day 90 |

**Dependency**: All of Sprints 1-9 complete. 90-day clock starts here.

---

## Sprint 11: Live Trading Prep (Aug 19 - Sep 1)

**Priority**: P2 | **Issues**: ~5

| Task | Description |
|------|-------------|
| AlpacaBroker implementation | REST API integration, WebSocket for fills |
| Paper vs live comparison | Verify fills match paper simulation |
| Alpaca account setup | $10K seed, API keys in GitHub Secrets |
| Rollback procedure | Documented steps to halt and liquidate |
| FRED macro integration | `src/data/fred_loader.py` for regime features |

**Dependency**: Sprint 10 validation passed.

---

## Sprint 12: Go-Live + Monitoring (Sep 2-15)

**Priority**: P2 | **Issues**: ~4

| Task | Description |
|------|-------------|
| Live deployment | Switch `TRADING_MODE=alpaca` in production |
| Monitoring dashboard | Real-time P&L, risk alerts on fund dashboard |
| Alert system | Email on circuit breaker trips, failed orders |
| Post-launch review | Week 1 tearsheet, comparison to paper results |

**Dependency**: Sprint 11 complete, go-live checklist passed.

---

## Dependency Graph

```
S1 (HRP) → S2 (Factor+Regime) → S3 (Indices+Backtest) → S4 (Paper Trading)
                                                              │
S8 (Vol Overlay) ──────────────────────────────────────────────┤
S9 (Active Trading) ──────────────────────────────────────────┤
                                                              ▼
                                   S5 (Risk) → S6 (Reporting) → S7 (Dashboard)
                                                                      │
                                                              S10 (Validation)
                                                                      │
                                                              S11 (Live Prep)
                                                                      │
                                                              S12 (Go-Live)
```
