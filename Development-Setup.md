# Development Setup

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Python | >= 3.11 | `brew install python` |
| uv | latest | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Node.js | >= 20 | `brew install node` or nvm |
| npm | >= 10 | Bundled with Node |
| git | any | `brew install git` |

---

## Clone & Setup

```bash
git clone https://github.com/zayansalman/sp-index-lab.git
cd sp-index-lab
```

### Python backend
```bash
uv sync
cp .env.example .env
# Edit .env with credentials (see Environment Variables below)
uv run python -c "import pandas, sklearn, yfinance; print('OK')"
```

### Public frontend
```bash
cd frontend
npm install
npm run dev     # → http://localhost:3000
```

### Fund dashboard (private)
```bash
cd frontend-fund
npm install
npm run dev     # → http://localhost:3001
```

---

## Environment Variables

```bash
# .env — Core (analytics pipeline)
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-key

# Fund operations (Phase 2+)
ALPACA_API_KEY=your-alpaca-key
ALPACA_SECRET_KEY=your-alpaca-secret
ALPACA_BASE_URL=https://paper-api.alpaca.markets  # paper trading
POLYGON_API_KEY=your-polygon-key                  # options data

# Risk alerts
RISK_ALERT_EMAIL=alerts@example.com
MAX_DRAWDOWN_PCT=15                               # circuit breaker threshold
```

The public frontend reads from static JSON — no env vars needed for frontend-only work.

---

## Running the Analytics Pipeline

```bash
# Full backfill (first time)
uv run python scripts/backfill.py

# Daily update
uv run python scripts/daily_update.py

# Export JSON for public frontend
uv run python scripts/export_frontend_data.py
```

## Running Paper Trading (Phase 2)

```bash
# Generate signals + execute paper trades
uv run python scripts/paper_trade.py

# Generate tearsheet
uv run python scripts/generate_tearsheet.py

# Check risk snapshot
uv run python -c "from src.risk.risk_snapshot import RiskSnapshot; print(RiskSnapshot.current())"
```

---

## Running Tests

```bash
uv run pytest tests/ -v
uv run pytest tests/ -v --cov=src --cov-report=term-missing

# By module
uv run pytest tests/test_proof.py -v
uv run pytest tests/test_trading.py -v
uv run pytest tests/test_risk.py -v
```

---

## IDE Setup (VS Code / Cursor)

1. Python extension → select `.venv/bin/python` as interpreter
2. ESLint + Prettier for frontend
3. `.cursorrules` in project root provides AI assistant context

---

## Common Issues

**`ModuleNotFoundError: No module named 'src'`**
Run from project root with `uv run python`, not plain `python`.

**`ALPACA_API_KEY not set`**
Only required for paper/live trading. Analytics pipeline works without it.

**`frontend/public/data/*.json` stale**
Run `uv run python scripts/export_frontend_data.py` to regenerate.

**Parquet files missing**
Run `uv run python scripts/backfill.py` for full 12-year history.
