# E-Commerce Analytics Dashboard

SQL + Power BI + DAX project

## About the project

I built this project to practice the full analytics workflow: store data in a SQL database, analyse it with queries, then build an interactive Power BI dashboard on top of it.

I used a sample e-commerce dataset with four tables (customers, orders, products and sales). It is not a real business. The data covers January 1 to September 30, 2021. The source data runs a little into October, but I left October out because it is an incomplete month and would make the monthly comparison unfair.

How it flows:

```text
Sample dataset -> MySQL (4 tables, 13 queries, 4 views) -> Power BI -> Star schema model -> DAX measures -> 3 page dashboard
```

## What I found

- Total revenue is 379.90K from 360 orders. Average order value is about 1.06K.
- 217 customers placed orders.
- Revenue peaked in March (about 59K), dropped to its lowest in May (about 31K), recovered by July, then fell again in August and September. September was down 19.2% from August.
- Revenue is split almost evenly across categories: Jackets 134.9K, Shirts 124.5K and Trousers 120.5K.
- No single product or customer dominates. The best product (Bomber jacket) is about 3.6% of revenue and the best customer is about 2%.
- Most customers are medium spenders: 125 medium, 65 low and 27 high.
- Customers are fairly balanced by gender, and the 50-59 age group is the biggest.

I could not find a reason for the drop in August and September in this data. The next step would be to break it down by category and state.

## Tools

- MySQL for the tables, queries and views
- Power BI for the data model and dashboard
- DAX for measures and calculated columns

## Database

Four tables:

```text
Customers -> Orders -> Sales <- Products
```

- Customers: customer_id, customer_name, gender, age, home_address, zip_code, city, state, country
- Orders: order_id, customer_id, payment, order_date, delivery_date
- Products: product_id, product_type, product_name, size, colour, price, quantity, description
- Sales: sales_id, order_id, product_id, price_per_unit, quantity, total_price

Revenue is always `Sales.total_price`. I did not use `Orders.payment` because it does not match the sales amounts.

## SQL

13 queries covering joins, a CTE for customer segments, and window functions:

- `RANK()` for customer spending rank
- `DENSE_RANK()` for product ranking inside each category
- `ROW_NUMBER()` with `PARTITION BY` for the top customer in each state
- `LAG()` for previous month revenue
- `SUM() OVER()` for running revenue

I also made four views: `vw_monthly_sales`, `vw_customer_summary`, `vw_product_summary` and `vw_kpi_summary`. I used them to build some of the queries and to check the dashboard numbers.

## Power BI model

I loaded the raw tables (not the SQL views) and built a star schema. Sales is the fact table. Customers, Products, Orders and a date table are the dimensions. All relationships are one-to-many with a single filter direction.

The date table is made in DAX:

```DAX
DateTable = CALENDAR(MIN(Orders[order_date]), MAX(Orders[order_date]))
```

It is connected to `Orders[order_date]`.

I did not load the SQL views because they are already summed up, so they can't be filtered by date or product, and loading them next to the raw tables could double count. I kept them for checking numbers instead.

## Main DAX measures

```DAX
Total Revenue = SUM(Sales[total_price])

Total Orders = DISTINCTCOUNT(Sales[order_id])

Active Customers = DISTINCTCOUNT(Orders[customer_id])

Average Order Value = DIVIDE([Total Revenue], [Total Orders])

Running Revenue =
CALCULATE(
    [Total Revenue],
    FILTER(ALLSELECTED(DateTable), DateTable[Date] <= MAX(DateTable[Date]))
)

Previous Month Revenue =
CALCULATE([Total Revenue], DATEADD(DateTable[Date], -1, MONTH))

MoM Growth % =
DIVIDE([Total Revenue] - [Previous Month Revenue], [Previous Month Revenue])

MoM Growth % (Latest) =
VAR LastOrder  = MAX(Orders[order_date])
VAR MonthStart = DATE(YEAR(LastOrder), MONTH(LastOrder), 1)
VAR CurRev =
    CALCULATE([Total Revenue], ALL(DateTable),
        Orders[order_date] >= MonthStart, Orders[order_date] <= LastOrder)
VAR PrevRev =
    CALCULATE([Total Revenue], ALL(DateTable),
        Orders[order_date] >= EDATE(MonthStart, -1),
        Orders[order_date] <= EOMONTH(MonthStart, -1))
RETURN DIVIDE(CurRev - PrevRev, PrevRev)

Product Rank =
RANKX(ALL(Products[product_name]), [Total Revenue], , DESC, Dense)
```

Product Rank ranks products inside each category, so rank 1 shows up once per category.

Calculated columns:

```DAX
Customer Spending Category =
VAR CustomerRevenue = CALCULATE([Total Revenue])
RETURN
    SWITCH(
        TRUE(),
        CustomerRevenue > 3000, "High Spender",
        CustomerRevenue >= 1000, "Medium Spender",
        "Low Spender"
    )

Product Label = Products[product_name] & " (" & Products[product_type] & ")"

Age Band =
SWITCH(TRUE(),
    customers[age] < 30, "20-29",
    customers[age] < 40, "30-39",
    customers[age] < 50, "40-49",
    customers[age] < 60, "50-59",
    customers[age] < 70, "60-69",
    "70-80")
```

The spending category is a calculated column because a measure can't be used as a chart legend. A side effect is that the segment chart does not change with the month slicer.

## SQL and DAX side by side

| What | SQL | DAX |
|---|---|---|
| Running revenue | `SUM() OVER()` | Running Revenue |
| Month over month | `LAG()` | Previous Month Revenue, MoM Growth % |
| Product ranking | `DENSE_RANK()` | Product Rank |
| Customer segments | `CASE` + `RANK()` | Customer Spending Category |
| Top customer per state | `ROW_NUMBER()` + `PARTITION BY` | Table visual |

## Checking the numbers and fixes

I compared the SQL results with the dashboard (revenue, orders, monthly totals, categories, top customers, rankings and segments). Things I found and fixed:

- The MoM card showed +8.1% while revenue was falling. With no month selected, the measure compared the whole period with a shifted copy of itself. I wrote `MoM Growth % (Latest)`, which compares the latest month with the month before. It now shows -19.2%.
- The same product name (like Denim) exists under two product types, so charts merged them into one big bar. I added `Product Label` (name plus type) to fix this.
- My first KPI view and top customers query used `Orders.payment`. I rebuilt them on `Sales.total_price`.
- The products table has one row per size and colour, so my first ranking was ranking variants. I grouped by product name and type.
- The inactive customers query used today's date, so every 2021 customer looked inactive. It now uses the last order date in the data.
- The spending segment counts did not match SQL because the column had been calculated while October was still loaded. After removing October and refreshing, they matched.
- Removed a table total that only added up the rows shown, and grouped single ages into age bands so the age chart is readable.

Two small differences between SQL and the dashboard are expected. The dashboard shows 217 customers and SQL shows 215, and low spenders are 65 vs 63. This happens because 4 orders have no sales lines, and the dashboard counts customers from the Orders table.

## Dashboard pages

**1. Executive Summary**
- KPI cards: Total Revenue, Total Orders, Average Order Value, Active Customers, latest MoM Growth %
- Revenue and running revenue by month
- MoM growth by month
- Revenue by product type and by state
- Month slicer

**2. Customer Analytics**
- Top 10 customers
- Spending segments
- Age distribution
- Gender split
- Top customer by state

**3. Product Analytics**
- Top 10 products
- Product ranking inside each category
- Quantity vs revenue
- Revenue by category

## Dashboard preview

![Executive Summary](img/Executive_Summary.png)

![Customer Analytics](img/Customer_Analytics.png)

![Product Analytics](img/Product_Analytics.png)

## Project files

```text
E-Commerce-Analytics-Dashboard
├── SQL
│   └── ecommerce_analysis.sql
├── PowerBI
│   └── E-Commerce_Analytics_Dashboard.pbix
├── img
│   ├── Executive_Summary.png
│   ├── Customer_Analytics.png
│   └── Product_Analytics.png
└── README.md
```

## Limitations

- It is a sample dataset with only nine months of data, so month-to-month changes are noisy.
- There is no cost or profit data, so everything is about revenue, not profit.
- There is no marketing data, so I can't say why sales went up or down in any month.
- The IDs in the customers, orders and sales tables are not continuous, so the data looks like a subset of a bigger dataset. The results describe this dataset only.

## Next steps (not built yet)

- Customer drillthrough page
- RFM customer segmentation
- Field parameters to switch metrics
- Publishing to Power BI Service
