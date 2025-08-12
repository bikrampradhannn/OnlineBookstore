# OnlineBookstore
PostgreSQL-based Online Bookstore database with tables, CSV data import, and SQL queries for inventory, customer, and sales analysis.

 📚 Online Bookstore (PostgreSQL Project) 
-------------------------------------------
📖 Overview :
---------------
- This Online Bookstore project is built using PostgreSQL.  
- It simulates a real-world online bookstore database, including Books, Customers, and Orders tables.  
- The project demonstrates database creation, data import, and various SQL queries — from basic retrieval to advanced aggregations.


 Features :
-------------

- Database Creation with proper constraints and relationships
- Data Import from CSV files into PostgreSQL tables
- Basic SQL Queries (SELECT, WHERE, ORDER BY, LIMIT, DISTINCT)
- Aggregate Functions (SUM, AVG, COUNT)
- Joins (INNER JOIN, LEFT JOIN)
- Advanced Queries (GROUP BY, HAVING, subqueries, and analytical results)


 Database Schema :
-----------------

1.Books
-------------------------------------------------------------------
| Column         | Type            | Description                  |
|----------------|-----------------|------------------------------|
| book_id        | SERIAL (PK)     | Unique book ID               |
| title          | VARCHAR(100)    | Book title                   |
| author         | VARCHAR(100)    | Author name                  |
| genre          | VARCHAR(50)     | Book genre                   |
| published_year | INT             | Year of publication          |
| price          | NUMERIC(10,2)   | Book price                   |
| stock          | INT             | Available stock quantity     |
-------------------------------------------------------------------
 2.Customers
------------------------------------------------------------------
| Column       | Type            | Description                   |
|--------------|-----------------|-------------------------------|
| customer_id  | SERIAL (PK)     | Unique customer ID            |
| name         | VARCHAR(100)    | Customer name                 |
| email        | VARCHAR(100)    | Customer email                |
| phone        | VARCHAR(15)     | Contact number                |
| city         | VARCHAR(50)     | City name                     |
| country      | VARCHAR(150)    | Country name                  |
-------------------------------------------------------------------

 3. Orders
-------------------------------------------------------------------
| Column        | Type            | Description                   |
|---------------|-----------------|-------------------------------|
| order_id      | SERIAL (PK)     | Unique order ID               |
| customer_id   | INT (FK)        | References Customers table    |
| book_id       | INT (FK)        | References Books table        |
| order_date    | DATE            | Date of order                 |
| quantity      | INT             | Books ordered quantity        |
| total_amount  | NUMERIC(10,2)   | Total cost of order           |
-------------------------------------------------------------------
