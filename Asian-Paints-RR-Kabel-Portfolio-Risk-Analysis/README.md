# Asian Paints & RR Kabel Portfolio Risk Analysis

## Two-Asset Portfolio Risk • Daily Statistics • 20/80 Weights

### Verified Statistics (20/80 weights)

| Metric | Asian Paints | RR Kabel | Portfolio |
|---|---|---|---|
| Average Daily Return | -0.01784% | 0.29246% | 0.23040% |
| Daily S.D. | 1.5358% | 2.5961% | — |
| Daily Variance | 0.00023588 | 0.00067398 | — |
| Daily Covariance | 8.34557E-05 | — | — |
| Correlation | 0.20931 | — | — |
| Daily Portfolio Risk (S.D.) | 2.16215% (cross-check) | — | 2.16215% |

### Features

- **Headers cleaned and relabeled** as daily metrics (ASIAN PAINT CLOSE, RR KABEL CLOSE, Return - Asian Paints, Return - RR Kabel, Portfolio Return)
- All statistics explicitly stated as **daily** (not annualised)
- Comment on H4 explains daily basis and annualisation factor
- No annualised metrics added; workbook remains descriptive statistics only
- 20/80 weights verified; portfolio SD cross-check matches closed-form calculation

### Notes

- Power Query connections read from hardcoded local CSV paths; refresh requires repointing
- Portfolio Risk!B:C are static values (not linked to live Power Query outputs); refreshing queries alone will not update risk table
- No charts or dashboard sheet in this workbook; corrected labels verified in-cell only
- DCF workbook excluded; see root repository documentation

### Files

- `Asianpaint and RR Kabel.xlsx` — Main workbook
- `Quote-Equity-ASIANPAINT-EQ-17-10-2025-17-10-2026.csv` — Asian Paints daily price data
- `Quote-Equity-RRKABEL-EQ-17-10-2025-17-10-2026.csv` — RR Kabel daily price data

---

*Improved Excel Analytics Project — headers cleaned; daily labels added; no annualisation; CSV source data restored.*