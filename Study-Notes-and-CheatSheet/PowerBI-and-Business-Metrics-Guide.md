# 📘 Power BI and Business Metrics Reference Guide

A simple summary of data cleaning workflows, essential DAX formulas, and the three core business metrics to remember: **Revenue**, **Profit**, and **Margin**.

---

## 1. Where Should You Clean Data? (Excel / SQL vs. Power Query vs. DAX)

Clean your data as early as possible before building charts.

| Tool | Best Used For | Why? |
| :--- | :--- | :--- |
| **SQL** | Filtering large tables, joining data, and fixing columns before loading | Fast performance and keeps one clean source for everyone |
| **Excel** | Quick fixes and sharing clean `.xlsx` files with teammates | Easy to share and edit when teammates do not use Power BI |
| **Power Query** | Repeating cleanup steps (removing totals, fixing headers, splitting columns) | Runs your cleanup steps automatically every time you click **Refresh** |
| **DAX (Measures)** | Totals, averages, and percentages that change when users click filters | Updates numbers on the fly based on dashboard slicers |

---

## 2. Core Business Metrics: Revenue, Profit, and Margin

These three numbers are the foundation of almost every business dashboard:

### 💰 1. Revenue (Total Sales)
* **What it is:** All the money earned from selling products before subtracting any costs.
* **Formula:** `Revenue = Price * Quantity Sold`
* **Example:** If you sell 10 shirts at $20 each, your **Revenue** is **$200**.

### 📈 2. Profit (Money Left Over)
* **What it is:** The actual money you keep after subtracting the cost of the products or expenses from your Revenue.
* **Formula:** `Profit = Revenue - Cost`
* **Example:** If your Revenue is **$200** and the shirts cost you **$120** to buy, your **Profit** is **$80**.

### 📊 3. Margin (Profit Percentage)
* **What it is:** The percentage of your Revenue that turns into Profit. This helps you compare which products or stores make the best return, even if their total sales are different sizes.
* **Formula:** `Margin % = (Profit / Revenue) * 100`
* **Example:** With **$80 Profit** out of **$200 Revenue**, your **Margin** is **40%** (`80 / 200 = 0.40`).

---

## 3. Essential DAX Formulas to Remember

Always use `DIVIDE()` instead of `/` in DAX so your charts do not show errors if a number is divided by zero:

```dax
// 1. Basic Totals and Averages
Total Revenue = SUM(Sales[Revenue])
Average Price = AVERAGE(Sales[Price])
Total Orders = COUNTROWS(Sales)

// 2. Profit and Margin
Total Profit = [Total Revenue] - SUM(Sales[Cost])
Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

// 3. Filtering a Specific Store with CALCULATE
Walmart Revenue = CALCULATE([Total Revenue], Sales[Store] = "Walmart")

// 4. Grouping with IF (Calculated Column)
Price Level = IF(Sales[Price] > 50, "High", "Normal")
