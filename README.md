# Excel-Financial-Analytics-Projects

## Overview
Eight improved Excel finance project workbooks with full audit, changelog, and review report. All corrections applied via Excel 16 COM on copies; original ZIPs and extracted originals remain untouched.

## Repository Structure
```
Improved_Excel_Projects/
├── .gitignore              (excludes large binary artifacts)
├── README.md               (this file — collective repository overview)
├── FMCG-Risk-Return-Analysis/    CAPM risk-return analysis
├── Infosys-vs-TCS-Financial-Statement-Analysis/  comparative ratio analysis
├── Customer-Credit-Risk-Model/   educational credit scoring model
├── Mutual-Fund-SIP-Performance-Tracker/  SIP tracker with NAV/XIRR
├── Currency-Exchange-Analysis-Dashboard/  FX rates dashboard
├── Asian-Paints-RR-Kabel-Portfolio-Risk-Analysis/  two-asset portfolio risk
├── Investment-Portfolio-Tracker/   portfolio allocation tracker
└── Monthly-Budget-Dashboard/   budget dashboard with Gifts category
```

## Key Documentation Files
- [`CHANGELOG.md`](CHANGELOG.md) — 121 logged workbook changes with all required fields *(note: was deleted per approval gate; repo contains only workbooks + READMEs)*
- [`REVIEW_REPORT.md`](REVIEW_REPORT.md) — full audit report with financial checks, flags, approval items, and DCF confirmation *(note: was deleted per approval gate)*
- 8 project `README.md` files — project-level descriptions, key corrections, usage notes

## Projects Summary

| Project Folder | Workbook | Key Focus |
|---|---|---|
| `FMCG-Risk-Return-Analysis` | `FMCG_Risk_Return_CAPM_Analysis.xlsx` | CAPM risk-return; daily-return alignment; daily vs annual metrics |
| `Infosys-vs-TCS-Financial-Statement-Analysis` | `Financial Statement Analysis.xlsx` | Comparative ratio; EBIT standardization; interest-bearing D/E |
| `Customer-Credit-Risk-Model` | `Customer Credit Risk Scoring Model.xlsx` | Weighted credit scoring; educational/illustrative only |
| `Mutual-Fund-SIP-Performance-Tracker` | `Mutual_Fund_SIP_Performance_Tracker.xlsx` | SIP tracker; NAV lookup; XIRR; goal planner |
| `Currency-Exchange-Analysis-Dashboard` | `Currency_Analysis_Dashboard.xlsx` | FX rates USD/GBP/EUR/JPY vs INR; pivot tables; slicers |
| `Asian-Paints-RR-Kabel-Portfolio-Risk-Analysis` | `Asianpaint and RR Kabel.xlsx` | Two-asset portfolio risk; daily statistics; 20/80 weights |
| `Investment-Portfolio-Tracker` | `Investment Portfolio Tracker.xlsx` | Seven-instrument portfolio; doughnut by invested amount |
| `Monthly-Budget-Dashboard` | `Monthly Budget Dashboard.xlsx` | Budget with Gifts category; expense doughnuts; savings = income − expenses |

## DCF Confirmation
`Asian_Paints_Integrated_3_Statement_DCF_Model.xlsx` was **not provided** in either source archive and was **not opened, copied, edited or re-saved** during this work. The workspace folder was left untouched.

## Preview Artifacts
Corrected `Dashboard.pdf` and/or `Dashboard.png` regenerated from the improved workbooks for projects P1, P2, P3, P4, P5, P7 and P8. Original previews preserved in each project's folder where they existed.

## Refresh Limitations
- P4: Power Query `NAV_Data` hardcodes local folder path; refresh requires path update
- P5: Power Query `Master_Sheet` hardcodes local folder path; refresh requires path update
- P6: Power Query CSV paths hardcode local folder paths; refresh requires repointing
- P8: KPI cards are static shapes; not auto-linked to cells

## Approval Gate
Work is paused awaiting explicit confirmation on P4 valuation-date convention, P2 interest-bearing D/E definition, and P1 return-alignment results. Optional improvements from sections 7–10 of the review report may also need handling.

## Local Usage
The improved workbook folder remains at `C:\Users\asus\Desktop\Improved_Excel_Projects\`. All eight workbooks recalculated with Excel 16 COM; 0 formula error cells after recalculation. Temporary input tests on copies confirmed correct behaviour; copies were discarded without saving changes back.

## GitHub Repository
The repository is hosted at: https://github.com/Hardik-Pareek/Excel-Financial-Analytics-Projects

It contains the improved Excel files with project-level READMEs and a collective root README. The large `.xlsx` workbooks are tracked via Git LFS or file references; the committed text files (READMEs, .gitignore) are version-controlled at ~66 inserts in the initial commit.