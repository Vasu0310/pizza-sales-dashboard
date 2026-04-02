# pizza-sales-dashboard
data analytics project showcasing trends of pizza sales using sql server and excel.
# 🍕 Pizza Sales Analysis (SQL Server + Excel Dashboard)

## 📌 Project Overview
This project focuses on analyzing **pizza sales data using SQL Server and Excel** to uncover business insights, track KPIs, and support data-driven decision-making.

The analysis includes:
- Sales performance metrics  
- Order trends (daily & hourly)  
- Product-level insights  
- Revenue distribution  

The results are further visualized using **Excel dashboards** for easy interpretation.

---

## 📂 Dataset Description

The dataset contains transactional sales data with the following fields:

- Order ID & Order Date/Time  
- Pizza Name & Category  
- Pizza Size  
- Quantity Sold  
- Total Price  

---

## 🛠️ Tools & Technologies

- **SQL Server** (Data querying & analysis)  
- **Microsoft Excel** (Dashboard & visualization)  
- Pivot Tables & Charts  
- Data Cleaning & Aggregation  

---

## 📊 Key Performance Indicators (KPIs)

The following KPIs were calculated using SQL:

- 💰 **Total Revenue**  
- 🧾 **Total Orders**  
- 🍕 **Total Pizzas Sold**  
- 📈 **Average Order Value**  
- 📊 **Average Pizzas per Order**  

Example SQL:
```sql
SELECT SUM(total_price) AS Total_Revenue FROM pizza_sales;
