# Roadmap

## Current Status

| Phase | Status |
|-------|--------|
| Phase 0: Project Setup | ✅ Complete |
| Phase 1: Data Pipeline | ✅ Complete (tests pending) |
| Phase 2: Proof Layer | ✅ Complete (tests pending) |
| Phase 3: Frontend Scaffolding | ✅ Complete |
| Phase 4: Data Bridge | ✅ Complete |
| Phase 5: Landing Page | ✅ Complete |
| Phase 6: Machine Visualization | ✅ Complete |
| Phase 7: Tooltip System | ✅ Complete |
| Phase 8: Results Panel | ✅ Complete |
| Phase 9: Testing & Bug Fixes | ✅ Complete |
| Phase 10: Documentation | ✅ Complete |
| Phase 11: Deployment | ✅ Complete (automation pending) |
| Phase 12: Polish & Responsive | 🔲 In progress |
| Phase 13: ML Optimizer | 🔲 Future |
| Phase 14: Backtesting Engine | 🔲 Future |
| Phase 15: Polish & Launch | 🔲 Future |

---

## Open Issues by Phase

### Testing
| # | Title | Priority |
|---|-------|----------|
| [#1](https://github.com/zayansalman/sp-index-lab/issues/1) | T1.4: Write data pipeline tests | Medium |
| [#2](https://github.com/zayansalman/sp-index-lab/issues/2) | T2.5: Write proof layer tests | Medium |

### Deployment
| # | Title | Priority |
|---|-------|----------|
| [#3](https://github.com/zayansalman/sp-index-lab/issues/3) | T11.3–T11.4: Automate CI/CD pipeline (JSON export → Vercel) | **High** |

### Polish & Responsive
| # | Title | Priority |
|---|-------|----------|
| [#4](https://github.com/zayansalman/sp-index-lab/issues/4) | T12.1: Mobile responsive layout | **High** |
| [#5](https://github.com/zayansalman/sp-index-lab/issues/5) | T12.2: Page transitions (AnimatePresence) | Low |
| [#6](https://github.com/zayansalman/sp-index-lab/issues/6) | T12.3: Lazy-load charts | Medium |
| [#7](https://github.com/zayansalman/sp-index-lab/issues/7) | T12.4: Accessibility audit | Medium |
| [#8](https://github.com/zayansalman/sp-index-lab/issues/8) | T12.5: Open Graph social preview image | **High** |
| [#9](https://github.com/zayansalman/sp-index-lab/issues/9) | T12.6: Lighthouse audit (target ≥ 90) | Medium |

### ML Optimizer (Future)
| # | Title |
|---|-------|
| [#10](https://github.com/zayansalman/sp-index-lab/issues/10) | T13.1–T13.2: Classical optimizers (HRP, MVO, factor scoring) |
| [#11](https://github.com/zayansalman/sp-index-lab/issues/11) | T13.3: Regime detection HMM (3-state) |
| [#12](https://github.com/zayansalman/sp-index-lab/issues/12) | T13.4–T13.5: Ensemble optimizer + dynamic rebalancer |
| [#13](https://github.com/zayansalman/sp-index-lab/issues/13) | T13.6: Build the four index classes |
| [#14](https://github.com/zayansalman/sp-index-lab/issues/14) | T13.7: Write optimizer test suite |

### Backtesting Engine (Future)
| # | Title |
|---|-------|
| [#15](https://github.com/zayansalman/sp-index-lab/issues/15) | T14.1–T14.2: Backtest metrics + walk-forward engine |
| [#16](https://github.com/zayansalman/sp-index-lab/issues/16) | T14.3–T14.5: Backtest report, orchestrator, tests |

### Launch
| # | Title | Priority |
|---|-------|----------|
| [#17](https://github.com/zayansalman/sp-index-lab/issues/17) | T15.1: Performance attribution analysis | Medium |
| [#18](https://github.com/zayansalman/sp-index-lab/issues/18) | T15.2: Downloadable PDF research report | **High** |
| [#19](https://github.com/zayansalman/sp-index-lab/issues/19) | T15.3: Comparison vs real ETFs (XLG, RSP, QQQ) | **High** |
| [#20](https://github.com/zayansalman/sp-index-lab/issues/20) | T15.4: Launch — blog post, LinkedIn, community | Medium |

---

## Launch Checklist

Before going public:
- [ ] Issue #3: CI/CD automation (site data refreshes daily)
- [ ] Issue #4: Mobile layout (mobile users get a real experience)
- [ ] Issue #8: OG image (looks good when shared on LinkedIn)
- [ ] Issue #9: Lighthouse ≥ 90
- [ ] Issue #18: PDF research report (credibility artifact)
- [ ] Issue #19: ETF comparison (answers "why not just buy XLG?")

---

## Technical Debt

These items aren't tracked as issues but should be addressed before ML optimizer work:

- `src/optimizer/__init__.py` — empty, placeholder only
- `src/indices/__init__.py` — empty, placeholder only
- `src/backtest/__init__.py` — empty, placeholder only
- `notebooks/` — contains exploratory analysis, needs cleanup
- `app/Home.py` — Streamlit dashboard, partially implemented, superseded by the React frontend
