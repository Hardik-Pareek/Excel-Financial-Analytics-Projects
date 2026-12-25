# FMCG Risk-Return Analysis

## FMCG Sector | Daily Returns & Volatility | CAPM Expected Return (Annual)

### Project Overview
An analysis of five FMCG (Fast-Moving Consumer Goods) stocks evaluating daily returns, volatility, beta, and CAPM-based expected return. Built in Microsoft Excel for sector-level risk-return comparison.

### Stocks Analyzed
- **HUL** (Hindustan Unilever Limited)
- **Britannia Industries Limited**
- **ITC Limited**
- **Nestle India Limited**
- **Dabur India Limited**

### Project Overview
An analysis of five FMCG (Fast-Moving Consumer Goods) stocks evaluating daily returns, volatility, beta, and CAPM-based expected return. Built in Microsoft Excel for sector-level risk-return comparison.

### Objectives
- Calculate daily returns and volatility for each FMCG stock
- Estimate beta relative to Nifty 50 index
- Compute CAPM expected return (annual) for each stock
- Compare positive trading day percentages across the sector
- Identify relative risk and return characteristics among FMCG peers

### Methodology
- **Daily Return**: Calculated as `(Close_t / Close_{t-1}) - 1` from historical closing prices
- **Volatility (Daily SD)**: Standard deviation of daily returns
- **Beta**: Regression coefficient of stock returns against Nifty 50 index returns
- **CAPM Expected Return (Annual)**: `R_f + Beta × (R_m - R_f)` adapted with annualization, where risk-free rate is implicit in the model framework
- **Positive Days %**: Percentage of trading days with positive returns
- **Analysis Period**: Approximately January – August 2025 (250 trading days)

### Workbook Structure
The model consists of 8 worksheets, each serving a specific purpose:

| Worksheet | Purpose |
|---|---|
| HINDUSTAN UNI | HUL daily price data, returns, and beta |
| BRITANNIA | Britannia daily price data, returns, and beta |
| ITC | ITC daily price data, returns, and beta |
| NESTLE | Nestle daily price data, returns, and beta |
| DABUR | Dabur daily price data, returns, and beta |
| NIFTY 50 | Nifty 50 index daily close and returns |
| Summary | Aggregated risk-return metrics for all five stocks |
| Dashboard | Visual summary of CAPM metrics and sector comparisons |

### Key Features
- Five FMCG stocks with full daily return history (250+ trading days)
- Beta estimation against Nifty 50 for each stock
- Daily volatility (standard deviation of returns) per stock
- CAPM expected return (annual) calculated from beta
- Positive trading day percentage per stock
- Interactive data range for period analysis
- Pre-computed summary metrics in one place
- Dashboard with visual comparison and key findings

### Dashboard Summary Metrics
| Company | Avg Daily Return | Volatility (Daily) | Beta | CAPM Expected Return (Annual) | Positive Days % |
|---|---|---|---|---|---|
| HUL | 5.75E-05 | 0.01169 | -0.06093 | 0.06513 | 47.98% |
| Britannia | 0.00100 | 0.01221 | 0.10370 | 0.07830 | 54.03% |
| ITC | -0.00070 | 0.01065 | -0.14889 | 0.05809 | 46.37% |
| Nestle | -0.00126 | 0.03456 | 0.29113 | 0.09329 | 51.62% |
| Dabur | -9.13E-06 | 0.01280 | -0.17355 | 0.05612 | 51.21% |

### Key Findings
- Among FMCG peers, **Nestle shows the highest daily volatility (3.46%)**, while **ITC shows the lowest (1.07%)**
- **Britannia shows the highest share of positive trading days (54.0%)** among the five FMCG stocks
- **Nestle has the highest CAPM expected return (9.33%)** with a beta of 0.29
- **HUL, ITC and Dabur have negative betas** and lower market sensitivity
- Volatility varies significantly across the FMCG sector (1.07% to 3.46 daily SD)
- Positive day frequency ranges from 46.4% to 54.0% across the sample

### How to Use
1. Open the `FMCG_Risk_Return_CAPM_Analysis.xlsx` file in Microsoft Excel (version 2016 or later recommended)
2. Review individual stock data on the HUL, Britannia, ITC, Nestle, and Dabur worksheets
3. Examine the NIFTY 50 worksheet for the benchmark index returns
4. Check the Summary worksheet for aggregated risk-return metrics (Average Daily Return, Daily SD, Beta, Expected Return Annual)
5. Review the Dashboard worksheet for visual comparisons and key findings
6. Use the data to compare FMCG stock sensitivity (beta) and volatility characteristics
7. Do not modify formula cells or data ranges without understanding the return calculation methodology

### Assumptions and Limitations
- Beta estimation depends on the chosen estimation window and frequency (approximately 250 trading days)
- Historical daily returns do not guarantee future performance
- CAPM expected return assumes market efficiency and a risk-free rate implicit in the model
- Five-stock sample may not represent the full FMCG sector universe
- Analysis period (Jan–Aug 2025) is specific and may not generalize to other periods
- Betas are calculated against Nifty 50; different benchmarks would yield different values
- Does not include dividend adjustments or total return calculations

### Skills Demonstrated
- FMCG sector analysis and comparative risk-return analysis
- Beta estimation and regression against market index
- Daily volatility calculation and annualization
- CAPM expected return computation
- Positive day frequency analysis
- Excel statistical functions and data analysis

### Project Files
- `FMCG_Risk_Return_CAPM_Analysis.xlsx` — Complete FMCG risk-return analysis workbook with 5 stock data sheets, Nifty 50 benchmark, Summary, and Dashboard

---

*This model was developed as part of MBA Finance coursework and demonstrates proficiency in sector analysis and Excel-based risk-return evaluation.*