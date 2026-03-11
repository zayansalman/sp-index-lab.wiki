# Deployment Guide

## Overview

The frontend is deployed to Vercel as a static Next.js site. Every push to `main` triggers an automatic redeploy.

```
git push origin main → Vercel auto-build → sp-index-lab.vercel.app
```

---

## Vercel Configuration

| Setting | Value |
|---------|-------|
| Project | `sp-index-lab` |
| Team | `zayansalmans-projects` |
| Root Directory | `frontend` |
| Framework | Next.js (auto-detected) |
| Build command | `npm run build` (default) |
| Output directory | `.next` (default) |
| Production domain | `sp-index-lab.vercel.app` |

The **Root Directory is `frontend`** — critical for a monorepo layout where Python and React share the same git repo.

---

## Manual Deploy

```bash
# From frontend/ directory
cd frontend
vercel --prod
```

First time requires `vercel login`.

---

## GitHub Actions CI/CD

`.github/workflows/daily_update.yml` runs on a cron schedule and on manual trigger.

**Current workflow** (prices only):
```yaml
on:
  schedule:
    - cron: '30 22 * * 1-5'   # 22:30 UTC weekdays = 6:30 PM ET
  workflow_dispatch:            # manual trigger

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v2
      - run: uv sync
      - run: uv run python scripts/daily_update.py
      - run: git add data/ && git commit -m "chore: daily update" && git push
```

**Target workflow** (prices + JSON export, [issue #3](https://github.com/zayansalman/sp-index-lab/issues/3)):
```yaml
      - run: uv run python scripts/daily_update.py
      - run: uv run python scripts/export_frontend_data.py
      - run: |
          git add data/ frontend/public/data/
          git diff --staged --quiet || (git commit -m "chore: daily update $(date +%Y-%m-%d)" && git push)
```

---

## GitHub Secrets

Add these in **Settings → Secrets and variables → Actions**:

| Secret | Where to get it |
|--------|----------------|
| `SUPABASE_URL` | Supabase dashboard → Settings → API |
| `SUPABASE_KEY` | Supabase dashboard → Settings → API (anon key) |
| `SUPABASE_SERVICE_KEY` | Supabase dashboard → Settings → API (service_role) |

The GitHub Actions workflow references these as:
```yaml
env:
  SUPABASE_URL: ${{ secrets.SUPABASE_URL }}
  SUPABASE_KEY: ${{ secrets.SUPABASE_KEY }}
```

---

## Triggering a Manual Deploy

Via Vercel CLI:
```bash
cd frontend && vercel --prod
```

Via git push (triggers Vercel auto-deploy):
```bash
git commit --allow-empty -m "chore: trigger redeploy"
git push origin main
```

Via GitHub Actions (manual trigger):
1. Go to Actions tab → `Daily Data Update`
2. Click "Run workflow" → Run workflow

---

## Monitoring Deployments

**Vercel dashboard**: https://vercel.com/zayansalmans-projects/sp-index-lab

**Via CLI**:
```bash
vercel ls --cwd frontend   # list recent deployments
```

**Checking data freshness**:
```bash
curl -s https://sp-index-lab.vercel.app/data/meta.json | jq '.last_updated'
```

---

## Rollback

Via Vercel dashboard:
1. Deployments tab → find previous deployment → "..." → "Promote to Production"

Via CLI:
```bash
vercel rollback <deployment-url>
```
