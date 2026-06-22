# Data Digger Project

## Project Overview

The Data Digger Project is a relational database management project developed using SQL. The project demonstrates the creation and management of multiple related tables, implementation of CRUD operations, data retrieval, aggregation, sorting, filtering, and relationship management using Primary Keys and Foreign Keys.

---

## Database Tables

### 1. Customers Table

Stores customer information.

**Fields:**
- CustomerID
- Name
- Email
- Address

**Operations Performed:**
- Insert customer records
- Retrieve customer details
- Update customer address
- Delete customer records
- Search customers by name

---

### 2. Orders Table

Stores order information placed by customers.

**Fields:**
- OrderID
- CustomerID
- OrderDate
- TotalAmount

**Operations Performed:**
- Insert order records
- Retrieve orders by customer
- Update order amount
- Delete orders
- Retrieve orders from the last 30 days
- Calculate highest, lowest, and average order amount

---

### 3. Products Table

Stores product information.

**Fields:**
- ProductID
- ProductName
- Price
- Stock

**Operations Performed:**
- Insert product records
- Sort products by price
- Update product prices
- Delete out-of-stock products
- Retrieve products within a price range
- Find highest and lowest priced products

---

### 4. OrderDetails Table

Stores detailed information about products included in each order.

**Fields:**
- OrderDetailID
- OrderID
- ProductID
- Quantity
- SubTotal

**Operations Performed:**
- Insert order detail records
- Retrieve details for a specific order
- Calculate total revenue
- Retrieve top 3 most ordered products
- Count product sales

---

## Database Relationships

### Customers → Orders

One customer can place multiple orders.

### Orders → OrderDetails

One order can contain multiple products.

### Products → OrderDetails

One product can appear in multiple orders.

---

## SQL Concepts Used

- CREATE TABLE
- INSERT INTO
- SELECT
- UPDATE
- DELETE
- WHERE Clause
- ORDER BY
- GROUP BY
- LIMIT
- BETWEEN
- PRIMARY KEY
- FOREIGN KEY
- Aggregate Functions
  - SUM()
  - COUNT()
  - MAX()
  - MIN()
  - AVG()

---

## Screenshots

### Customers Table
Add screenshots here.

### Orders Table
Add screenshots here.

### Products Table
Add screenshots here.

### OrderDetails Table
Add screenshots here.

---

## How to Run

1. Open MySQL or XAMPP.
2. Create the required database.
3. Execute the SQL scripts.
4. Run the queries provided in each section.
5. Verify the outputs.

---

## Project Outcome

This project demonstrates the implementation of a relational database system using SQL, including table relationships, CRUD operations, data analysis, and aggregate functions.

---

## Author

**Rachna Solanki**
