# Research

## The Concentration Proof

**Claim**: The S&P 500 is effectively a ~20-stock index.

Using OLS regression over 3,062 trading days (2014-01-02 to 2026-03-06), the top 20 stocks by market cap explain **94.9% of S&P 500 variance** (R²). Stocks 21-500 collectively add less than 5% of explanatory power.

| Metric | Value |
|--------|-------|
| R² at N=20 | **94.9%** |
| SP-20 Mirror CAGR | **15.3%** |
| S&P 500 CAGR | **11.3%** |
| Sharpe (Mirror vs S&P) | **0.68 vs 0.54** |
| Tracking Error | **9.41%** |

The concentration curve shows a clear elbow at N~20. Marginal R² drops below 0.5% after 20 stocks.

---

## Methodology

**Variance decomposition** (`src/proof/concentration.py::variance_decomposition()`): For each N from 1 to 50, select top N stocks by average weight, run OLS of S&P 500 returns on those N stock returns, record R².

**Mirror index** (`src/proof/concentration.py::build_mirror_index()`): Top 20 by market cap, cap-proportional weights, daily rebalance, NAV normalized to 1.0 at inception.

---

## Why Active Strategies Work Here

The concentration creates three exploitable inefficiencies:

### 1. Pairs Trading
With 20 stocks explaining 95% of index variance, pairwise relationships are strong and mean-reverting. When AAPL-MSFT spread widens beyond 2σ, it historically reverts within 5-10 trading days. The ActiveTrading pod targets these dislocations.

### 2. Volatility Overlay
The VIX has a structural term premium (contango ~80% of time). The VolOverlay pod sells vol in contango, buys protection in backwardation. With only 20 core positions, hedging cost is manageable.

### 3. Dispersion Trading
Index implied vol consistently exceeds realized portfolio vol due to correlation assumptions. The spread between index vol and single-stock vol creates a carry trade. Phase 2 will implement this via options.

---

## The Four Indices

| Index | Selection | Weighting | Purpose |
|-------|-----------|-----------|---------|
| SP-20 Mirror | Top 20 by cap | Cap-proportional | Prove 20 stocks track the index |
| SP-20 Equal | Top 20 by cap | Equal (5% each) | Test if removing cap-bias helps |
| SP-20 Alpha | Top 20 by cap | AI-optimized (HRP) | Intelligent weighting adds alpha |
| SP-N Alpha | AI-selected 10-30 | HRP + LightGBM | Fully autonomous flagship |

Each index adds one layer of intelligence. SP-N Alpha is the fund's flagship strategy.

---

## Known Limitations

1. **Survivorship bias**: Current top 50 used throughout backtest. Mitigated in Phase 2 with point-in-time constituent data.
2. **Transaction costs**: Daily rebalancing assumed friction-free. Fund uses quarterly rebalancing with 5 bps costs.
3. **Market cap approximation**: Price levels as cap proxy (no shares outstanding from free sources).
4. **Short history**: 12 years covers one full cycle but may miss extreme tail events.

---

## Key Sources

- Goldman Sachs Portfolio Strategy Research, October 2024
- Bridgeway Capital — "How Many Stocks Are Effectively in the S&P 500?"
- RBC Wealth Management — "The Great Narrowing: S&P 500 Concentration"
- S&P Dow Jones Indices — "Concentration Within Sectors"
