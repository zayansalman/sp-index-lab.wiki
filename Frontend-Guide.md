# Frontend Guide

Two separate Next.js apps serve different audiences.

---

## 1. Public Analytics Site — `frontend/`

**URL**: [sp-index-lab.vercel.app](https://sp-index-lab.vercel.app)

Static site proving the concentration thesis. Two pages:

```
/     ← Landing (Hero + StatsPreview + EnterButton)
/lab  ← Machine lab (FlipSwitch + MachineCanvas + ResultsPanel)
```

### Component Tree

```
app/page.tsx (Landing)
├── Hero.tsx               # Title, tagline, animated entrance
├── StatsPreview.tsx       # 3 metric cards (R², CAGR, Alpha)
└── EnterButton.tsx        # Glow-border CTA → /lab

app/lab/page.tsx (Lab)
├── FlipSwitch.tsx         # Physical toggle to start analysis
├── MachineCanvas.tsx      # SVG machine (800x600 viewBox)
│   ├── ComponentNode.tsx  # Base node with bulb indicator
│   ├── WireSystem.tsx     # Animated wire connections
│   └── 5 analysis nodes   # DataPipeline → Concentration → Mirror → Alpha → Performance
└── ResultsPanel.tsx       # Slides in on COMPLETE
    ├── MetricCard.tsx     # Animated counter
    ├── ConcentrationChart.tsx  # R² vs N (Recharts)
    ├── PerformanceChart.tsx    # Growth of $1
    ├── DrawdownChart.tsx      # Drawdown area chart
    ├── HoldingsTable.tsx      # Top 20 with weight bars
    └── ThinkingPanel.tsx      # Collapsible methodology
```

### State Machine — `hooks/useMachineState.ts`

```
IDLE → STAGE_1 → STAGE_2 → ... → STAGE_6 → COMPLETE
```

Each stage activates wires and components sequentially (1.5-2.2s per stage). Transitions via `setTimeout`.

### Data Loading — `hooks/useLabData.ts`

Fetches 8 JSON files in parallel on mount. Eight transform functions handle `snake_case → camelCase` boundary with nullish coalescing defaults.

---

## 2. Fund Dashboard — `frontend-fund/`

**URL**: `sp-fund.vercel.app` (auth-gated)

Private dashboard for fund monitoring. Key pages:

```
/dashboard         ← Portfolio overview, NAV chart, daily P&L
/positions         ← Current holdings, weights, drift from target
/risk              ← VaR/CVaR gauges, drawdown chart, circuit breaker status
/signals           ← Active signals from all 3 pods
/tearsheets        ← Historical PDF tearsheets, download links
/settings          ← Risk limits, rebalance schedule, broker config
```

### Key Components

| Component | Purpose |
|-----------|---------|
| `NavChart.tsx` | Fund NAV vs benchmark, daily/weekly/monthly toggle |
| `PositionTable.tsx` | Current positions with weight bars and drift indicators |
| `RiskGauge.tsx` | Semicircle gauge for VaR, CVaR, drawdown |
| `SignalFeed.tsx` | Real-time signal log from strategy pods |
| `PodAllocation.tsx` | Donut chart: PassiveCore 70% / Vol 15% / Active 15% |
| `CircuitBreakerStatus.tsx` | Green/amber/red status for each breaker level |

### Auth

Middleware-based auth restricts dashboard access. No public routes except `/login`.

---

## Design Tokens

Both frontends share the same token system in `globals.css`:

| Token | Hex | Use |
|-------|-----|-----|
| `--color-background` | `#0a0a0a` | Page background |
| `--color-accent` | `#00A651` | iFarmer green, active states |
| `--color-chart-mirror` | `#00A651` | SP-20 Mirror line |
| `--color-chart-equal` | `#60a5fa` | SP-20 Equal line |

---

## Development

```bash
# Public site
cd frontend && npm run dev      # localhost:3000

# Fund dashboard
cd frontend-fund && npm run dev  # localhost:3001

# Build both
cd frontend && npm run build
cd frontend-fund && npm run build
```
