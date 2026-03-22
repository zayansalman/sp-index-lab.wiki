# Data Pipeline

Three data sources feed the system: **yfinance** (equities, live), **Polygon.io** (options, Phase 2), and **FRED** (macro, Phase 2).

---

## Source 1: yfinance — Equity Prices (Live)

`src/data/fetcher.py` downloads daily OHLCV for 50 tickers + benchmarks (^GSPC, ^VIX).

**Features:**
- Retry with exponential backoff (3 attempts, 2s base)
- Rate limiting: 1 req/s between tickers
- Validation: rejects NaN > 1%, daily moves > ±20%, missing trading days

```python
from src.data.fetcher import DataFetcher
fetcher = DataFetcher()
prices = fetcher.fetch(tickers=TOP_50_TICKERS, start="2014-01-01")
```

---

## Source 2: Polygon.io — Options Data (Phase 2)

Required for the Vol Overlay pod. Will provide:
- Options chains (calls/puts) for top-N holdings
- Implied volatility surfaces
- Greeks (delta, gamma, vega)

Integration planned via `src/data/polygon_loader.py`. Free tier provides delayed data; $29/mo for real-time.

---

## Source 3: FRED — Macro Indicators (Phase 2)

`src/data/fred_loader.py` will pull macro signals for the regime detection model:
- 10Y-2Y yield spread (recession signal)
- VIX term structure
- Fed funds rate
- Credit spreads (BAA-AAA)

These feed into the HMM regime detector as auxiliary features.

---

## Storage Layer — `src/data/storage.py`

All data persists as Parquet in `data/`. Parquet over CSV because: 10-50x smaller, preserves dtypes, columnar access.

| File | Contents | Size |
|------|----------|------|
| `prices.parquet` | Daily adj_close, 51 tickers | ~2MB |
| `returns.parquet` | Daily log returns | ~1.5MB |
| `navs.parquet` | Cumulative NAV, all 4 indices | ~500KB |
| `weights.parquet` | Portfolio weights per rebalance | ~200KB |
| `signals.parquet` | Trading signals (Phase 2) | ~100KB |
| `positions.parquet` | Paper/live position history | ~50KB |

---

## Export — `scripts/export_frontend_data.py`

Reads Parquet, runs analytics, serializes to JSON for the public frontend.

| Output File | Contents |
|-------------|----------|
| `meta.json` | Inception date, last updated, top 20 tickers |
| `concentration_curve.json` | R² at N=1 to N=50 |
| `variance_decomposition.json` | R² contribution by stock |
| `performance_nav.json` | Weekly NAV for 3 indices + S&P 500 |
| `performance_metrics.json` | CAGR, Sharpe, drawdown, etc. |
| `holdings.json` | Top 20: ticker, sector, weight |
| `drawdowns.json` | Weekly drawdown series |
| `daily_deviations.json` | Daily return differential |

NAV and drawdown series are downsampled to weekly frequency to keep JSON under 50KB per file.

---

## Daily Automation

`.github/workflows/daily_update.yml` runs at **22:30 UTC weekdays**:

```
fetch prices → validate → update Parquet → export JSON → git push → Vercel redeploy
```

Manual run:
```bash
uv run python scripts/daily_update.py
uv run python scripts/export_frontend_data.py
```
