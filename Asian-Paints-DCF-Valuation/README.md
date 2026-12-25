# Asian Paints Integrated Three-Statement DCF Model

## Project Overview
A comprehensive three-statement discounted cash flow (DCF) valuation model for Asian Paints, built in Microsoft Excel. This model values the company based on its fundamental financial performance and future cash flow projections.

### Objectives
- Value Asian Paints using a rigorous DCF methodology
- Model historical financial statements (Income Statement, Balance Sheet, Cash Flow Statement)
- Calculate free cash flow to the firm (FCFF) and present value of operations
- Perform sensitivity analysis on key valuation drivers
- Support investment decision-making with a structured, transparent framework

### Workbook Structure
The model consists of 16 worksheets, each serving a specific purpose:

| Worksheet | Purpose |
|---|---|
| 01 Cover | Title page and key valuation assumptions |
| 02 Executive Summary | Summary of key valuation outputs and summary metrics |
| 03 Sources & Data | Raw data inputs and reference data used in the model |
| 04 Historical Financials | Historical income statement, balance sheet, and cash flow data |
| 05 Assumptions | Key growth margins, capex, WACC, and other valuation assumptions |
| 06 Income Statement | Projected income statement based on assumptions |
| 07 Balance Sheet | Projected balance sheet balancing assets, liabilities, and equity |
| 08 Cash Flow Statement | Derivation of free cash flow from the projected financials |
| 09 Working Capital Schedule | Working capital projections and calculations |
| 10 PP&E and Depreciation Sched | Depreciation and capital expenditure projections |
| 11 Debt Schedule | Debt repayment schedule and interest calculations |
| 12 WACC Calculation | Weighted average cost of capital calculation based on capital structure |
| 13 DCF Valuation | Calculation of present value of free cash flows and terminal value |
| 14 Sensitivity Analysis | Analysis of how valuation changes with key driver variations |
| 15 Financial Dashboard | Visual summary of key metrics, charts, and valuation highlights |
| 16 Model Checks | Integrated error checks and balance sheet balancing validations |

### Financial Methodology
- **Three-statement model**: Links income statement, balance sheet, and cash flow statement
- **Free Cash Flow to Firm (FCFF)**: Calculated as operating cash flow minus capital expenditures, adjusted for working capital changes
- **Terminal Value**: Calculated using the perpetuity growth method at the end of the projection period
- **Enterprise Value**: Present value of projected free cash flows plus present value of terminal value
- **Equity Value**: Enterprise value minus net debt (total debt minus cash)
- **Implied Share Price**: Equity value divided by diluted shares outstanding

### Financial Concepts Applied
- Three-statement modeling
- Discounted cash flow (DCF) valuation
- Free cash flow (FCFF) calculation
- Weighted average cost of capital (WACC)
- Perpetuity growth terminal value method
- Sensitivity analysis via tornado chart and two-way data table
- Cash flow statement reconstruction
- Balance sheet balancing and error checking

### How to Use
1. Open the `Asian_Paints_Integrated_3_Statement_DCF_Model.xlsx` file in Microsoft Excel (version 2016 or later recommended)
2. Review the assumptions on the `05 Assumptions` worksheet and modify as needed for your analysis
3. The model will automatically recalculate all linked worksheets
4. Review the `13 DCF Valuation` worksheet for the resulting enterprise and equity value
5. Use the `14 Sensitivity Analysis` worksheet to understand valuation sensitivity to key drivers
6. Do not modify formula cells or worksheet structure without understanding the interdependencies

### Excel Functions and Features
- Circular reference handling and iteration control
- Data validation lists for input assumptions
- Structured table references for scalable formulas
- XNPV and XIRR functions for cash flow discounting
- DATE, EOMONTH, and other date functions for period modeling
- IF, AND, OR logical functions for conditional calculations
- SUMIFS and INDEX/MATCH for data lookup and aggregation
- Chart creation (line charts, bar charts, scatter plots) for sensitivity analysis
- PivotTable features for data summarization
- Worksheet protection selectively applied to prevent accidental formula changes
- Named ranges for key input cells and parameters

### Key Findings
- Valuation results are specific to the model's input assumptions
- The model provides a structured framework for DCF analysis
- Sensitivity analysis identifies key value drivers

### How to Use
1. Open the `Asian_Paints_Integrated_3_Statement_DCF_Model.xlsx` file in Microsoft Excel (version 2016 or later recommended)
2. Review the assumptions on the `05 Assumptions` worksheet and modify as needed for your analysis
3. The model will automatically recalculate all linked worksheets
4. Review the `13 DCF Valuation` worksheet for the resulting enterprise and equity value
5. Use the `14 Sensitivity Analysis` worksheet to understand valuation sensitivity to key drivers
6. Do not modify formula cells or worksheet structure without understanding the interdependencies

### Assumptions and Limitations
- Valuation results are highly dependent on the accuracy of input assumptions
- The model uses a perpetuity growth method for terminal value, which assumes a constant growth rate in perpetuity
- The model requires manual input of key assumptions (WACC, growth rate, capex, etc.)
- Results should be validated with additional valuation methods (comparable company analysis, precedent transactions)
- The model is designed for educational and analytical purposes; do not rely solely for investment decisions

### Skills Demonstrated
- Three-statement financial modeling
- DCF valuation methodology
- Excel proficiency for financial analysis
- Data analysis and interpretation
- Sensitivity and scenario analysis
- Financial statement reconstruction
- Worksheet design and integrity maintenance

### Project Files
- `Asian_Paints_Integrated_3_Statement_DCF_Model.xlsx` — The complete 16-worksheet DCF valuation model

---

*This model was developed as part of MBA Finance coursework and demonstrates proficiency in Excel-based financial modeling and valuation techniques.*