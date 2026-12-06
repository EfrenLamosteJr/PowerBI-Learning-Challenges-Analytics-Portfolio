# 📝 Power BI Learning Log (Lessons 1–8)

This log tracks my hands-on progress across 8 Power BI practice modules using the *Apocalypse Food Prep* datasets—capturing what I learned, what clicked conceptually, and the workflow mistakes or challenges I resolved.

---

## Lesson 01: Introduction, Filtering & Basic Charts
* **What I Learned:** How to import Excel workbooks into Power BI Desktop, build clustered column charts, configure interactive **Product Slicers**, and add a dynamic metric toggle between **Total Price** and **Average Price**.
* **What I Realized:** Aligning data filtering with the business objective makes dashboards cleaner. Because the goal was to save money on essential survival supplies, removing non-essential items (*Milk*) kept the analysis focused. Furthermore, while `Sum of Price` works when every store has equal monthly entries (4 per product), switching to `Average Price` is essential in real-world datasets with uneven purchase counts.
* **Mistake / Adjustment & Fix:** Initially relied only on `Sum of Price` to compare stores. Adding a `Total vs. Average` toggle prevented misleading comparisons if product frequencies change.

---

## Lesson 02: Power Query Editor (Data Cleaning & ETL)
* **What I Learned:** How to transform a messy, exported Pivot Table layout back into clean tabular data using **Power Query Editor**—specifically removing top blank/title rows, clicking **Use First Row as Headers**, filtering out blank rows, and deleting `Grand Total` rows and columns.
* **What I Realized:** Power Query acts like a recorded macro via the **Applied Steps** pane. Every transformation is non-destructive and reversible, and clicking **Close & Apply** loads the clean table while **Transform Data** lets me jump right back into the editor anytime.
* **Mistake / Fix:** Left subtotal/grand total rows in the initial preview, which would double-count sums in visuals. Resolved this by filtering out nulls on the primary column and removing the `Grand Total` column before loading.

---

## Lesson 03: Data Modeling & Table Relationships
* **What I Learned:** How to link separate tables in the **Model View** using primary/foreign keys (`ID` columns), configure cardinality (**One-to-Many `1:*`** vs. **Many-to-Many**), and manage **Cross-Filter Direction** (`Single` vs. `Both`).
* **What I Realized:** Coming from a relational database and SQL background, Power BI relationships work just like SQL `JOIN`s—except they stay active dynamically across visuals. Even when two dimension tables (like `Customer` and `Store`) aren't directly connected, they filter each other through a central fact table (`Sales`).
* **Best Practice Applied:** Kept cross-filter direction set to `Single` (from dimension lookup tables down to the fact table) to avoid ambiguous filter paths.

---

## Lesson 04: DAX (Data Analysis Expressions)
* **What I Learned:** How to create explicit **Measures**, **Calculated Columns**, and conditional `IF` statements in DAX, recognizing how the formula logic mirrors Excel functions.
* **What I Realized & Workflow Question:** Writing complex cleaning logic from scratch in DAX felt harder and less portable than prepping data upstream. I realized that cleaning and structuring base tables in **Excel or SQL first** makes datasets easier to share with teammates—while reserving **DAX Measures** inside Power BI for dynamic aggregations (`SUM`, `AVERAGE`, `DIVIDE`, `CALCULATE`) that respond to user slicers.
* **Mistake / Fix:** Confused when to use a Calculated Column vs. a Measure. Fixed this by keeping row-level flags in columns (or upstream in Power Query/Excel) and using Measures for dynamic KPI cards and charts.

---

## Lesson 05: Drill-Down Hierarchies
* **What I Learned:** How to stack multiple fields into a visual's Y-axis/X-axis to create an interactive **Drill-Down hierarchy**.
* **What I Realized:** Drill-down behaves like a contextual filter within a single chart—selecting or drilling into a parent category dynamically breaks the visual down into its child subcategories without needing extra charts on the canvas.

---

## Lesson 06: Conditional Formatting
* **What I Learned:** How to apply rule-based conditional formatting (background colors, font colors, and full-column data bars) to **Table** and **Matrix** visuals via `Format visual > Cell elements`.
* **What I Realized:** The threshold logic (`If value is greater than / less than...`) works identically to Excel's Conditional Formatting, making it easy to draw immediate visual attention to high-cost items or outliers inside dense tables.

---

## Lesson 07: Grouping Data with Bins & Lists
* **What I Learned:** How to group continuous numeric fields (like *Age* or *Salary*) into **Bins** (by specifying either **Bin Size**, such as `10` for `1–9`, `10–19`, `20–29`, or **Number of Bins**), group dates by Day/Month/Year, and manually group text categories using **Lists**.
* **What I Realized:** In Excel, grouping continuous numbers into ranges usually requires writing long, nested `IF` formulas. Power BI's built-in **Bins and Lists** feature automates categorization in seconds and keeps visuals clean and readable.

---

## Lesson 08: Visualizations & Dashboard Design
* **What I Learned:** How to combine diverse chart types—KPI cards, 100% stacked column charts, scatter plots, line trends, and donut/pie charts—to match the visual form to the underlying data relationship.
* **What I Realized:** Prior experience building dashboards in **Excel** and **Tableau** transferred directly to Power BI: using KPI cards at the top for headline numbers, line charts for time trends, stacked bars for part-to-whole comparisons, and scatter plots for two-variable correlations.
