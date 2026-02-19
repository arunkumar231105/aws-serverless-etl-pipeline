# DataFlow Insights  

## End to End Serverless ETL and Analytics Pipeline  

<img width="711" height="326" alt="etl drawio" src="https://github.com/user-attachments/assets/60e5da30-1c21-48af-9e74-c9a6a519f3d0" />


This project demonstrates how to build a cloud based data pipeline on AWS and connect it to Power BI for business intelligence and analytics.

---

## 📌 Overview  

The system processes raw CSV data, stores it in Amazon S3, catalogs metadata using AWS Glue, enables SQL based analytics with Amazon Athena, and visualizes insights in Power BI.

**Architecture Flow:**  

CSV → Python → Amazon S3 → AWS Glue Crawler → Glue Data Catalog → Amazon Athena → Power BI  

---

## 🏗 Architecture Components  

- Raw CSV dataset  
- Python preprocessing  
- Amazon S3 as data lake storage  
- AWS Glue Crawler for schema inference  
- AWS Glue Data Catalog for metadata management  
- Amazon Athena for SQL queries  
- Power BI for interactive dashboards  

---

## 🛠 Tech Stack  

- Python  
- Amazon S3  
- AWS Glue  
- AWS Glue Data Catalog  
- Amazon Athena  
- Power BI  

---

## 🔄 ETL Process  

1. Generated and cleaned CSV dataset using Python  
2. Uploaded dataset to Amazon S3  
3. Configured AWS Glue Crawler to detect schema  
4. Stored metadata in Glue Data Catalog  
5. Queried data using Amazon Athena  
6. Connected Athena output to Power BI  
7. Built interactive dashboard with KPIs and trend analysis  

---

## 📊 Power BI Dashboard  

The dashboard includes:

- Total Sales KPI  
- Total Profit KPI  
- Total Orders Count  
- Sales Trend Over Time  
- Sales by Region  
- Category Performance  
- Top Products Analysis  

---

## 🧠 Sample Athena Query  

```sql
SELECT region, SUM(sales) AS total_sales
FROM orders_combined
GROUP BY region
ORDER BY total_sales DESC;
