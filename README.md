# Product Sales Performance Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811) ![DAX](https://img.shields.io/badge/DAX-Measures-0B4A80)

An interactive Power BI report that shows where revenue comes from, who buys, which products perform and where the business risks are.

> **Note:** This personal project uses a synthetic dataset. The figures do not represent a real business.

## Business Questions

- How are sales changing over time?
- Which customers, countries and age groups drive revenue?
- Which products and categories perform best?
- Where is the business exposed to risk?

## Dashboard Preview

### Sales Performance
<img width="613" height="341" alt="Screenshot 2026-12-30 193359" src="https://github.com/user-attachments/assets/713b2f54-a653-4b88-a70c-abfceb9e1ca0" />

### Product Performance
<img width="611" height="341" alt="Screenshot 2026-12-30 193432" src="https://github.com/user-attachments/assets/46bf02fe-2eef-4539-a3b3-55178234e1e8" />

### Business Glossary
<img width="604" height="335" alt="Screenshot 2026-12-30 193317" src="https://github.com/user-attachments/assets/9337173c-c108-46a0-860f-920ce327234f" />

## Headline Metrics

| Total Sales | Total Orders | Active Customers | Avg Order Value | Repeat Customers | Est. Margin |
|---|---|---|---|---|---|
| €29.36M | 27,659 | 18.48K | €1.06K | 37.14% | €11.69M (39.81%) |

## Key Insights

- **Growth:** sales rose about 180%, from €5.84M in 2012 to €16.34M in 2013, after an 18% fall from 2011.
- **Markets:** the United States and Australia contribute about 62% of sales.
- **Products:** High-Performer products deliver about 94% of revenue.
- **Margin:** Accessories have a higher estimated margin (62.76%) than Bikes (39.23%), on much smaller sales.
- **Customers:** the 30-39 age group leads with €10.4M.

## Risks and Recommendations

| Risk | Recommendation |
|---|---|
| Bikes generate about 96% of revenue | Test bundles of accessories and clothing with bikes |
| Only 37% of customers ordered more than once | Test follow-up offers or a loyalty programme |
| Sales depend heavily on two countries | Explore growth in the UK, Germany, France and Canada |
| About €0.2M of sales has an Unknown country | Fix missing values in the source data |

*Year-based comparisons use full years (2011-2013). 2010 and 2014 are partial.*

## Report Features

- Slicers for Year, Country, Category and Subcategory
- Monthly trend by year and year-over-year comparison
- Top 10 customers by revenue
- Customer, product and age group segmentation
- Product volume vs estimated margin analysis
- Business glossary page

## Data Model

<img width="615" height="366" alt="Screenshot 2026-12-30 200617" src="https://github.com/user-attachments/assets/5fc9d7d4-a176-436c-a353-f8d1491e4e79" />


## Key Metrics

| Metric | Value |
|---|---|
| Total Sales | €29.36M |
| Total Orders | 27,659 |
| Active Customers | 18K |
| Avg Order Value | €1.06K |
| Repeat Customer % | 37% |
| Products Sold | 130 |
| Est. Margin | €11.69M (39.81%) |

## Business Problem

Sales, customer and product data sit in separate tables. This dashboard brings them together to show where revenue comes from, who buys, and where the risks are.

## Key Insights

- Sales grew about 180% from 2012 (€5.84M) to 2013 (€16.34M).
- Bikes generate about 96% of revenue (€28.32M).
- The United States and Australia together contribute about 62% of sales.
- High-Performer products account for about 94% of revenue.
- The 30-39 age group has the highest sales (€10.43M).
- The top 10 customers contribute less than 1% of revenue, so there is little reliance on any single customer.

The year-over-year chart shows full years only (2011-2013). 2010 and 2014 are partial.

## Red Flags and Recommendations

| Red Flag | Recommendation |
|---|---|
| About 96% of revenue depends on Bikes | Bundle accessories with bikes to grow other categories |
| Only 37% of customers are repeat buyers | Test follow-up offers or a loyalty programme |
| Sales fell about 18% from 2011 to 2012 | Investigate the cause by country and product |
| Sales are concentrated in two countries | Explore growth in the UK, Germany, France and Canada |
| The 20-29 age group contributes about 3% | Review whether this group is worth targeting |
| About €0.2M of sales has an Unknown country | Fix the missing values in the source data |

## Features

- Slicers for Year, Country, Category and Subcategory
- Top 10 customers, monthly trend and year-over-year comparison
- Customer, product and age group segmentation
- Product volume vs estimated margin analysis

## Data Model

| Table | Role |
|---|---|
| Sales | Fact table: orders, quantity, price, sales amount |
| Customers | Customer details, age group, segment |
| Products | Category, product line, cost, segment |
| Date | Calendar table (2010-2014) |
| Year | Calendar table covering the order date range |

Products, Customers and Date filter Sales through one-to-many relationships.

## Segmentation Rules

| Segment | Rule |
|---|---|
| Customer: New | Less than 12 months between first and last order |
| Customer: VIP | 12+ months and spend above €5,000 |
| Customer: Regular | 12+ months and spend of €5,000 or less |
| Customer: Unknown | No dated order |
| Product: High-Performer | Revenue above €50,000 |
| Product: Mid-Range | Revenue €10,000 to €50,000 |
| Product: Low-Performer | Revenue below €10,000 |
| Product: Not sold | No revenue |

## DAX

<details>
<summary>Click to view the DAX formulas</summary>

### 1. Calendar Tables
**Date table**

```dax
Date =
ADDCOLUMNS(
    CALENDAR(DATE(2010,1,1), DATE(2014,12,31)),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Month No", MONTH([Date])
)
```

**Year-Month (column)**

```dax
Year-Month = FORMAT('Date'[Date], "MMM yyyy")
```

**Year table**

```dax
Year =
ADDCOLUMNS(
    CALENDAR(MIN(Sales[order_date]), MAX(Sales[order_date])),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Month No", MONTH([Date])
)
```

### 2. Calculated Columns

**Customer Name**

```dax
Customer Name = Customers[first_name] & " " & Customers[last_name]
```

**Age Group**

```dax
Age Group =
SWITCH(
    TRUE(),
    ISBLANK(Customers[Age]), "Unknown",
    Customers[Age] < 20, "Under 20",
    Customers[Age] < 30, "20-29",
    Customers[Age] < 40, "30-39",
    Customers[Age] < 50, "40-49",
    "50 and above"
)
```

**Customer Segment**

```dax
Customer Segment =
VAR FirstOrder = CALCULATE(MIN(Sales[order_date]))
VAR LastOrder = CALCULATE(MAX(Sales[order_date]))
VAR Spend =
    CALCULATE(SUM(Sales[sales_amount]), NOT ISBLANK(Sales[order_date]))
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(FirstOrder), "Unknown",
        DATEDIFF(FirstOrder, LastOrder, MONTH) < 12, "New",
        Spend > 5000, "VIP",
        "Regular"
    )
```

**Product Segment**

```dax
Product Segment =
VAR Revenue =
    CALCULATE(SUM(Sales[sales_amount]), NOT ISBLANK(Sales[order_date]))
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(Revenue), "Not sold",
        Revenue > 50000, "High-Performer",
        Revenue >= 10000, "Mid-Range",
        "Low-Performer"
    )
```

### 3. Base Measures

```dax
Total Sales = SUM(Sales[sales_amount])

Total Orders = DISTINCTCOUNT(Sales[order_number])

Total Quantity = SUM(Sales[quantity])

Active Customers = DISTINCTCOUNT(Sales[customer_key])

Products Sold = DISTINCTCOUNT(Sales[product_key])

Last Sale Date = MAX(Sales[order_date])
```

### 4. Ratios and Margin

```dax
Avg Order Value = DIVIDE([Total Sales], [Total Orders])

Avg Unit Price = DIVIDE([Total Sales], [Total Quantity])

Sales per Customer = DIVIDE([Total Sales], [Active Customers])

Est Cost = SUMX(Sales, Sales[quantity] * RELATED(Products[cost]))

Est Margin = [Total Sales] - [Est Cost]

Est Margin % = DIVIDE([Est Margin], [Total Sales])

Sales Share % =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], ALLSELECTED(Customers), ALLSELECTED(Products))
)
```

### 5. Customer Behaviour

```dax
Repeat Customer % =
VAR RepeatCustomers =
    COUNTROWS(
        FILTER(
            VALUES(Sales[customer_key]),
            CALCULATE(DISTINCTCOUNT(Sales[order_number])) > 1
        )
    )
RETURN
    DIVIDE(RepeatCustomers, [Active Customers])

Months Since Last Order =
VAR AsOf = CALCULATE(MAX(Sales[order_date]), REMOVEFILTERS())
VAR LastOrder = MAX(Sales[order_date])
RETURN
    IF(NOT ISBLANK(LastOrder), DATEDIFF(LastOrder, AsOf, MONTH))
```

### 6. Time Intelligence

```dax
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))

Sales YoY % =
IF(
    SELECTEDVALUE('Date'[Year]) IN {2012, 2013},
    DIVIDE([Total Sales] - [Sales PY], [Sales PY])
)
```

</details>

## Tools

Power BI Desktop, DAX

## Author

**Ganesh Ichchhe** | [LinkedIn](https://www.linkedin.com/in/ganesh-ichchhe)
