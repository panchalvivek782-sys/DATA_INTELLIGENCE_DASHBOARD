# PR. Final Project — Data Intelligence Dashboard

An end-to-end Excel data intelligence and reporting solution analyzing 230 customer transactions across customer segmentation, dynamic filtering, What-If scenario modeling, statistical regression, and interactive executive dashboards.

---

##  Workbook Structure

| Sheet Name | Purpose & Key Features |
| :--- | :--- |
| **`Dashboard`** | Executive overview featuring a dynamic **Region Slicer**, KPI cards with conditional formatting badges, a Top 5 High-Value Customers table, Category Performance with traffic-light icons, embedded Line/Bar/Pie charts, and a Final Storytelling Report. |
| **`Raw Data`** | Transactional dataset (230 records) with dynamic financial formulas (`Gross Revenue`, `Net Revenue`, `Profit`), Date & Time functions (`TODAY`, `EOMONTH`, `DATEDIF`), `TEXT` abbreviations, and an iterative `NOW()` audit timestamp column. |
| **`Analysis`** | Customer GroupBy summary (`SUMIF`/`COUNTIF`), dynamic `=FILTER()` multi-value extraction for High-Value VIPs, `INDEX`/`MODE`/`MATCH` product & repeat buyer formulas, two-list name matching, Scenario Manager & Goal Seek modeling, and Linear Regression (`Profit` vs. `Net Revenue`). |
| **`Visualizations`** | Pivot-style summary tables (monthly timeline with `▲`/`▼` custom growth arrows, product sales rankings, and regional revenue shares) driving dynamic Line, Bar, and Pie charts. |

---

##  Key Topics & Excel Functions Implemented

1. **Date & Time Functions:** Uses `TODAY()`, `NOW()`, `DATEDIF()` (days since order), and `EOMONTH()` (month-end billing alignment) across `Raw Data` and `Visualizations`.
2. **Dynamic `FILTER` Function:** Extracts multi-column records (`ID`, `Name`, `Region`, `Total Revenue`) for all customers classified as `High-Value VIP` in `Analysis`.
3. **Conditional Formatting with Icons & Arrows:** Applies color-coded row highlights, traffic-light icon sets (`3TrafficLights1`), and custom number formatting arrows (`▲` / `▼`) for KPIs and MoM growth.
4. **Iterative Timestamp (`NOW`):** Uses a self-referencing `=IF(A2<>"", IF(S2="", NOW(), S2), "")` formula in `Raw Data` to lock transaction timestamps when iterative calculations are enabled.
5. **What-If Analysis (Scenario Manager & Goal Seek):** Compares Best Case (5% discount), Base Case, Worst Case (20% clearance), and Goal Seek target profit (`$48,000`) discount thresholds in `Analysis`.
6. **Linear Regression (Data Analysis ToolPak):** Evaluates `Profit` (Y) vs. `Net Revenue` (X) using `RSQ`, `STEYX`, `INTERCEPT`, and `SLOPE`.
7. **GroupBy & Frequency Formulas:** Identifies High-Value VIP customers via `SUMIF`/`LARGE` and finds the most frequently purchased product and top repeat customer using `INDEX` + `MODE` + `MATCH`.
8. **Two-List Comparison & `TEXT` Abbreviations:** Compares Q4 Top Buyers against the Loyalty Roster using `COUNTIF`/`IF` and generates customer initials (`LEFT`/`MID`/`UPPER`) and 3-letter region codes.
9. **Interactive Dashboard & Storytelling:** Combines a Region dropdown slicer, KPI indicators, Pivot-style charts (Line, Bar, Pie), and actionable business insights.

---

##  How to Use

1. Open **`Data_Intelligence_Dashboard.xlsx`** in Microsoft Excel (Excel 2021 / Microsoft 365 recommended for full `FILTER` dynamic array support).
2. Enable **Iterative Calculation** (*File → Options → Formulas → Enable iterative calculation*) so the `NOW()` timestamp column locks entry times cleanly.
3. Start on the **`Dashboard`** tab and use the **Region Slicer** in cell **`C5`** (`All Regions`, `North`, `South`, `East`, `West`) to dynamically filter headline KPI metrics.
