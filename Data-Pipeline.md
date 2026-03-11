# Data Pipeline

The data pipeline runs entirely in Python. It has three stages: **fetch**, **store**, and **export**.

---

## Stage 1: Fetch — `src/data/fetcher.py`

Downloads daily OHLCV data from yfinance for:
- 50 tickers (`TOP_50_TICKERS` in `src/config.py`)
- S&P 500 benchmark (`^GSPC`)
- VIX (`^VIX`) for regime detection

**Key features:**
- Retry with exponential backoff (3 attempts, 2s base delay)
- Rate limiting: 1 request per second between tickers
- Validation: rejects NaN > 1%, daily moves > ±20%, missing trading days
- Returns a `pd.DataFrame` with columns `[open, high, low, close, volume, adj_close]` per ticker

```python
from src.data.fetcher import DataFetcher
fetcher = DataFetcher()
prices = fetcher.fetch(tickers=TOP_50_TICKERS, start="2014-01-01")
```

---

## Stage 2: Store — `src/data/storage.py`

Persists data as Parquet files in `data/`. Parquet is used over CSV because:
- 10–50× smaller file size (columnar compression)
- Preserves dtypes (datetime index, float64 prices)
- Fast partial reads (columnar access)

```python
from src.data.storage import save_parquet, load_parquet
save_parquet(prices, "data/prices.parquet")
prices = load_parquet("data/prices.parquet")
```

**Files in `data/`:**

| File | Contents | Size |
|------|----------|------|
| `prices.parquet` | Daily adj_close for 51 tickers | ~2MB |
| `returns.parquet` | Daily log returns | ~1.5MB |
| `navs.parquet` | Cumulative NAV for all 4 indices | ~500KB |
| `weights.parquet` | Portfolio weights per rebalance date | ~200KB |

All Parquet files are committed to git as the source of truth. `.gitignore` excludes `*.parquet` by default — override with `!data/prices.parquet` if needed.

---

## Stage 3: Export — `scripts/export_frontend_data.py`

Reads Parquet → runs analytics → serializes to JSON → writes to `frontend/public/data/`.

This is the bridge between the Python analytics engine and the React frontend.

### Output files

| File | Contents | Size |
|------|----------|------|
| `meta.json` | Inception date, last updated, N trading days, top 20 tickers | ~1KB |
| `concentration_curve.json` | R² at N=1 to N=50, marginal R² | ~3KB |
| `variance_decomposition.json` | R² by stock at N=20 | ~2KB |
| `performance_nav.json` | Weekly-downsampled NAV series for 3 indices + S&P 500 | ~50KB |
| `performance_metrics.json` | 15 metrics × 3 indices (CAGR, Sharpe, drawdown, etc.) | ~3KB |
| `holdings.json` | Top 20 stocks: rank, ticker, name, sector, weight | ~4KB |
| `drawdowns.json` | Weekly drawdown series for 3 indices | ~30KB |
| `daily_deviations.json` | Daily return differential: Mirror − S&P 500 | ~100KB |

### Downsampling

NAV and drawdown series are downsampled to weekly frequency to keep JSON size manageable:
```python
nav_weekly = nav_daily.resample("W").last()
```
This reduces `performance_nav.json` from ~500KB to ~50KB with no meaningful loss of visual fidelity.

---

## Daily Automation

The GitHub Actions workflow (`.github/workflows/daily_update.yml`) runs at **22:30 UTC weekdays** (after US market close):

```yaml
- name: Update prices
  run: uv run python scripts/daily_update.py

- name: Export frontend JSON     # ← not yet in workflow (issue #3)
  run: uv run python scripts/export_frontend_data.py

- name: Commit and push
  run: |
    git add data/ frontend/public/data/
    git diff --staged --quiet || git commit -m "chore: daily data update $(date +%Y-%m-%d)"
    git push
```

See [issue #3](https://github.com/zayansalman/sp-index-lab/issues/3) for the automation task.

---

## Running Manually

```bash
# Full backfill (first time)
uv run python scripts/backfill.py

# Daily update
uv run python scripts/daily_update.py

# Export to frontend
uv run python scripts/export_frontend_data.py

# Verify output
ls -lh frontend/public/data/
```
