# Candy Sales & Profitability Dashboard (Excel & Power Pivot)

An interactive business intelligence dashboard built in **Microsoft Excel** using **Power Pivot**, a **Star Schema data model**, **DAX measures/KPIs**, and dynamic **PivotCharts & Slicers** to analyze candy sales performance, gross profit, profit margins, and trends over time across divisions and regions.

---

## Dashboard Preview
![Candy Sales Dashboard](DashBoard.png)

### Data Model & Power Pivot (Star Schema)
![Power Pivot Data Model](Data-Model.png)

---

## Project Objectives
* Consolidate multi-table candy sales data into a clean **Star Schema** in Power Pivot.
* Track headline KPIs (**Total Sales**, **Gross Profit**, **Profit Margin %**, and **Target Achieved %**) with red/yellow/green status thresholds.
* Compare **Division performance** (`Chocolate`, `Other`, `Sugar`) against sales and profit targets.
* Enable interactive filtering by **Region** (`Atlantic`, `Gulf`, `Interior`, `Pacific`) and **Order Date** (Timeline slicer).

---

## Key Features & Visuals
1. **Top KPI Summary Row:**
   * **Total Sales:** `$141,783.63`
   * **Total Gross Profit:** `$93,442.80`
   * **Profit Margin %:** `65.9%` (Target: `60%` Green, `<50%` Red)
   * **Target Achieved %:** `315%`
2. **4-Chart Interactive Grid (`DashBoard` tab):**
   * **Sales vs. Target by Division** (`SalesBar`) — Clustered column chart comparing actual sales against goals.
   * **Gross Profit by Division** (`GrossProfitBar`) — Highlights profit volume driven by each division.
   * **Profit Margin % by Division** (`ProfitMarginBar`) — Compares margin efficiency individually across divisions (rather than a pie chart).
   * **Sales Over Time** (`TimeBasedBar`) — Line chart tracking sales trends using a `Calendar` date hierarchy.
3. **Interactive Slicers:**
   * **Order Date Timeline** & **Region Slicer** linked to every PivotChart via **Report Connections**.

---

## Data Model & Workbook Structure
* **Fact Table:** `(Mainsheet)MasterCandySale` (core sales transactions & DAX measures)
* **Dimension Tables:** `CandyProducts`, `Can_Factories`, `Candy_Targets`, `candyDist`, `Uzips`
* **Supporting Chart Sheets (PivotTables):** `SalesBar`, `GrossProfitBar`, `ProfitMarginBar`, `TimeBasedBar`
* **Presentation Sheet:** `DashBoard` (executive-ready view with hidden backend sheets)

---

## Key Insights
* **Chocolate** drives the majority of both revenue and gross profit volume.
* **Sugar** generates lower total sales volume but maintains a strong **profit margin (~66.6%)**, close to Chocolate (~67.4%).
* **Other** lags in margin efficiency (~44.8%), falling below the 50% red KPI threshold—making it a prime area for pricing or cost review.

---

## Tools & Skills Used
* **Microsoft Excel** (PivotTables, PivotCharts, Slicers, Timelines, Dashboard Design)
* **Power Pivot** (Data Modeling, Star Schema Relationships, Date Hierarchies)
* **DAX** (Calculated Measures & KPI Thresholds)

---

## How to Use
1. Download `Full Project.xlsx` from this repository.
2. Open it in **Microsoft Excel** (Excel 2016/2019/365 with Power Pivot enabled).
3. Go to the **`DashBoard`** tab and use the **Region** and **Order Date** slicers to filter all visuals dynamically.

---

## Author
**Mahammad Irfan**  
(https://www.linkedin.com/in/mahammad-irfan-129375457?utm_source=share_via&utm_content=profile&utm_medium=member_android)
