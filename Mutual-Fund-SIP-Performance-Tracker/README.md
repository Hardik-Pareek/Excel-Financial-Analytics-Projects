# Mutual Fund SIP Performance Tracker

## Systematic Investment Plan Performance and Value Analysis

### Project Overview
A mutual fund Systematic Investment Plan (SIP) performance tracking tool that monitors investment value, returns, and goal progress for SIP-based mutual fund investments. Built in Microsoft Excel for automated SIP analysis and goal tracking.

### Objectives
- Track all SIP investments across multiple mutual funds
- Calculate current value and returns for each SIP
- Compute XIRR (Extended Internal Rate of Return) for irregular SIP timing
- Monitor goal-based progress and target achievement
- Compare performance across different SIPs and fund categories
- Support systematic investment planning and review

### SIP Metrics Tracked
- **SIP Amount**: Fixed monthly investment amount
- **SIP Start Date**: First investment date
- **SIP Status**: Active, paused, or completed
- **Current Value**: Market value of SIP investment today
- **Total Invested**: Cumulative amount invested to date
- **Absolute Return**: (Current Value - Total Invested) / Total Invested
- **XIRR**: Annualized internal rate of return accounting for irregular timing
- **Date of Next SIP**: Scheduled next investment date
- **Goal Value**: Target amount for specific financial goal
- **Goal Progress**: (Current Value / Goal Value) × 100%

### Workbook Structure
The model consists of worksheets for comprehensive SIP tracking:

| Worksheet | Purpose |
|---|---|
| SIP Holdings | All SIP investments and basic details |
| SIP Cash Flows | All SIP installments and transaction history |
| SIP Performance | Calculated returns (XIRR, absolute, CAGR) |
| SIP Goals | Goal-based tracking and progress |
| SIP Comparison | Peer comparison across multiple SIPs |
| SIP History | Time-series of SIP value and invested amount |
| Dashboard | Visual summary of SIP performance and goals |

### Key Features
- Multiple SIP tracking across different mutual funds
- XIRR calculation for each SIP with irregular installment timing
- Automatic current value lookup (NAV-based or user-entered)
- Goal tracking with progress percentage visualization
- Comparative analysis across SIPs and fund categories
- Time-series value and invested amount tracking
- Interactive filters for fund category, date range, and performance range
- Automatic SIP status (active/paused/completed) detection

### How to Use
1. Open the `Mutual Fund SIP Performance Tracker.xlsx` file in Microsoft Excel (version 2016 or later recommended)
2. Enter all existing SIP investments on the `SIP Holdings` worksheet (fund name, SIP amount, start date, current NAV)
3. Record all SIP installments on the `SIP Cash Flows` worksheet (date and amount — the model can auto-populate from holdings)
4. Review the `SIP Performance` worksheet for calculated XIRR and returns
5. Track goal progress on the `SIP Goals` worksheet
6. Compare performance across SIPs on the `SIP Comparison` worksheet
7. Examine the `SIP History` worksheet for time-series value growth
8. Review the `Dashboard` worksheet for visual summaries and key metrics
9. Update NAVs regularly to keep valuations current
10. Use filters to analyze SIP performance by category, date, or amount
11. Do not modify XIRR cash flow timing or formula references without understanding the calculation methodology

### Assumptions and Limitations
- XIRR accuracy depends on all installment dates and amounts being recorded completely and correctly
- Current NAV manually entered or last known; automatic NAV feeds not provided
- SIP performance based on NAV; does not include dividend reinvestment unless recorded
- Goal progress is calculated as current value divided target; goal values are user-defined
- Does not account for exit loads, taxes, or transaction costs
- SIP comparison peer group may not be fully representative of all available funds

### Skills Demonstrated
- SIP performance measurement and XIRR calculation
- Mutual fund investment tracking and analysis
- Excel financial functions (XIRR, XNPV, IRR, FV, PV)
- Goal-based investment planning and progress tracking
- Time-series financial data management
- Performance attribution and comparative analysis

### Project Files
- `Mutual Fund SIP Performance Tracker.xlsx` — Complete SIP performance tracking workbook

---

*This model was developed as part of MBA Finance coursework and demonstrates proficiency in mutual fund SIP analysis and Excel-based investment performance tracking.*