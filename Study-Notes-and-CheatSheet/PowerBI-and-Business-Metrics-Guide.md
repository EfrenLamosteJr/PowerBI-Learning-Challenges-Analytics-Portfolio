# 📘 Power BI & Business Metrics Reference Guide

A concise summary of technical workflows, data preparation best practices, DAX essentials, and core business/financial metrics for data analysis.

---

## 1. Where Should You Clean Data? (Excel / SQL vs. Power Query vs. DAX)

A common question in analytics workflows is where to fix messy data. Follow **Roche's Maxim**: *"Data should be transformed as far upstream as possible, and as far downstream as necessary."*

| Layer | Best Used For | Why? |
| :--- | :--- | :--- |
| **SQL / Source Database** | Filtering millions of rows, joining core tables, standardizing schema before import | Fastest performance; single source of truth for teams |
| **Excel (Pre-Cleaning)** | Quick ad-hoc fixes, sharing clean portable `.xlsx` files with teammates | Easy collaboration when non-BI users need the raw table |
| **Power Query (Power BI)** | Repeatable cleaning steps (removing Pivot totals, promoting headers, splitting columns, unpivoting) | Automates cleanup every time you click **Refresh** |
| **DAX (Measures)** | Dynamic ratios, KPIs, YTD totals, and slicer-responsive calculations | Recalculates on the fly based on user filters |

---

## 2. Core Business & Financial Metrics (KPI Cheat Sheet)

Understanding standard business performance formulas is essential for building executive dashboards and answering interview case studies:

### 💰 Revenue & Sales
* **Gross Revenue (Total Sales):** Total money generated before any deductions.
  $$\text{Gross Revenue} = \text{Unit Price} \times \text{Quantity Sold}$$
* **Net Revenue:** Revenue after subtracting returns, discounts, and allowances.
  $$\text{Net Revenue} = \text{Gross Revenue} - (\text{Returns} + \text{Discounts})$$
* **Average Order Value (AOV):** Average spend per transaction.
  $$\text{AOV} = \frac{\text{Total Revenue}}{\text{Total Number of Orders}}$$

### 📈 Costs & Profitability
* **COGS (Cost of Goods Sold):** Direct costs tied to producing or purchasing the items sold.
* **Gross Profit:** Profit remaining after subtracting direct product costs.
  $$\text{Gross Profit} = \text{Net Revenue} - \text{COGS}$$
* **Operating Expenses (OpEx):** Overhead costs (rent, salaries, utilities, marketing).
* **Net Profit (Bottom Line):** Actual profit after **all** expenses and taxes are deducted.
  $$\text{Net Profit} = \text{Gross Profit} - \text{Operating Expenses} - \text{Taxes}$$

### 📊 Margin Percentages (Crucial for Comparing Products/Stores)
* **Gross Profit Margin (%):** Measures production/pricing efficiency.
  $$\text{Gross Margin \%} = \left( \frac{\text{Gross Profit}}{\text{Net Revenue}} \right) \times 100$$
* **Net Profit Margin (%):** Measures overall business profitability per dollar of sales.
  $$\text{Net Margin \%} = \left( \frac{\text{Net Profit}}{\text{Net Revenue}} \right) \times 100$$
* **Markup (%) vs. Margin (%):**
  * **Margin** divides profit by **Selling Price** ($\frac{\text{Profit}}{\text{Price}}$).
  * **Markup** divides profit by **Cost** ($\frac{\text{Profit}}{\text{Cost}}$).

### 🔄 Growth & Customer Metrics
* **Month-over-Month (MoM) Growth (%):**
  $$\text{MoM Growth \%} = \left( \frac{\text{Current Month} - \text{Previous Month}}{\text{Previous Month}} \right) \times 100$$
* **Customer Acquisition Cost (CAC):** Total sales/marketing spend divided by new customers acquired.
* **Customer Lifetime Value (CLV / LTV):** Average purchase value $\times$ purchase frequency $\times$ average customer lifespan.

---

## 3. Essential DAX Patterns to Remember

Always use `DIVIDE()` instead of `/` in DAX to prevent `Infinity` or `NaN` errors when a denominator is zero:

```dax
// 1. Basic Aggregations
Total Revenue = SUM(Sales[Revenue])
Average Price = AVERAGE(Sales[Price])
Total Orders = COUNTROWS(Sales)

// 2. Profit & Safe Margin Division
Gross Profit = [Total Revenue] - SUM(Sales[COGS])
Gross Margin % = DIVIDE([Gross Profit], [Total Revenue], 0)

// 3. Filtering with CALCULATE
Walmart Spend = CALCULATE([Total Revenue], Sales[Store] = "Walmart")

// 4. Conditional Categorization (Calculated Column)
Price Tier = IF(Sales[Price] > 50, "High", "Standard")
