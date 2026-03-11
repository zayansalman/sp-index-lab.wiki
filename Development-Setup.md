# Development Setup

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Python | ≥ 3.11 | `brew install python` |
| uv | latest | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Node.js | ≥ 20 | `brew install node` or nvm |
| npm | ≥ 10 | Bundled with Node |
| git | any | `brew install git` |

---

## Clone & Setup

```bash
git clone https://github.com/zayansalman/sp-index-lab.git
cd sp-index-lab
```

### Python backend

```bash
# Install dependencies (uv reads pyproject.toml)
uv sync

# Copy env template
cp .env.example .env
# Edit .env with your Supabase credentials (optional for frontend-only work)

# Verify installation
uv run python -c "import pandas, sklearn, yfinance; print('OK')"
```

### React frontend

```bash
cd frontend
npm install
npm run dev     # → http://localhost:3000
```

---

## Environment Variables

Only required if you want the full data pipeline (not needed for frontend development).

```bash
# .env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-key
```

The frontend reads from static JSON in `frontend/public/data/` — these files are already committed and work without any environment variables.

---

## Running the Analytics Pipeline

```bash
# First-time: backfill 12 years of data
uv run python scripts/backfill.py

# Daily update
uv run python scripts/daily_update.py

# Export JSON for frontend
uv run python scripts/export_frontend_data.py

# Verify output
ls -lh frontend/public/data/
```

---

## Running Tests

```bash
# All tests
uv run pytest tests/ -v

# With coverage
uv run pytest tests/ -v --cov=src --cov-report=term-missing

# Specific module
uv run pytest tests/test_proof.py -v
```

---

## Development Workflow

### Frontend-only changes
```bash
cd frontend && npm run dev
# Edit components, hot reload is instant
```

### Backend / analytics changes
```bash
# Edit src/ files
uv run python -c "from src.proof.concentration import variance_decomposition; print(variance_decomposition(...))"
# Re-export JSON if data changes
uv run python scripts/export_frontend_data.py
# Restart frontend dev server to pick up new JSON
```

### Running Jupyter notebooks
```bash
cd notebooks
uv run jupyter lab
```

---

## IDE Setup

### VS Code / Cursor
1. Install the Python extension
2. Select the uv virtual environment: `Cmd+Shift+P → Python: Select Interpreter → .venv/bin/python`
3. Install ESLint + Prettier extensions for the frontend
4. `.cursorrules` in the project root provides AI assistant context

### Useful extensions
- Python, Pylance, Ruff (linting)
- ESLint, Prettier, Tailwind CSS IntelliSense
- GitLens

---

## Common Issues

**`ModuleNotFoundError: No module named 'src'`**
→ Run from project root with `uv run python`, not plain `python`.

**`node_modules not found`**
→ Run `npm install` from `frontend/` directory.

**`frontend/public/data/*.json` shows stale data**
→ Run `uv run python scripts/export_frontend_data.py` to regenerate.

**Parquet files missing**
→ Run `uv run python scripts/backfill.py` for full history, or `uv run python scripts/daily_update.py` for recent data.
