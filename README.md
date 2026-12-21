# Business Growth & Profit Insights (Power BI)

A Power BI module-end project covering data cleaning, DAX calculations and data visualization on a customer order dataset.

## Objective
Clean a raw sales dataset and analyse order distribution, popular products and profit trends.

## Dataset
`SalesData_1000Rows_WithIssues_copy.csv` has 1,020 raw rows and 11 columns: OrderID, OrderDate, CustomerName, Region, Product, Category, Quantity, UnitPrice, Sales, Cost and Profit. The raw data had missing values and duplicate rows.

## Tools Used
- Power BI Desktop
- Power Query Editor
- DAX

## Step 1: Data Cleaning (Power Query)
- Imported the CSV file and promoted headers
- Handled missing values using Replace Values and row filtering (missing text values labelled `Unknown`)
- Removed duplicate rows
- Converted `OrderDate` to the Date data type for a consistent format
- Loaded the cleaned data (1,000 rows) into the model

![Power Query cleaning steps](images/power-query.png)

## Step 2: DAX Calculations

### Calculated Table
```DAX
EastRegionOrders = FILTER('Sales Data', 'Sales Data'[Region] = "East")
```

### Calculated Column
```DAX
ProfitCostDifference = 'Sales Data'[Profit] - 'Sales Data'[Cost]
```

### Measures
```DAX
TotalProfit = SUM('Sales Data'[Profit])
Total Sale = SUM('Sales Data'[Sales])
```

![DAX calculations](images/dax.png)

## Step 3: Data Visualization

| Visual | Description |
|---|---|
| KPI Card 1 | Total Profit: 5.15M |
| KPI Card 2 | Total Sales: 94.46M |
| Pie Chart | Order distribution by region |
| Column Chart | Top 5 products by number of orders |
| Line Chart | Profit trend over time |

![Dashboard](images/dashboard.png)

## Key Insights
- **East** has the most orders (262, 26.2%), followed by South (255, 25.5%), West (230, 23.0%) and North (229, 22.9%). 24 orders (2.4%) have an unknown region.
- **Monitor** is the most frequently ordered product, followed by Laptop, Bookshelf, Cabinet and Headphones.
- Yearly profit fluctuates considerably, with no clear upward or downward trend. The sharp drop in the final year may reflect incomplete data.

## Author
**Soumya V George**
