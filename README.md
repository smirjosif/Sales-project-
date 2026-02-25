#   sales project Analysis SQL Project

## Project Overview

**Project Title**:   sales project project Analysis  
**Level**: Beginner  
**Database**: ` sales project db`

This project is designed to demonstrate SQL skills and techniques typically used by data analysts to explore, clean, and analyze  sales project data. The project involves setting up a    sales project database, performing exploratory data analysis (EDA), and answering specific business questions through SQL queries. This project is ideal for those who are starting their journey in data analysis and want to build a solid foundation in SQL.

## Objectives

1. **Set up a    sales project database**: Create and populate a    sales project database with the provided  sales project data.
2. **Data Cleaning**: Identify and remove any records with missing or null values.
3. **Exploratory Data Analysis (EDA)**: Perform basic exploratory data analysis to understand the dataset.
4. **Business Analysis**: Use SQL to answer specific business questions and derive insights from the  sales project data.

## Project Structure

### 1. Database Setup

- **Database Creation**: The project starts by creating a database named `p1   db`.
- **Table Creation**: A table named `   sales project` is created to store the  sales project data. The table structure includes columns for transaction ID, sale date, sale time, customer ID, gender, age, product category, quantity sold, price per unit, cost of goods sold (COGS), and total sale amount.

```sql
CREATE DATABASE  sales project  db;

CREATE TABLE    sales project
(
    transactions id INT PRIMARY KEY,
    sale date DATE,	
    sale time TIME,
    customer id INT,	
    gender VARCHAR(10),
    age INT,
    category VARCHAR(35),
    quantity INT,
    price per unit FLOAT,	
    cogs FLOAT,
    total sale FLOAT
);
```

### 2. Data Exploration & Cleaning

- **Record Count**: Determine the total number of records in the dataset.
- **Customer Count**: Find out how many unique customers are in the dataset.
- **Category Count**: Identify all unique product categories in the dataset.
- **Null Value Check**: Check for any null values in the dataset and delete records with missing data.

```sql
SELECT COUNT(*) FROM    sales project;
SELECT COUNT(DISTINCT customer id) FROM    sales project;
SELECT DISTINCT category FROM    sales project;

SELECT * FROM    sales project
WHERE 
    sale date IS NULL OR sale time IS NULL OR customer id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price per unit IS NULL OR cogs IS NULL;

DELETE FROM    sales project
WHERE 
    sale date IS NULL OR sale time IS NULL OR customer id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price per unit IS NULL OR cogs IS NULL;
```

### 3. Data Analysis & Findings

The following SQL queries were developed to answer specific business questions:

1. **Write a SQL query to retrieve all columns for  sales project made on '2022-11-05**:
```sql
SELECT *
FROM    sales project
WHERE sale date = '2022-11-05';
```

2. **Write a SQL query to retrieve all transactions where the category is 'Clothing' and the quantity sold is more than 4 in the month of Nov-2022**:
```sql
SELECT 
  *
FROM    sales project
WHERE 
    category = 'Clothing'
    AND 
    TO CHAR(sale date, 'YYYY-MM') = '2022-11'
    AND
    quantity >= 4
```

3. **Write a SQL query to calculate the total  sales project (total sale) for each category.**:
```sql
SELECT 
    category,
    SUM(total sale) as net sale,
    COUNT(*) as total orders
FROM    sales project
GROUP BY 1
```

4. **Write a SQL query to find the average age of customers who purchased items from the 'Beauty' category.**:
```sql
SELECT
    ROUND(AVG(age), 2) as avg age
FROM    sales project
WHERE category = 'Beauty'
```

5. **Write a SQL query to find all transactions where the total sale is greater than 1000.**:
```sql
SELECT * FROM    sales project
WHERE total sale > 1000
```

6. **Write a SQL query to find the total number of transactions (transaction id) made by each gender in each category.**:
```sql
SELECT 
    category,
    gender,
    COUNT(*) as total trans
FROM    sales project
GROUP 
    BY 
    category,
    gender
ORDER BY 1
```

7. **Write a SQL query to calculate the average sale for each month. Find out best selling month in each year**:
```sql
SELECT 
       year,
       month,
    avg sale
FROM 
(    
SELECT 
    EXTRACT(YEAR FROM sale date) as year,
    EXTRACT(MONTH FROM sale date) as month,
    AVG(total sale) as avg sale,
    RANK() OVER(PARTITION BY EXTRACT(YEAR FROM sale date) ORDER BY AVG(total sale) DESC) as rank
FROM    sales project
GROUP BY 1, 2
) as t1
WHERE rank = 1
```

8. **Write a SQL query to find the top 5 customers based on the highest total  sales project **:
```sql
SELECT 
    customer id,
    SUM(total sale) as total  sales project
FROM    sales project
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5
```

9. **Write a SQL query to find the number of unique customers who purchased items from each category.**:
```sql
SELECT 
    category,    
    COUNT(DISTINCT customer id) as cnt unique cs
FROM    sales project
GROUP BY category
```

10. **Write a SQL query to create each shift and number of orders (Example Morning <12, Afternoon Between 12 & 17, Evening >17)**:
```sql
WITH hourly sale
AS
(
SELECT *,
    CASE
        WHEN EXTRACT(HOUR FROM sale time) < 12 THEN 'Morning'
        WHEN EXTRACT(HOUR FROM sale time) BETWEEN 12 AND 17 THEN 'Afternoon'
        ELSE 'Evening'
    END as shift
FROM    sales project
)
SELECT 
    shift,
    COUNT(*) as total orders    
FROM hourly sale
GROUP BY shift
```

## Findings

- **Customer Demographics**: The dataset includes customers from various age groups, with  sales project distributed across different categories such as Clothing and Beauty.
- **High-Value Transactions**: Several transactions had a total sale amount greater than 1000, indicating premium purchases.
- ** sales project Trends**: Monthly analysis shows variations in  sales project, helping identify peak seasons.
- **Customer Insights**: The analysis identifies the top-spending customers and the most popular product categories.

## Reports

- ** sales project Summary**: A detailed report summarizing total  sales project, customer demographics, and category performance.
- **Trend Analysis**: Insights into  sales project trends across different months and shifts.
- **Customer Insights**: Reports on top customers and unique customer counts per category.

## Conclusion

This project serves as a comprehensive introduction to SQL for data analysts, covering database setup, data cleaning, exploratory data analysis, and business-driven SQL queries. The findings from this project can help drive business decisions by understanding  sales project patterns, customer behavior, and product performance.

## How to Use

1. **Clone the Repository**: Clone this project repository from GitHub.
2. **Set Up the Database**: Run the SQL scripts provided in the `database setup.sql` file to create and populate the database.
3. **Run the Queries**: Use the SQL queries provided in the `analysis queries.sql` file to perform your analysis.
4. **Explore and Modify**: Feel free to modify the queries to explore different aspects of the dataset or answer additional business questions.

## Author – Smir Yousif Eisa

This project is part of my portfolio, showcasing the SQL skills essential for data analyst roles. If you have any questions, feedback, or would like to collaborate, feel free to get in touch!


- **LinkedIn**: 
www.linkedin.com/in/smir-yousif-a71a52355

Thank you 

