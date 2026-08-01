# Sales Case Study — Interactive Sales & Pricing Analysis

A daily sales dataset for a single retail product, analyzed to uncover pricing trends, promotional elasticity, and seasonal patterns — delivered as a formula-driven Excel workbook and an interactive PowerPoint dashboard.

---

##  Repository Contents

| File | Description |
|---|---|
| `Sales_Case_Study_2021.xlsx` | Raw source data (Date, Sales, Cost of Sales, Quantity Sold) |
| `Sales_Case_Study_Analysis.xlsx` | Processed workbook — calculated metrics, pivot-style summaries, and charts |
| `Sales_Case_Study_Interactive.pptx` | Click-through interactive presentation for stakeholders |
| `README.md` | This file |

---

##  Objective

Using 1,053 days of transactional data (Dec 2013 – Nov 2016), the goal was to:

1. Calculate daily **unit sales price** and **average unit price**
2. Calculate daily **% gross profit** and **% gross profit per unit**
3. Identify **promotional periods** and estimate the **price elasticity of demand** during each
4. Surface any other actionable insights (trends, seasonality, day-of-week patterns)

---

## Methodology

**Raw Data → Calculated Fields**

| Metric | Formula |
|---|---|
| Unit Price | `Sales / Quantity Sold` |
| Gross Profit | `Sales - Cost of Sales` |
| Gross Profit % | `Gross Profit / Sales` |
| Gross Profit per Unit | `Gross Profit / Quantity Sold` |
| Price Elasticity of Demand | `% Δ Quantity ÷ % Δ Price` (vs. prior period) |

<img width="1436" height="782" alt="image" src="https://github.com/user-attachments/assets/67f491c6-fde2-476b-9bb1-bd24ed764992" />


All calculations are live Excel formulas (`SUMIFS`, `AVERAGEIFS`) — the workbook recalculates automatically if the source data changes. No hardcoded values.

**Summary tables built (act as pivot tables):**
- Monthly Summary — sales, quantity, avg unit price, avg margin per month
- Weekday Summary — average performance by day of week
- Year-over-Year Summary — month-by-month comparison across 2014–2016

- <img width="1462" height="552" alt="image" src="https://github.com/user-attachments/assets/a23f47da-81bb-4ac7-8d58-69c0d6ed697e" />


---

## Key Findings

- **Total Sales:** R186.9M across 5.28M units sold
- **Average unit price:** R37.07 (range: R30.70 – R43.81)
- **Overall gross margin:** -0.9% — essentially break-even, with quarterly swings from -5% to +8%
- **Promotions work — a lot:** 3 identified promo periods (Aug 2014, Apr 2016, Jun 2016) show price cuts of 5–12% driving volume increases of 35–156%. Estimated elasticity ranges from **-4.2 to -22.3**, meaning demand is highly price-sensitive
- **Weekends dominate:** Friday and Saturday sales run **~82% above** the weekday average
- **Seasonality:** August 2014 is the single strongest month in the dataset, aligning with the promotional spike found above
- <img width="1357" height="747" alt="image" src="https://github.com/user-attachments/assets/5b704ccd-d210-4c21-8afc-05d1f007027f" />


---

## Deliverables

### 1. Excel Workbook (`Sales_Case_Study_Analysis.xlsx`)
- `Raw Data` — source data plus calculated columns
- `Monthly Summary`, `Weekday Summary`, `YoY Summary` — pivot-style aggregations
- `Dashboard` — 6 linked charts (monthly trend, price trend, margin trend, elasticity view, weekday performance, YoY comparison)

### 2. Interactive Presentation (`Sales_Case_Study_Interactive.pptx`)
A click-through deck for non-technical stakeholders:
- Landing page → clickable navigation menu → 6 analysis sections → recommendations
- Every section links back to the menu — no linear scrolling required
- Native, editable PowerPoint charts throughout

---

##  Tools Used

- **Microsoft Excel** — data processing, formulas, pivot-style summaries, charts
- **Microsoft PowerPoint** — interactive stakeholder presentation
- 
- ** Databricks **
- 
---

##  Recommendations

1. **Lean into promotions** — demand is highly elastic; well-timed price cuts consistently drive volume gains that outweigh the discount
2. **Protect weekday margin** — review cost of sales on quieter weekdays (Mon–Thu) where volume alone won't offset thin pricing
3. **Staff and stock for Friday–Saturday** — align inventory and staffing with the ~82% weekend sales uplift
4. **Investigate the Q3/Q4 2016 margin recovery** — gross margin turned strongly positive (+5.8% to +8.4%); identify what changed and replicate it

---

## Author

**Data Analyst** — Sales Case Study, 2026
ALL LINKS

Lovable: https://sales-scope-live.lovable.app
Databricks:https://dbc-dca8249f-ed09.cloud.databricks.com/dashboardsv3/01f18b2bc8011427b9870aa24dca60fc/published?o=7474656124792699
Miro:https://miro.com/app/board/uXjVH2K3yd0=/?share_link_id=283863453290
