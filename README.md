# ecommerce-sales-dashboard-excel
📊 Interactive E-commerce Sales Dashboard for Vrinda Store built in Excel. Includes data cleaning, PivotTables, and dynamic slicers to analyze sales trends, top states, order channels, and customer demographics for actionable insights. 🚀
# E-Commerce Sales Performance Dashboard (Excel)

An interactive Microsoft Excel workbook analyzing customer demographics, order records, and sales performance for **Vrinda Store**, structured for portfolio presentation and exploratory filtering.

## 📁 Workbook Structure
- **`Vrinda Store`** — Raw transactional order dataset (visible columns in current view include order/transaction IDs, customer IDs, gender segments such as `Men` and `Women`, age values and age-group buckets such as `Teenager`, `Adult`, and `Senior`, order dates such as `1/6/2022` / `Jan`, and fulfillment status such as `Delivered`).
- **`Dashboard`** — Presentation tab intended for visual charts, KPI cards, and interactive slicers.
- **`Analysis`** — Consolidated calculation/PivotTable sheet supporting the workbook's summaries.

## 🔍 Data & Schema Notes (From Visible Rows)
- **Customer & Demographic Fields:** Tracks `Men` / `Women` segments alongside numeric ages and grouped tiers (`Teenager`, `Adult`, `Senior`).
- **Order & Fulfillment Tracking:** Captures order identifiers, dates (e.g., `1/6/2022`, month label `Jan`), and status values (`Delivered` visible in sampled rows).
- **Row Depth:** Sampled rows extend past row `31,040`, indicating a multi-thousand-row retail log.

## 📊 KPIs & Insights (To Fill From `Dashboard` / `Analysis`)
> Total revenue, order counts, top states, and channel shares are not visible in the current `Dashboard` viewport—populate these directly from your `Analysis` PivotTables before finalizing:
- **Total Sales:**
- **Total Orders:** 
- **Top State by Sales:**
- **Top Channel:**
- **Fulfillment Rate (`Delivered` vs. Other):**

## 🛠️ Tools & Techniques Used
- **Microsoft Excel** (Workbook tab consolidation, PivotTables, data segmentation, slicers, and dashboard layout)

## 🚀 How to Use
1. Download `Vrinda Store Data Analysis (2).xlsx` from this repository.
2. Open it in Microsoft Excel (Desktop Excel recommended if you rely on full slicer/PivotTable interactivity).
3. Review **`Analysis`** to verify PivotTable refresh status, then inspect **`Dashboard`**.
