# Olist Ecommerce Analytics

## Project Overview
An end-to-end e-commerce data analytics project using the Brazilian Olist marketplace dataset.

The project aims to analyze sales performance, customer purchasing behavior, product performance, payment preferences, and order delivery operations to identify meaningful business insights.

The analysis was performed using Python, MySQL, and Power BI.

## Tools & Technologies
- **Python:** Data cleaning and exploratory data analysis.
- **Pandas** Data manipulation and preprocessing.
- **MySQL:** Database management and business analysis.
- **Power BI:** Interactive dashboard development and visualization.
- **Jupyter Notebook:** Data exploration and analysis.

## Dataset Overview
The project uses the Olist Brazilian E-Commerce Public Dataset, consisting of multiple interconnected datasets:

- Customers
- Orders
- Order Items
- Payments
- Reviews
- Products
- Sellers
- Geolocation
- Product Category Translation

## Project Workflow

### 1. Data Cleaning & Preparation – Python
- Explored individual datasets and their structures.
- Identified missing values and duplicate records.
- Handled missing product category information.
- Investigated missing order and delivery dates.
- Converted date columns into appropriate datetime formats.
- Prepared datasets for SQL analysis and visualization.

### 2. SQL Analysis – MySQL
Performed business-oriented queries to analyze:
- Total revenue and average order value.
- Top-performing products and categories.
- Customer purchasing patterns.
- Payment method distribution.
- Seller revenue performance.
- Average delivery time.
- Order status distribution.

### 3. Dashboard Development – Power BI

Developed a four-page interactive dashboard:

**Page 1 – Executive Overview**
- Overall revenue and order performance.
- Customer and sales KPIs.
- Order status distribution.

**Page 2 – Product Performance**
- Product category analysis.
- Product sales performance.
- Revenue distribution.

**Page 3 – Customer Insights**
- Customer distribution.
- Purchasing behavior.
- Customer location analysis.

**Page 4 – Order & Delivery Analysis**
- Order delivery performance.
- Freight analysis.
- Delivery trends and order status.

## Key Business Insights

### 1. Overall Business Performance
- Total Orders: 99,441
- Total Revenue: Approximately R$13.59 million.
- Average Order Value: Approximately R$137.75.

### 2. Order Performance
- Delivered Orders: 96,478.
- Analyzed order statuses including delivered, shipped, canceled, unavailable, invoiced, and processing.
- Examined order fulfillment and delivery performance.

### 3. Product Performance
- Analyzed product categories and their contribution to revenue.
- Identified product-level sales patterns.
- Examined category-wise business performance.

### 4. Customer Insights
- Explored customer distribution across Brazilian cities and states.
- Analyzed customer purchasing patterns.
- Investigated customer contribution to overall sales.

### 5. Delivery & Freight Analysis
- Evaluated average delivery time.
- Analyzed freight costs.
- Examined delivery performance and order fulfillment trends.

## Key Learnings
- Working with multiple interconnected datasets.
- Handling large datasets using Pandas.
- Data cleaning and exploratory data analysis.
- Writing SQL queries for business analysis.
- Building interactive dashboards using Power BI.
- Understanding the complete data analytics workflow.
- Converting raw data into meaningful business insights.

## Conclusion
This project demonstrates an end-to-end data analytics workflow, combining Python, MySQL, and Power BI to analyze e-commerce operations and generate insights that can support business decision-making.
