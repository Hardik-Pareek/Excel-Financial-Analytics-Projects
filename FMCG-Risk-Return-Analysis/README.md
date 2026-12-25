# FMCG-Risk-Return-Analysis

## CAPM Risk-Return Analysis | Five FMCG Stocks

**Stocks:** HUL, Britannia, ITC, Nestle, Dabur  
**Data Type:** Daily returns, volatility, beta, CAPM expected return (annual)  
**Metrics:** Daily average, daily sample/population SD, beta, annual CAPM return

### Key Statistics

| Metric | HUL | Britannia | ITC | Nestle | Dabur |
|---|---|---|---|---|---|
| Daily Avg Return | 0.0058% | 0.1000% | -0.0702% | -0.1255% | -0.0009% |
| Daily SD | 1.1710% | 1.2230% | 1.0674% | 3.4634% | 1.2826% |
| Beta | -0.061 | 0.104 | -0.149 | 0.291 | -0.174 |
| CAPM Return (Annual) | 6.51% | 7.83% | 5.81% | 9.33% | 5.61% |

### Features

- Daily return formulas aligned one row down (C3:C250 trailing returns)
- Beta regressions extended to full return range
- Daily vs annual metrics clearly distinguished (CAPM Expected Return is annual)
- Dynamic dashboard commentary driven by live data (not hardcoded statements)
- Population SD (STDEV.P) in Dashboard; sample SD (STDEV.S) in Summary

### Notes

- Nestle price series contains unadjusted 2-for-1 split; prices not adjusted without approval
- SD estimator inconsistency disclosed (STDEV.P vs STDEV.S); annualised risk not added
- DCF workbook excluded; see root repository documentation

### Files

- `FMCG_Risk_Return_CAPM_Analysis.xlsx` — Main workbook
- `Dashboard.pdf`, `Dashboard.png` — Corrected preview images

---

*Improved Excel Analytics Project — daily returns aligned; original labels and formulas preserved where possible.*