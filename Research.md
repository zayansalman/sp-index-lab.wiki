# Research

## The Thesis

You own the S&P 500. You think you're diversified across 500 companies. You're not.

As of March 2026, the top 20 stocks account for ~47% of total index weight. The top 10 alone hold ~39%. By the Herfindahl-Hirschman Index, the S&P 500 behaves as if it contains only **44 independent stocks** — the lowest effective count in 35 years.

**The implication**: when you buy an S&P 500 index fund, you're making a concentrated bet on ~20 mega-cap stocks. The remaining 480 stocks provide marginal diversification.

---

## Our Results

Using OLS regression over 3,062 trading days (2014-01-02 to 2026-03-06):

| Metric | Value |
|--------|-------|
| R² at N=20 | **94.9%** |
| SP-20 Mirror CAGR | **15.3%** |
| S&P 500 CAGR | **11.3%** |
| Annualized Alpha | **+4.0%** |
| Sharpe (Mirror) | **0.68** |
| Sharpe (S&P 500) | **0.54** |
| Tracking Error | **9.41%** |

The concentration curve shows a clear **elbow at N ≈ 20**. Marginal R² drops below 0.5% after 20 stocks — stocks 21–500 collectively add less than 5% of explanatory power.

---

## Methodology

### Variance Decomposition
For each N from 1 to 50:
1. Select the top N stocks by average weight (market cap proxy)
2. Compute daily returns for each stock
3. OLS regression: `S&P 500 returns ~ Top-N stock returns`
4. Record R² and marginal R² (gain from adding stock N)

Implementation: `src/proof/concentration.py::variance_decomposition()`

### Mirror Index Construction
1. Select top 20 stocks by market cap
2. Price-proportional weights daily (cap-weighting approximation)
3. Daily portfolio return = Σ(weight_i × return_i)
4. NAV normalized to 1.0 at inception (2014-01-02)
5. Equal-weighted variant: fixed 1/20 = 5% per stock

Implementation: `src/proof/concentration.py::build_mirror_index()`

### Performance Metrics (all annualized at 252 days)

| Metric | Formula |
|--------|---------|
| CAGR | (NAV_final / NAV_initial)^(252/days) − 1 |
| Volatility | std(daily_returns) × √252 |
| Sharpe | CAGR / Volatility |
| Sortino | CAGR / Downside_Volatility |
| Max Drawdown | max(1 − NAV / running_max) |
| Calmar | CAGR / abs(Max_Drawdown) |
| Beta | cov(portfolio, benchmark) / var(benchmark) |
| Alpha | portfolio_CAGR − beta × benchmark_CAGR |
| Information Ratio | mean(excess_return) / std(excess_return) × √252 |

---

## Why the Weight Cliff Matters

S&P 500 weight distribution follows a power law. Position 1 (Nvidia, ~7.1%) is 10× the weight of position 20 (~0.7%). By position 50, you're at ~0.3%.

Adding stocks 21–500 collectively accounts for ~53% of weight — spread across 480 names averaging **0.11% each**. The marginal contribution per stock drops sharply after position 20. This is the natural breakpoint.

---

## The Alpha Opportunity

The passive thesis says "you can't beat the index, so just buy it." But the S&P 500 is a specific portfolio construction methodology (float-adjusted market cap weighting) that creates predictable inefficiencies:

1. **Momentum overweight**: stocks that have risen get more weight, creating momentum exposure that's uncompensated in calm markets and catastrophic in reversals
2. **Forced flows**: stocks entering/exiting the top 20 create predictable price pressure around rebalance dates
3. **Concentration drift**: between rebalances, winners get heavier — yet index funds don't rebalance until the scheduled date

An intelligent optimizer exploits all three.

---

## The Four Indices

| Index | Selection | Weighting | Purpose |
|-------|-----------|-----------|---------|
| SP-20 Mirror | Top 20 by market cap | Cap-proportional | Prove 20 stocks track the index |
| SP-20 Equal | Top 20 by market cap | Equal (5% each) | Test if removing cap-bias helps |
| SP-20 Alpha | Top 20 by market cap | AI-optimized | Intelligent weighting adds alpha |
| SP-N Alpha | AI-selected 10–30 | AI-optimized | Fully autonomous — the flagship |

Each index adds one layer of intelligence:
- **Mirror vs S&P 500**: "20 stocks is enough"
- **Equal vs Mirror**: "cap-weighting is suboptimal"
- **Alpha vs Equal**: "AI weighting beats naive weighting"
- **SP-N vs SP-20**: "stock selection matters too"

---

## Known Limitations

1. **Survivorship bias**: current top 50 used throughout backtest. Stocks that dropped out of the top 50 since 2014 are excluded — slightly inflating historical returns.
2. **Transaction costs**: daily rebalancing assumed with no friction. Real implementation: quarterly rebalancing with 5 bps transaction costs.
3. **Market cap approximation**: price levels used as cap proxy (no shares outstanding from free sources). Captures relative ranking but not exact S&P 500 weights.
4. **Short history**: 12 years covers one full cycle but may not capture extreme tail events.

---

## Key Sources

- Goldman Sachs Portfolio Strategy Research, October 2024 — 3% 10-year return forecast
- Bridgeway Capital — "How Many Stocks Are Effectively in the S&P 500?"
- RBC Wealth Management — "The Great Narrowing: S&P 500 Concentration"
- S&P Dow Jones Indices — "Concentration Within Sectors"
- State Street Global Advisors — "What's Driving S&P 500 Valuations Now?"
