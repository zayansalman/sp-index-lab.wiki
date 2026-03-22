# Risk Management

Risk management sits between signal generation and execution. Every order passes through risk checks before reaching the broker.

---

## VaR/CVaR Calculator — `src/risk/var_calculator.py`

Calculates portfolio risk metrics using historical simulation.

| Metric | Method | Default |
|--------|--------|---------|
| VaR (95%) | Historical, 252-day window | Reported daily |
| VaR (99%) | Historical, 252-day window | Reported daily |
| CVaR (95%) | Mean of losses beyond VaR(95%) | Reported daily |
| Parametric VaR | Assumes normal returns | Cross-check only |

```python
from src.risk.var_calculator import VaRCalculator

calc = VaRCalculator(returns_df, confidence=0.95)
var_95 = calc.var()      # e.g., -0.023 → 2.3% daily loss at 95% confidence
cvar_95 = calc.cvar()    # e.g., -0.038 → 3.8% expected loss in worst 5% of days
```

VaR is computed at portfolio level and per-position. Positions with individual VaR > 3% of portfolio trigger review alerts.

---

## Circuit Breakers — `src/risk/circuit_breaker.py`

Hard stops that halt trading when drawdown thresholds are breached.

| Level | Drawdown | Action |
|-------|----------|--------|
| Warning | 5% | Log alert, reduce active pod allocation to 10% |
| Halt | 10% | Suspend VolOverlay + ActiveTrading pods |
| Emergency | 15% | Halt ALL trading, liquidate to cash, email alert |

```python
from src.risk.circuit_breaker import CircuitBreaker

breaker = CircuitBreaker(portfolio_nav_series)
status = breaker.check()  # returns "green", "warning", "halt", or "emergency"
```

Circuit breakers are checked:
1. Before every order submission (pre-trade)
2. After every fill confirmation (post-trade)
3. On every daily NAV update (end-of-day)

Emergency halt requires manual reset via `breaker.reset()` after human review.

---

## RiskSnapshot — `src/risk/risk_snapshot.py`

Point-in-time snapshot of all risk metrics for a portfolio. Generated after every trading session and embedded in tearsheet PDFs.

```python
@dataclass
class RiskSnapshot:
    timestamp: datetime
    nav: float
    drawdown_pct: float
    var_95: float
    var_99: float
    cvar_95: float
    sharpe_30d: float
    beta: float
    circuit_breaker_status: str
    position_count: int
    max_position_weight: float
    sector_concentration: dict  # sector → weight%
```

Snapshots are appended to `data/risk_history.parquet` for time-series analysis of risk evolution.

---

## Risk Limits

| Limit | Value | Enforcement |
|-------|-------|-------------|
| Max single position | 20% of portfolio | Pre-trade check |
| Max sector exposure | 40% of portfolio | Pre-trade check |
| Max daily orders | 50 | Counter per session |
| Max daily turnover | 30% of portfolio | Pre-trade check |
| Min cash reserve | 5% of portfolio | Order rejection if violated |
| Max leverage | 1.0x (no leverage) | Account-level check |

---

## Risk in the Trading Pipeline

```
Signals from Pods
    │
    ▼
Pre-Trade Risk Check
    ├── Circuit breaker status OK?
    ├── Position limit check
    ├── Sector concentration check
    ├── Daily turnover limit
    └── Cash reserve check
    │
    ▼ (pass)
Execution (BrokerInterface)
    │
    ▼
Post-Trade Risk Check
    ├── Update NAV
    ├── Recalculate VaR/CVaR
    ├── Check circuit breaker thresholds
    └── Generate RiskSnapshot
    │
    ▼
Persist to risk_history.parquet
```
