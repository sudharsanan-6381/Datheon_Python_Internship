
# 📊 Superstore Executive Sales & Profit Dashboard

## 📌 Project Overview
An interactive Executive Sales and Profit Dashboard developed using Microsoft Power BI to analyze business performance and support data-driven decision-making.

## 🎯 Objectives
- Analyze total sales and profit.
- Track key performance indicators.
- Identify profitable product categories.
- Analyze regional performance.
- Monitor monthly sales trends.
- Calculate Year-over-Year sales growth.

## 🛠️ Tools & Technologies
- Microsoft Power BI Desktop
- Power Query
- DAX
- Superstore Dataset
- GitHub

## 📂 Data Model
Star Schema:
- FactOrders
- DimCustomer
- DimProduct
- DimDate
- DimRegion

## 📈 DAX Measures

### Total Sales
```dax
Total Sales = SUM(FactOrders[Sales])
```

### Total Profit
```dax
Total Profit = SUM(FactOrders[Profit])
```

### Total Orders
```dax
Total Orders = DISTINCTCOUNT(FactOrders[Order ID])
```

### Profit Margin %
```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

### YoY Sales Growth %
```dax
YoY Sales Growth % =
VAR PreviousSales =
    CALCULATE(
        [Total Sales],
        SAMEPERIODLASTYEAR(DimDate[Date])
    )
RETURN
    DIVIDE(
        [Total Sales] - PreviousSales,
        PreviousSales,
        0
    )
```

## 📊 Dashboard Features
- Sales KPI Card
- Profit KPI Card
- Orders KPI Card
- Profit Margin KPI Card
- Monthly Sales Line Chart
- Category & Sub-Category Treemap
- Regional Performance Analysis
- Dynamic Date Slicer
- Region Slicer
- Product Profitability Matrix

## 📁 Project Files
- Power BI Dashboard (.pbix)
- Executive Report (.pdf)
- Superstore Dataset (.csv)
- Dashboard Screenshot (.png)

## 🚀 How to Run
1. Download the repository.
2. Open the `.pbix` file using Power BI Desktop.
3. Refresh the dataset if required.
4. Explore the dashboard using interactive slicers.

## 💡 Conclusion
This project demonstrates data cleaning, data transformation, star schema modeling, DAX calculations, KPI development, and interactive business intelligence dashboard creation using Power BI.

## ⭐ Skills Demonstrated
Power BI | DAX | Power Query | Data Modeling | Data Visualization | Business Intelligence
## 📸 Dashboard Preview

![Executive Sales & Profit Dashboard](Screenshot 2026-12-03 225928.png).

