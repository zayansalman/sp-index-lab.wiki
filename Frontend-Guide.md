# Frontend Guide

The frontend is a Next.js 16 static site in `frontend/`. It has two pages: a landing page (`/`) and the interactive machine lab (`/lab`).

---

## Page Map

```
/                     ← Landing page (Hero + StatsPreview + EnterButton)
/lab                  ← Machine lab (FlipSwitch + MachineCanvas + ResultsPanel)
```

---

## Component Tree

```
app/
├── page.tsx                    ← Landing page
│   ├── Hero.tsx                ← Title, tagline, animated entrance
│   ├── StatsPreview.tsx        ← 3 metric cards (R², CAGR, Alpha)
│   └── EnterButton.tsx         ← Glow-border CTA → /lab
│
└── lab/page.tsx                ← Lab page
    ├── FlipSwitch.tsx          ← Physical toggle to start analysis
    ├── MachineCanvas.tsx       ← SVG machine (800×600 viewBox)
    │   ├── ComponentNode.tsx   ← Base node (rect + icon + label + bulb)
    │   ├── DataPipeline.tsx    ← Node 1
    │   ├── ConcentrationAnalyzer.tsx ← Node 2
    │   ├── MirrorIndexBuilder.tsx    ← Node 3
    │   ├── AlphaOptimizer.tsx        ← Node 4
    │   ├── PerformanceMonitor.tsx    ← Node 5
    │   ├── WireSystem.tsx      ← All wires between nodes
    │   └── Wire.tsx            ← Single animated wire
    └── ResultsPanel.tsx        ← Slides in when COMPLETE
        ├── MetricCard.tsx      ← Animated counter card
        ├── ConcentrationChart.tsx  ← R² vs N (Recharts LineChart)
        ├── PerformanceChart.tsx    ← Growth of $1 (3 series)
        ├── DrawdownChart.tsx       ← Drawdown (AreaChart)
        ├── HoldingsTable.tsx       ← Top 20 with weight bars
        └── ThinkingPanel.tsx       ← Collapsible methodology sections
```

---

## State Machine — `hooks/useMachineState.ts`

The machine runs a `useReducer`-based state machine:

```
IDLE → STAGE_1 → STAGE_2 → STAGE_3 → STAGE_4 → STAGE_5 → STAGE_6 → COMPLETE
```

| Stage | Name | Duration | Active wires | Active components |
|-------|------|----------|-------------|-------------------|
| IDLE | — | — | none | none |
| STAGE_1 | Data Ingestion | 1500ms | wire_1 | DataPipeline |
| STAGE_2 | Variance Decomp | 2000ms | wire_2 | ConcentrationAnalyzer |
| STAGE_3 | Mirror Build | 1800ms | wire_3 | MirrorIndexBuilder |
| STAGE_4 | Alpha Optimize | 2200ms | wire_4 | AlphaOptimizer |
| STAGE_5 | Performance Calc | 1500ms | wire_5 | PerformanceMonitor |
| STAGE_6 | Export | 800ms | all | all |
| COMPLETE | — | — | all | all |

Transition trigger: `setTimeout` from `constants.ts → STAGE_DURATIONS`.

---

## Wire Animation System

Wires use SVG `<path>` elements with CSS keyframe animations:

```css
@keyframes electricFlow {
  0% { stroke-dashoffset: 100; opacity: 0.3; }
  50% { opacity: 1; }
  100% { stroke-dashoffset: 0; opacity: 0.3; }
}
```

Active wires glow with a drop-shadow filter. Inactive wires are dimmed to 20% opacity.

---

## Design Tokens

Defined in `frontend/app/globals.css` using Tailwind v4 `@theme inline`:

| Token | Hex | Use |
|-------|-----|-----|
| `--color-background` | `#0a0a0a` | Page background |
| `--color-surface` | `#111111` | Card backgrounds |
| `--color-surface-elevated` | `#1a1a1a` | Elevated panels |
| `--color-border` | `#2a2a2a` | Borders |
| `--color-text-primary` | `#f5f5f5` | Body text |
| `--color-text-secondary` | `#a1a1aa` | Secondary text |
| `--color-accent` | `#00A651` | iFarmer green, active states |
| `--color-accent-dim` | `#00A65120` | Accent with opacity |
| `--color-wire-active` | `#00A651` | Active wire color |
| `--color-wire-inactive` | `#333333` | Inactive wire color |
| `--color-chart-mirror` | `#00A651` | SP-20 Mirror line |
| `--color-chart-equal` | `#60a5fa` | SP-20 Equal line |

---

## Data Loading — `hooks/useLabData.ts`

Fetches 8 JSON files in parallel on mount, transforms to TypeScript types:

```typescript
const { data, loading, error } = useLabData()
// data.meta, data.concentrationCurve, data.performanceNav, etc.
```

Eight transform functions handle the `snake_case → camelCase` boundary:

```typescript
transformMeta(raw)              // → MetaData
transformConcentrationCurve(raw) // → ConcentrationPoint[]
transformVarianceDecomposition(raw) // → VariancePoint[]
transformPerformanceNav(raw)    // → NavPoint[]
transformPerformanceMetrics(raw) // → PerformanceMetrics
transformHoldings(raw)          // → Holding[]
transformDrawdowns(raw)         // → DrawdownPoint[]
transformDailyDeviations(raw)   // → DeviationPoint[]
```

All transforms use nullish coalescing to default missing fields (prevents crashes on stale JSON).

---

## Tooltip System

Tooltips use Radix UI (`@radix-ui/react-tooltip`) with HTML overlay positioning — not SVG `foreignObject`, which has cross-browser issues.

Content lives in `lib/tooltips.ts`:

```typescript
TOOLTIP_CONTENT['data-pipeline'] // → { title, description, detail }
```

Each machine component has a tooltip triggered on hover, showing "The Thinking" — the methodology rationale behind each processing step.

---

## Key Commands

```bash
cd frontend

npm run dev        # Start dev server at http://localhost:3000
npm run build      # Production build (also runs TypeScript check)
npm run lint       # ESLint
```
