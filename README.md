# 📊 Power BI Learning Challenges & Analytics Portfolio

Welcome to my **Power BI Learning Repository**! This repo documents my structured, hands-on progression through **Microsoft Power BI**—covering data cleaning in Power Query, relational data modeling, DAX calculations, drill-down hierarchies, conditional formatting, binning, and interactive dashboard design.

> 💡 *Looking for my end-to-end Capstone Project? Check out my separate repository featuring the **Data Professional Survey Breakdown** dashboard.*

---

## 🖥️ Featured Practice Dashboard: Grocery & Store Pricing Analysis

Built during **Lesson 1** using the *Apocalypse Food Prep* dataset to solve a practical business question: **Which grocery store offers the lowest cost for essential supplies over a 4-month period?**

![Retail Store Pricing Dashboard](Practice-Lessons/screenshots/Retail-Store-Pricing-Dashboard.png)

### Key Analytical Decisions & Features
* **Business-Driven Filtering:** Removed non-essential items (*Milk*) directly in Power Query/Filters to focus purely on core survival staples (*Rice, Dried Beans, Bottled Water, Canned Vegetables*).
* **Dynamic Metric Toggle (`Total Price` vs. `Average Price`):** Added a parameter toggle so users can compare cumulative spending alongside unit averages—a safeguard when real-world datasets have uneven purchase frequencies.
* **Store Comparison:** Identified **Costco ($210.02)** as the cheapest overall store compared to **Target ($219.07)** and **Walmart ($225.15)**, while enabling product-level "cherry-picking" across stores.
* **Monthly Expense Tracking:** Visualized month-over-month spending trends from **January ($155.35)** to **April ($169.89)**.

---

## 📚 Curriculum & Module Breakdown

| Module | Topic | Power BI File (`.pbix`) | Dataset (`.xlsx`) | Key Skills Practiced |
| :--- | :--- | :--- | :--- | :--- |
| **Lesson 01** | Intro & Basic Charts | `Power BI lesson 1.pbix` | `Apocolypse Food Prep.xlsx` | Canvas layout, slicers, metric toggles, filtering |
| **Lesson 02** | Power Query Editor | `Power BI lesson 2__Power Query Editor.pbix` | `Apocolypse Food Prep - Power Query Editor.xlsx` | Removing rows/totals, promoting headers, Applied Steps |
| **Lesson 03** | Data Relationships | `Power BI lesson 3__Relationships.pbix` | `Apocolypse Food Prep - Relationship Tutorial.xlsx` | Star schema, `1:*` cardinality, cross-filter direction |
| **Lesson 04** | DAX Essentials | `Power BI lesson 4__DAX.pbix` | `Apocolypse Food Prep - DAX Tutorial.xlsx` | Explicit measures, calculated columns, `IF` logic |
| **Lesson 05** | Drill-Down Hierarchies | `Power BI lesson 5__DrillDown.pbix` | `Apocolypse Food Prep - Drill Down Tutorial.xlsx` | Multi-level Y-axis hierarchies, interactive drill-down |
| **Lesson 06** | Conditional Formatting | `Power BI lesson 6__ConditionalFormating.pbix` | `Apocolypse Food Prep - Conditional Formatting.xlsx` | Table cell elements, rule-based color scales & data bars |
| **Lesson 07** | Bins & Lists | `Power BI lesson 7__Bin&List.pbix` | `Apocolypse Food Prep - Bins Lists Tutorial.xlsx` | Numeric binning, date grouping, manual category lists |
| **Lesson 08** | Visualizations | `Power BI lesson 8__Visualization.pbix` | `Apocolypse Food Prep - Visualizations Tutorial.xlsx` | Scatter plots, 100% stacked bars, KPI cards, line trends |

---

## 📖 Documentation & Study Guides
* **[Lesson-by-Lesson Learning Log (`Practice-Lessons/LEARNING_LOG.md`)](Practice-Lessons/LEARNING_LOG.md):** Detailed notes on what I learned, key realizations, and troubleshooting fixes for every module.
* **[Power BI & Business Metrics Cheat Sheet (`Study-Notes-and-CheatSheet/PowerBI-and-Business-Metrics-Guide.md`)](Study-Notes-and-CheatSheet/PowerBI-and-Business-Metrics-Guide.md):** Quick reference covering ETL workflows, DAX vs. Excel/SQL best practices, and core financial KPIs (*Revenue, COGS, Gross/Net Profit, Profit Margin*).
