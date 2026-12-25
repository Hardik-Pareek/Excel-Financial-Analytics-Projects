# Currency Exchange Analysis Dashboard

## USD/INR • GBP/INR • EUR/INR • JPY/INR

### KPI Table (INR per one unit of foreign currency)

| Currency | Period Max | Period Min | Monthly Average |
|---|---|---|---|
| USD/INR | 83.6665 | 80.2888 | 82.0475 |
| GBP/INR | 107.6773 | 104.1872 | 105.6610 |
| EUR/INR | 92.2133 | 89.2811 | 90.5403 |

### Features

- **Six broken KPI formulas repaired** (USD average column range, GBP/BRP min/max referencing, EUR ranges)
- **Dashboard scope note:** covers **USD, GBP and EUR only**
- **JPY/INR excluded** from KPI scope — source series has only two values (0.6071 pre-31-Mar-2022, 0.6157 from 04-Apr-2022)
- Pivot tables and slicers (Months/Years) fully functional
- Working `_xlfn.MAXIFS/MINIFS` cells M6, M7, M11 left untouched for current Excel compatibility
- Plain `MIN`/`MAX`/`AVERAGE` wrapped in `IFERROR` for broader Excel version compatibility

### Notes

- Power Query `Master_Sheet` hardcodes local path; refresh requires update
- JPV/INR supporting file notes "Rupees per 100 Yen" — verify before reuse
- Demo video shows old KPI values

### Files

- `Currency_Analysis_Dashboard.xlsx` — Main workbook
- `Historic_Data.xlsx`, `Daily Exchange Rate of the Indian Rupee.xlsx` — Supporting data
- `Dashboard.pdf`, `Dashboard.png` — Corrected preview images
- `Video Demo.mp4` — Demo video (shows old KPI values)

---

*Improved Excel Analytics Project — KPI formulas repaired; scope note added; JPY staleness documented.*