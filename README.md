# Company Finance Dashboard | Power BI

## Project Overview

This project presents a Company Financial Performance Dashboard developed using Microsoft Power BI.

The dashboard helps analyze the financial performance of ABC Technologies Pvt. Ltd. for the period January to December 2026.

It provides insights into company revenue, expenses, net profit, profit margin, department-wise expenses, and expense categories.

## Dashboard Preview

![Finance Dashboard](dashboard.png)

## Business Objectives

The main objectives of this project are:

- Analyze total company revenue.
- Monitor total business expenses.
- Calculate net profit and profit margin.
- Compare monthly revenue and expenses.
- Track monthly net profit trends.
- Identify departments with the highest expenses.
- Analyze expenses by category.

## Tools & Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- DAX (Data Analysis Expressions)
- Data Visualization

## Dataset Information

The project uses an Excel dataset containing 132 financial transactions.

**Dataset columns:**

| Column | Description |
|---|---|
| Date | Transaction date |
| Department | Company department |
| Category | Revenue or expense category |
| Type | Revenue or Expense |
| Amount | Transaction amount in INR |

**Period:** January – December 2026

## Key Performance Indicators (KPIs)

1. Total Revenue
2. Total Expenses
3. Net Profit
4. Profit Margin

## DAX Measures

### Total Revenue

```dax
Total Revenue =
CALCULATE(
    SUM(FinanceData[Amount]),
    FinanceData[Type] = "Revenue"
)
```

### Total Expenses

```dax
Total Expenses =
CALCULATE(
    SUM(FinanceData[Amount]),
    FinanceData[Type] = "Expense"
)
```

### Net Profit

```dax
Net Profit =
[Total Revenue] - [Total Expenses]
```

### Profit Margin

```dax
Profit Margin =
DIVIDE(
    [Net Profit],
    [Total Revenue],
    0
)
```

Format Profit Margin as Percentage in Power BI.

## Dashboard Visualizations

- KPI Cards – Revenue, Expenses, Net Profit and Profit Margin.
- Clustered Column Chart – Monthly Revenue vs Expenses.
- Line Chart – Monthly Net Profit Trend.
- Bar Chart – Department-wise Expenses.
- Donut Chart – Expenses by Category.
- Slicers – Month and Department.

## Key Financial Results

| KPI | Result |
|---|---:|
| Total Revenue | ₹1,33,25,000 |
| Total Expenses | ₹53,10,000 |
| Net Profit | ₹80,15,000 |
| Profit Margin | 60.15% |

## Key Learnings

- Data importing and transformation.
- Creating calculated columns using DAX.
- Creating DAX measures.
- Building interactive dashboards.
- Using slicers and filters.
- Financial data analysis and visualization.

## Project Files

- `ABC_Company_Finance.xlsx` – Financial dataset.
- `Finance_Dashboard.pbix` – Power BI dashboard file.
- `dashboard.png` – Dashboard screenshot.

## Conclusion

This project demonstrates how Power BI can be used to analyze company financial data and create interactive financial reports that help management understand business performance and make data-driven decisions.

---

**Project Category:** Data Analytics | Business Intelligence

**Tool:** Microsoft Power BI
