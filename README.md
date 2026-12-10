# Sales & Product Performance Analytics Dashboard

**Tools:** Microsoft Power BI | Power Query (if used) | DAX (if used)

## Project Overview

This project presents an interactive Sales & Product Performance Analytics Dashboard developed using Microsoft Power BI. It provides an overview of sales performance, profitability, customer activity, employee performance and product characteristics through interactive visualizations and detailed reports.

The dashboard is organized into two main report pages: Sales Overview and Product Details.

## Project Objectives

- Monitor key sales and profitability indicators.
- Analyze revenue trends across fiscal years.
- Examine sales performance by employee and geographical location.
- Understand product revenue distribution by size and color.
- Explore customer-level and invoice-level sales information.
- Provide interactive filtering for business analysis.

## Dataset Description

The project uses six datasets:

| Dataset | Description |
|---|---|
| `DimCity` | City and geographical information |
| `DimCustomer` | Customer information |
| `DimDate` | Date and fiscal-year information |
| `DimEmployee` | Employee information |
| `DimStockItem` | Product and stock-item information |
| `FactSale` | Sales transaction records |

The datasets follow a dimensional data structure, with descriptive dimension tables and a sales fact table.

## Dashboard Features

### 1. Sales Overview Dashboard

The main dashboard provides a high-level view of sales performance.

**Key Performance Indicators (KPIs):**
- Total Revenue
- Total Profit
- Quantity Sold
- Total Transactions
- Total Customers

**Visualizations:**
- Revenue by Fiscal Year using a waterfall chart.
- Employee-level performance using a treemap.
- Geographical sales distribution using a map.
- Customer-level sales details in a tabular format.

**Interactive Filters:**
- Fiscal Year
- Buying Group
- Color

![Dashboard Preview](dashboard-1.png)
![Dashboard Preview](dashboard-2.png)

### 2. Product Details Dashboard

This report page focuses on product-level sales analysis.

**Visualizations:**
- Revenue by Product Size.
- Revenue by Product Color.
- Customer and invoice-level transaction details.

**Detailed Information:**
- Customer
- Invoice ID
- Invoice Date
- Product Description
- Quantity
- Profit
- Total Dry Items

**Interactive Filters:**
- Fiscal Year
- Buying Group
- Color

## Data Model

The project uses the following datasets:

- Dimension tables: `DimCity`, `DimCustomer`, `DimDate`, `DimEmployee`, `DimStockItem`
- Fact table: `FactSale`

Add a screenshot of your Power BI model view here to document the actual table relationships.

## Tools & Technologies

- Microsoft Power BI
- Data Modeling
- Interactive Data Visualization
- Sales and Product Performance Analysis

Add Power Query and DAX here if they were used in your implementation.

## Repository Structure

```text
Power-BI-Sales-Analytics/
│
├── Dashboard/
│   └── Sales_Analytics_Dashboard.pbix
│
├── Screenshots/
│   ├── sales_overview.png
│   └── product_details.png
│
├── Dataset/
│   ├── DimCity
│   ├── DimCustomer
│   ├── DimDate
│   ├── DimEmployee
│   ├── DimStockItem
│   └── FactSale
│
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. Explore the Sales Overview and Product Details pages.
4. Use the available slicers to filter and analyze the data.

## Author

**Priyanshu More**

GitHub: https://github.com/priyanshumore99
