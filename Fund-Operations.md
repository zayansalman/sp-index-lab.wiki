# Fund Operations

## Paper Trading Pipeline

The daily paper trading run executes 16 steps in sequence. This runs via `scripts/paper_trade.py` and the `paper_trading.yml` GitHub Actions workflow.

| Step | Action | Module |
|------|--------|--------|
| 1 | Fetch latest prices | `src/data/fetcher.py` |
| 2 | Update Parquet files | `src/data/storage.py` |
| 3 | Compute daily returns | pandas |
| 4 | Run regime detection (HMM) | `src/optimizer/regime.py` |
| 5 | Generate PassiveCore signals | `src/trading/pods/passive_core.py` |
| 6 | Generate VolOverlay signals | `src/trading/pods/vol_overlay.py` |
| 7 | Generate ActiveTrading signals | `src/trading/pods/active_trading.py` |
| 8 | Aggregate signals | `src/trading/aggregator.py` |
| 9 | Pre-trade risk check | `src/risk/circuit_breaker.py` |
| 10 | Execute orders via PaperBroker | `src/execution/paper_broker.py` |
| 11 | Record fills and update positions | PaperBroker state |
| 12 | Post-trade risk check | `src/risk/var_calculator.py` |
| 13 | Generate RiskSnapshot | `src/risk/risk_snapshot.py` |
| 14 | Persist positions + signals | `data/*.parquet` |
| 15 | Generate tearsheet PDF | `src/reporting/tearsheet.py` |
| 16 | Push updated data to git | GitHub Actions |

---

## Tearsheet — `src/reporting/tearsheet.py`

PDF tearsheets generated via Jinja2 HTML templates + weasyprint PDF rendering.

### Tearsheet Sections

| Section | Contents |
|---------|----------|
| Executive Summary | NAV, period return, Sharpe, max drawdown |
| NAV Chart | Portfolio vs S&P 500 benchmark |
| Drawdown Chart | Rolling drawdown with circuit breaker levels marked |
| Position Table | Current holdings, weights, sector breakdown |
| Risk Dashboard | VaR/CVaR, beta, sector concentration |
| BHB Attribution | Brinson-Hood-Beebower: allocation + selection + interaction |
| Pod Performance | Return contribution by pod (passive, vol, active) |
| Trade Log | Recent orders with fill prices and slippage |

### BHB Attribution — `src/reporting/bhb_attribution.py`

Brinson-Hood-Beebower decomposes active return into:
- **Allocation effect**: did we overweight the right sectors?
- **Selection effect**: did we pick the right stocks within sectors?
- **Interaction effect**: combined allocation + selection

```python
from src.reporting.bhb_attribution import bhb_decompose
result = bhb_decompose(portfolio_weights, benchmark_weights, portfolio_returns, benchmark_returns)
# result.allocation_effect, result.selection_effect, result.interaction_effect
```

---

## Go-Live Checklist

Requirements before transitioning from paper to live trading (Phase 2 → Phase 3):

### Performance Gates
- [ ] 90 calendar days of paper trading completed
- [ ] Sharpe ratio > 0.5 (annualized)
- [ ] Max drawdown < 20%
- [ ] Positive alpha vs S&P 500

### System Gates
- [ ] All circuit breakers tested (manually triggered and verified)
- [ ] PaperBroker → AlpacaBroker swap tested in staging
- [ ] Tearsheet generation runs without errors for 30 consecutive days
- [ ] Risk alert emails delivered successfully

### Operational Gates
- [ ] $10K seed capital available in Alpaca account
- [ ] GitHub Actions paper_trading workflow has < 2% failure rate
- [ ] Rollback procedure documented and tested
- [ ] Manual override: can halt trading and liquidate within 5 minutes

---

## 90-Day Validation Protocol

During the 90-day paper validation (Sprint 10):

**Daily**: Automated pipeline runs, risk snapshot generated, tearsheet PDF archived.

**Weekly**: Manual review of risk metrics, check for anomalies in fills/slippage, compare paper P&L to what live execution would have produced.

**Monthly**: Full tearsheet review, BHB attribution analysis, strategy parameter audit, decision on whether to continue/adjust/abort.

**Exit criteria**: If drawdown exceeds 15% or Sharpe drops below 0.3 during validation, pause and investigate before continuing.
