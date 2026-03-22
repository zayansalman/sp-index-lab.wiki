# Execution Layer

The execution layer is broker-agnostic. Strategy code never touches broker APIs directly — everything goes through `BrokerInterface`.

---

## BrokerInterface ABC

`src/execution/broker.py` defines the abstract interface:

```python
class BrokerInterface(ABC):
    @abstractmethod
    def submit_order(self, order: Order) -> OrderResult: ...

    @abstractmethod
    def get_positions(self) -> list[Position]: ...

    @abstractmethod
    def get_account(self) -> AccountInfo: ...

    @abstractmethod
    def cancel_order(self, order_id: str) -> bool: ...
```

All implementations must handle: order submission, position queries, account balance, and order cancellation.

---

## Implementation Roadmap

| Broker | Class | Phase | Status |
|--------|-------|-------|--------|
| Paper | `PaperBroker` | Phase 2 | In Progress |
| Alpaca | `AlpacaBroker` | Phase 3 | Planned |
| IBKR | `IBKRBroker` | Phase 4 | Planned |

---

## PaperBroker — `src/execution/paper_broker.py`

Simulated broker for paper trading. Key features:

**Slippage Model**: Adds realistic execution friction.
- Market orders: 5 bps slippage (configurable)
- Limit orders: fill only if price touches limit
- Partial fills: simulated for orders > 1% of average daily volume

**State Management**: Tracks positions, cash, and order history in memory. Persists to `data/positions.parquet` and `data/orders.parquet` at end of each trading session.

**Commission Model**: Configurable, defaults to $0 (matching Alpaca's commission-free trading).

```python
broker = PaperBroker(
    initial_capital=10_000,
    slippage_bps=5,
    commission_per_share=0.0
)
result = broker.submit_order(Order(ticker="AAPL", side="buy", qty=10, type="market"))
```

---

## Broker Factory — `get_broker()`

`src/execution/broker.py::get_broker()` returns the appropriate broker based on environment:

```python
def get_broker() -> BrokerInterface:
    mode = os.getenv("TRADING_MODE", "paper")
    if mode == "paper":
        return PaperBroker(initial_capital=float(os.getenv("INITIAL_CAPITAL", "10000")))
    elif mode == "alpaca":
        return AlpacaBroker(
            api_key=os.getenv("ALPACA_API_KEY"),
            secret_key=os.getenv("ALPACA_SECRET_KEY"),
            base_url=os.getenv("ALPACA_BASE_URL")
        )
    elif mode == "ibkr":
        return IBKRBroker(...)
    raise ValueError(f"Unknown TRADING_MODE: {mode}")
```

Set `TRADING_MODE=paper` in `.env` for development. The factory pattern means strategy code is identical across paper and live.

---

## Order Routing

```
Signal Aggregator
    │
    ▼
Risk Pre-Check (position limits, drawdown check)
    │
    ▼
get_broker() → BrokerInterface.submit_order()
    │
    ▼
OrderResult (fill_price, fill_qty, status, timestamp)
    │
    ▼
Position Update → Risk Post-Check → Persist to Parquet
```

Orders are rejected pre-submission if:
- Portfolio drawdown > circuit breaker threshold (15%)
- Single position would exceed max weight (20%)
- Daily order count exceeds limit (50)

---

## Order and Position Types

```python
@dataclass
class Order:
    ticker: str
    side: str           # "buy" or "sell"
    qty: int
    type: str           # "market" or "limit"
    limit_price: float  # only for limit orders

@dataclass
class Position:
    ticker: str
    qty: int
    avg_cost: float
    market_value: float
    unrealized_pnl: float
    weight_pct: float
```
