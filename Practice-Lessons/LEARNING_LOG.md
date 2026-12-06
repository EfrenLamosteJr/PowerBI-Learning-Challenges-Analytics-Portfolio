# 📝 Power BI Learning Log (Lessons 1 to 8)

This log tracks my hands-on progress across 8 Power BI practice lessons using the *Apocalypse Food Prep* datasets. It covers what I learned, what I realized, and the mistakes I fixed along the way.

---

## Lesson 01: Introduction, Filtering, and Basic Charts
- **What I Learned:** How to load Excel files into Power BI Desktop, create bar charts, add **Product Slicers**, and build a button toggle to switch between **Total Price** and **Average Price**.
- **What I Realized:** Filtering data based on the main goal makes dashboards much cleaner. Since the goal was to save money on basic food supplies, removing non-essential items (*Milk*) kept the report focused. Also, `Sum of Price` only works when every store has the same number of entries (4 per product). In real-world data with uneven purchase counts, `Average Price` is much safer to use.
- **Mistake and Fix:** At first, I only used `Sum of Price` to compare stores. Adding a `Total vs. Average` toggle fixed this so comparisons stay fair even when purchase counts are different.

---

## Lesson 02: Power Query Editor (Data Cleaning)
- **What I Learned:** How to turn a messy Pivot Table export back into a clean table using **Power Query Editor**. I removed blank top rows, used **Use First Row as Headers**, removed blank rows, and deleted `Grand Total` rows and columns.
- **What I Realized:** Power Query works like a step-by-step recorder through the **Applied Steps** list. Every edit can be undone, **Close & Apply** loads the clean table, and **Transform Data** lets me go back to edit anytime. I also realized that filter dropdown lists in big datasets do not always show every value at first, so I should not rely only on the filter preview to check for dirty characters.
- **Mistake and Fix:** I thought a column was completely clean because the filter dropdown showed no weird symbols. Later, my calculated column had errors because of a `+` symbol hidden further down in the salary column. I fixed this by checking the column values properly and replacing the `+` symbol before creating the new column.

---

## Lesson 03: Data Modeling and Table Relationships
- **What I Learned:** How to connect different tables in the **Model View** using ID columns, set up relationships (**One-to-Many `1:*`** and **Many-to-Many**), and choose the **Cross-Filter Direction** (`Single` or `Both`).
- **What I Realized:** Because of my background in databases and SQL, Power BI relationships felt just like SQL `JOIN`s, except they filter charts automatically. Even when two tables (like `Customer` and `Store`) are not directly linked, they can still filter each other through a central table (`Sales`).
- **Best Practice Applied:** Kept the cross-filter direction on `Single` (from lookup tables to the main sales table) to avoid confusing filter paths.

---

## Lesson 04: DAX (Data Analysis Expressions)
- **What I Learned:** How to create **Measures**, **Calculated Columns**, and `IF` statements in DAX, which use logic very similar to Excel formulas.
- **What I Realized:** Writing complex data cleaning formulas from scratch in DAX is harder and less flexible than fixing the data before importing it. Cleaning and organizing tables in **Excel or SQL first** makes files easier to share with teammates. Inside Power BI, it is better to save **DAX Measures** for calculations (`SUM`, `AVERAGE`, `DIVIDE`, `CALCULATE`) that update when users click slicers.
- **Mistake and Fix:** I got confused about when to use a Calculated Column versus a Measure. I fixed this by keeping row-by-row labels in columns (or cleaning them in Excel/Power Query) and using Measures for totals and charts.

---

## Lesson 05: Drill-Down Hierarchies
- **What I Learned:** How to stack multiple fields into a chart's axis to create an interactive **Drill-Down** view.
- **What I Realized:** Drill-down works like a built-in filter inside a single chart. Clicking a main category breaks the chart down into smaller sub-categories without needing extra charts on the screen.

---

## Lesson 06: Conditional Formatting
- **What I Learned:** How to add color rules (background colors, text colors, and full-column data bars) to **Table** and **Matrix** visuals using `Format visual > Cell elements`.
- **What I Realized:** The rule setup (`If value is greater than / less than...`) works just like Conditional Formatting in Excel. It makes it easy to spot high prices or unusual numbers inside large tables right away.

---

## Lesson 07: Grouping Data with Bins and Lists
- **What I Learned:** How to group number fields (like *Age* or *Salary*) into **Bins** (by setting a **Bin Size** like `10` for `1 to 9`, `10 to 19`, `20 to 29`, or choosing the **Number of Bins**), group dates by Day, Month, or Year, and manually group text categories using **Lists**.
- **What I Realized:** In Excel, grouping numbers into ranges usually takes long nested `IF` formulas. Power BI's **Bins and Lists** tool groups data automatically in seconds and keeps charts simple and clean.

---

## Lesson 08: Visualizations and Dashboard Design
- **What I Learned:** How to combine different chart types (KPI cards, 100% stacked column charts, scatter plots, line charts, and donut charts) to fit the data being shown.
- **What I Realized:** My past experience making dashboards in **Excel** and **Tableau** carried straight over to Power BI: putting KPI cards at the top for key numbers, line charts for trends over time, stacked bars for parts of a whole, and scatter plots to compare two numbers.
