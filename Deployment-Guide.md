# Deployment Guide

## Two Vercel Deployments

| Property | Public Site | Fund Dashboard |
|----------|------------|----------------|
| Project | `sp-index-lab` | `sp-fund-dashboard` |
| Root directory | `frontend` | `frontend-fund` |
| Domain | `sp-index-lab.vercel.app` | `sp-fund.vercel.app` |
| Auth | None (public) | Middleware-gated |
| Deploys on | Push to `main` | Push to `main` |

Both are static Next.js builds. The fund dashboard adds auth middleware to restrict access.

---

## GitHub Actions Workflows

### 1. Daily Data Update — `daily_update.yml`

Runs at **22:30 UTC weekdays** (after US market close).

```
Trigger: cron '30 22 * * 1-5' + manual dispatch
Steps:
  1. Checkout + setup uv
  2. uv sync
  3. uv run python scripts/daily_update.py
  4. uv run python scripts/export_frontend_data.py
  5. git add data/ frontend/public/data/
  6. git commit + push → triggers Vercel redeploy
```

### 2. Paper Trading — `paper_trading.yml` (Phase 2)

Runs at **22:45 UTC weekdays** (15 min after price update).

```
Trigger: cron '45 22 * * 1-5' + manual dispatch
Steps:
  1. Checkout + setup uv
  2. uv sync
  3. uv run python scripts/paper_trade.py
  4. uv run python scripts/generate_tearsheet.py
  5. Upload tearsheet artifact
  6. Risk check — fail workflow if circuit breaker tripped
  7. git add + commit position/signal data
```

---

## GitHub Secrets

| Secret | Purpose |
|--------|---------|
| `SUPABASE_URL` | Database connection |
| `SUPABASE_KEY` | Anon key for reads |
| `SUPABASE_SERVICE_KEY` | Service role for writes |
| `ALPACA_API_KEY` | Paper/live broker (Phase 2+) |
| `ALPACA_SECRET_KEY` | Paper/live broker (Phase 2+) |
| `POLYGON_API_KEY` | Options data (Phase 2+) |

---

## Manual Deploy

```bash
# Public site
cd frontend && vercel --prod

# Fund dashboard
cd frontend-fund && vercel --prod
```

## Manual Trigger (GitHub Actions)

Actions tab → select workflow → "Run workflow"

---

## Data Freshness Check

```bash
curl -s https://sp-index-lab.vercel.app/data/meta.json | jq '.last_updated'
```

## Rollback

Via Vercel dashboard: Deployments → find previous → Promote to Production.

```bash
vercel rollback <deployment-url>
```

---

## Monitoring

- **Vercel dashboard**: build logs, deployment history, analytics
- **GitHub Actions**: workflow run history, failure alerts
- **Risk alerts**: circuit breaker notifications via email (Phase 2)
