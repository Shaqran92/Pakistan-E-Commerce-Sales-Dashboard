# PakMart: Pakistan E-Commerce Sales Analytics Dashboard

A 4-page Power BI dashboard that analyses Pakistan e-commerce sales: revenue, products, orders, payments and customers. Built to answer the questions an online store manager asks every week.

![Executive Dashboard](screenshots/01_executive_dashboard.png)

## Business questions it answers
- How much are we selling, and how is the sales trend changing over time?
- Which product categories and products sell best and worst?
- How many orders are cancelled or returned, and is the rate rising?
- Which payment methods bring in the most sales?
- How many customers are new and how many come back?

## Dashboard pages
| Page | What it shows |
|---|---|
| **Executive Dashboard** | Total Sales, Total Orders, Total Customers, Avg. Order Value, Cancellation Rate; sales trend over time; sales by category, payment method and BI status |
| **Product Analysis** | Total Sales, Total Quantity, Total Products, Canceled and Returned Orders; top 10 and bottom 10 products by sales; sales by category; price vs total sales by category |
| **Order & Payment Analysis** | Total, Complete, Received, Canceled and Returned Orders; sales by order status; cancellation rate, refund rate and total orders over time; sales by item category and payment method |
| **Customer Analysis** | Total, New, Old and Returning Customers; Avg. Customer Value; top 10 customers by sales; new vs old customers; customers by product category; customer orders over time |

**Filters (slicers):** Year, Category Name, Order Status, Payment Method.

## Key insights
> Replace with your real findings before publishing.
- [Insight 1, e.g. "[Category] accounts for [X%] of total sales."]
- [Insight 2, e.g. "Cancellation rate is highest for [payment method] at [X%]."]
- [Insight 3, e.g. "[X%] of customers are returning customers."]

## Tools and skills
- **Power BI Desktop**: data model, report design, slicers, drill-down visuals
- **DAX**: measures such as Total Sales, Avg. Order Value, Cancellation Rate, Refund Rate, New vs Returning Customers
- **Power Query**: data cleaning and transformation
- [Add SQL, Python or Excel only if you used them]

## Dataset
- Source: [name and link of the dataset]
- Size: [N rows, date range]
- Note: this is a public/practice dataset. "PakMart" is the project's brand name, not a real company's data. [Edit to match the truth.]

## Data preparation
1. [e.g. Removed duplicates and null values]
2. [e.g. Standardised category names and order statuses]
3. [e.g. Built a date table for time-based measures]

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `Pakistan_E-Commerce_Sales_Analytics_Dashboard.pbix` from this repository.
3. Open it in Power BI Desktop and use the slicers to explore.

## Repository structure
```
├── Pakistan_E-Commerce_Sales_Analytics_Dashboard.pbix
├── Pakistan_E-Commerce_Sales_Analytics_Dashboard.pdf
├── screenshots/
│   ├── 01_executive_dashboard.png
│   ├── 02_product_analysis.png
│   ├── 03_order_payment_analysis.png
│   └── 04_customer_analysis.png
└── README.md
```

## Possible next steps
- Publish to Power BI Service for a live link
- Add profit margin and delivery-time analysis
- Forecast monthly sales

## Author
**Shaqran Hussain** | Software Engineering student, MUET | Python and data analyst
[LinkedIn](https://www.linkedin.com/in/shaqranhussain01/) · [Portfolio](https://shaqranhussain.dev)
