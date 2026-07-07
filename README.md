E-Commerce Sales Analysis (SQL & Power BI)
An end-to-end sales analytics project designed to model a transactional e-commerce database using MySQL, populate it with synthetic sales data, and build an interactive Power BI Dashboard to visualize business performance.

📊 Project Architecture
The project follows a standard BI architecture connecting a local relational transactional database (OLTP) directly to Power BI (Import mode) for visual analysis:

[MySQL Local Database] ---> (MySQL Connector/NET) ---> [Power BI Desktop] ---> [Power BI Service Cloud]
🗄️ Database Design & Schema
The database (sql_project) models a standard retail/e-commerce system with 5 core tables:

customers: Store customer profile details (ID, name, email, city).
products: Product catalog (SKU, name, category, unit price).
orders: Transaction header tracking order date and order status.
order_items: Transaction line items tracking quantity, unit price, and product details.
payments: Payment transaction record tracking amount, time, and payment method.
Entity Relationship Diagram (ERD)
The tables are organized in a standard Star Schema to optimize Power BI reporting:

customers (customer_id) 
→
→ orders (customer_id) (1-to-many)
orders (order_id) 
→
→ order_items (order_id) (1-to-many)
orders (order_id) 
→
→ payments (order_id) (1-to-1)
products (product_id) 
→
→ order_items (product_id) (1-to-many)
📈 Power BI Dashboard Visuals
The dashboard provides a high-level view of key retail metrics:

Product Performance (Bar Chart): Summarizes sales revenue (quantity * unit_price) by individual products (e.g., Bluetooth Speakers, Earbuds, Laptop Sleeves).
Customer Spend Analysis (Horizontal Bar Chart): Ranks customers by their total purchases to identify high-value buyers.
Payment Methods (Pie Chart): Analyzes the distribution of transactions across payment options (UPI, Card, Cash).
🛠️ How to Replicate This Project
Prerequisites
MySQL Server (v8.0+)
MySQL Workbench
Power BI Desktop
MySQL Connector/NET (Required for Power BI to speak to MySQL)
Step 1: Initialize the Database
Open MySQL Workbench.
Open and run the sql_project.sql script to create the database schema, set foreign key relationships, and insert the sample data.
Step 2: Connect Power BI
Open Power BI Desktop.
Choose Get Data > MySQL database.
Set Server to 127.0.0.1 (or localhost) and Database to sql_project.
In the credentials page, choose Database authentication (not Windows).
Enter username root and your password.
Select all 5 tables (customers, order_items, orders, payments, products) and click Load.
Step 3: Publish to Power BI Service
Save your .pbix file.
Click Publish on the Home ribbon to upload the report to your Power BI workspace.
