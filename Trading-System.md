# Trading System

The trading system uses a pod-based architecture. Each pod is an independent strategy unit with its own allocation, signal generation, and risk budget.

---

## Pod Architecture

All pods inherit from `PodBase` ABC in `src/trading/pods/base.py`:

```python
class PodBase(ABC):
    name: str
    allocation_pct: float
    max_position_pct: float

    @abstractmethod
    def generate_signals(self, market_data: MarketData) -> list[Signal]: ...

    @abstractmethod
    def size_positions(self, signals: list[Signal], capital: float) -> list[Order]: ...
```

### Pod Allocations

| Pod | Class | Allocation | File |
|-----|-------|-----------|------|
| Passive Core | `PassiveCore` | 70% | `src/trading/pods/passive_core.py` |
| Vol Overlay | `VolOverlay` | 15% | `src/trading/pods/vol_overlay.py` |
| Active Trading | `ActiveTrading` | 15% | `src/trading/pods/active_trading.py` |

---

## Pod 1: Passive Core (70%)

The foundation. Holds HRP-optimized weights across the top-N stocks.

**Signal generation**:
1. Run HRP optimizer on trailing 252-day returns
2. Apply regime adjustment (reduce equity weight in bear regime)
3. Compare current weights to target weights
4. Generate rebalance orders if drift > 2% on any position

**Rebalance frequency**: Quarterly, with drift-triggered interim rebalances.

**Key parameters**:
- `MIN_STOCKS`: 10
- `MAX_STOCKS`: 30
- `DRIFT_THRESHOLD`: 0.02 (2%)
- `REBALANCE_LOOKBACK`: 252 trading days

---

## Pod 2: Vol Overlay (15%) — Stub

Planned for Sprint 8. Will implement:
- VIX term structure monitoring (contango/backwardation)
- Protective put buying in bear regimes (HMM state = 2)
- Covered call writing on overweight positions in bull regimes
- Requires Polygon.io options data integration

Current implementation returns empty signal list.

---

## Pod 3: Active Trading (15%) — Stub

Planned for Sprint 9. Will implement:
- Pairs trading on high-correlation stock pairs (e.g., AAPL-MSFT)
- Mean reversion signals when spread exceeds 2σ
- LightGBM factor model scoring for momentum/value/quality
- Maximum 5 concurrent active positions

Current implementation returns empty signal list.

---

## Signal Flow

```
Market Data (prices, vol, macro)
    │
    ├── Regime Detector (HMM) → regime_state (bull/neutral/bear)
    │
    ├── Pod 1: PassiveCore.generate_signals()
    │   └── HRP weights → drift check → rebalance orders
    │
    ├── Pod 2: VolOverlay.generate_signals()
    │   └── VIX analysis → hedge/income orders
    │
    └── Pod 3: ActiveTrading.generate_signals()
        └── Pairs + factor scores → tactical orders
    │
    ▼
Signal Aggregator
    │ Merge signals, resolve conflicts, apply risk limits
    ▼
Order List → Execution Layer (BrokerInterface)
```

---

## Signal Object

```python
@dataclass
class Signal:
    pod: str              # "passive_core", "vol_overlay", "active_trading"
    ticker: str           # "AAPL"
    direction: str        # "buy" or "sell"
    quantity: int          # shares
    signal_strength: float # 0.0 to 1.0
    reason: str           # human-readable rationale
    timestamp: datetime
```

Signals are persisted to `data/signals.parquet` for audit trail and backtesting.
