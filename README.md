# Local Business Management System (LBMS)

**A Database-Driven Inventory, Order & Delivery Management System**

![Database](https://img.shields.io/badge/Database-Oracle%20SQL-red)
![Language](https://img.shields.io/badge/Language-PL%2FSQL-orange)
![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-blue)
![Course](https://img.shields.io/badge/Course-Database%20Systems-purple)
![Status](https://img.shields.io/badge/Status-Academic%20Project-success)

---

## VISIT REPO
https://github.com/malikshahwaiz009-pucit/LOCAL-BUSINESS-MANAGMENT-SYSTEM-

## 📌 Project Overview

The **Local Business Management System (LBMS)** is a relational database management project designed to help small and medium-sized businesses manage their daily operations efficiently.

Many local businesses maintain their inventory, customer orders, supplier information, and delivery records using manual registers or separate spreadsheets. LBMS provides a centralized database solution to organize these operations, maintain data consistency, and generate useful business reports.

The system is designed to support different types of businesses, including:

- Grocery Stores
- Bakeries
- Electronics Stores
- Clothing Outlets

It integrates inventory management, supplier management, customer records, order processing, payment tracking, special requests, and delivery assignments into one database system.

## 🎯 Project Objectives

- Develop a centralized relational database for local businesses.
- Maintain accurate product and inventory records.
- Manage customers, suppliers, and business information.
- Process customer orders containing multiple products.
- Automatically update inventory when orders are placed.
- Track payment and order statuses.
- Manage special customer requests.
- Assign deliveries to active riders.
- Generate meaningful business reports using SQL queries and views.
- Maintain data integrity through database constraints and relationships.

## ⚙️ Key Features

### 1. Inventory Management
- Maintain product information and categories.
- Store product purchase and selling prices.
- Track available stock quantities.
- Define reorder levels for products.
- Identify products requiring restocking.

### 2. Supplier Management
- Maintain supplier records and contact information.
- Associate products with their primary suppliers.
- Organize supplier information by business.

### 3. Customer Management
- Maintain registered and walk-in customer records.
- Store customer contact information.
- Associate customer orders with their respective customers.

### 4. Order Management
- Create customer orders.
- Add multiple products to a single order.
- Maintain product quantities and transaction-time prices.
- Automatically deduct stock when order items are inserted.
- Calculate order subtotals.

### 5. Payment Management
- Support CASH, EASYPAISA, JAZZCASH, and CARD payment methods.
- Track PENDING and PAID payment statuses.
- Automatically confirm an order when its payment is marked as PAID.

### 6. Special Request Management
Support three types of special requests:

- BULK
- PRE_ORDER
- PERSONALIZED

Track request progress through:

`REQUESTED → PROCESSING → READY → DELIVERED`

### 7. Delivery Management
- Assign confirmed orders to active riders.
- Maintain delivery zones and addresses.
- Record delivery charges.
- Track delivery statuses:
  - ASSIGNED
  - OUT_FOR_DELIVERY
  - DELIVERED
  - FAILED

### 8. Business Reporting
Generate reports for:

- Monthly sales and revenue.
- Top-selling products.
- Top customers.
- Pending deliveries.
- Low-stock products.
- Customer order and payment history.

---

## 🗄️ Database Design

The database is designed using the relational database model and contains **10 main tables**.

| Table | Description |
|---|---|
| BUSINESS | Stores business information. |
| CATEGORY | Maintains product categories. |
| SUPPLIER | Stores supplier information. |
| CUSTOMER | Maintains customer records. |
| RIDER | Stores delivery rider information. |
| PRODUCT | Maintains product and inventory details. |
| ORDERS | Stores customer order information. |
| ORDER_ITEM | Stores individual products within orders. |
| SPECIAL_REQUEST | Manages special customer requests. |
| DELIVERY_ASSIGNMENT | Stores delivery assignment information. |

### Entity Relationship Diagram (ERD)

The database uses relationships between the ten entities to maintain structured and consistent information.

The many-to-many relationship between ORDERS and PRODUCT is resolved through the ORDER_ITEM table.

Composite primary keys and foreign keys use `business_id` to maintain business-level data separation and prevent incorrect cross-business relationships.

### Database Normalization

The database design follows the normalization process:

- First Normal Form (1NF)
- Second Normal Form (2NF)
- Third Normal Form (3NF)
- Boyce-Codd Normal Form (BCNF)

The final schema is designed to satisfy BCNF under the business rules defined in the project report.

---

## 🧠 Database Concepts & Implementation

This project demonstrates practical implementation of several Database Systems concepts.

| Concept | Implementation |
|---|---|
| DDL | CREATE TABLE, CREATE INDEX, CREATE VIEW |
| DML | INSERT, UPDATE, DELETE |
| DQL | SELECT statements |
| Primary Keys | Single and composite primary keys |
| Foreign Keys | Referential integrity |
| Constraints | CHECK, NOT NULL, UNIQUE |
| Joins | Combining related business records |
| Subqueries | Nested and correlated queries |
| Aggregate Functions | SUM, COUNT, AVG |
| Grouping | GROUP BY and HAVING |
| Indexing | Indexes for frequently queried columns |
| Views | Five reporting views |
| Materialized Views | Monthly sales reporting cache |
| PL/SQL | Functions, procedures, and triggers |
| Transactions | COMMIT, ROLLBACK, and savepoints |

## 🔧 PL/SQL Implementation

The project includes **2 stored functions, 2 stored procedures, and 2 database triggers**.

### Stored Functions

| Function | Purpose |
|---|---|
| FN_ORDER_TOTAL | Calculates the merchandise subtotal of an order. |
| FN_STOCK_STATUS | Checks whether product stock is LOW or OK. |

### Stored Procedures

| Procedure | Purpose |
|---|---|
| PR_PLACE_ORDER | Creates an order and inserts its product lines in a single transaction. |
| PR_ASSIGN_DELIVERY | Assigns a confirmed order to an active delivery rider. |

### Database Triggers

| Trigger | Purpose |
|---|---|
| TRG_ORDER_ITEM_STOCK | Automatically deducts product stock, captures the selling price, and prevents modification or deletion of order items. |
| TRG_PAYMENT_CONFIRM | Automatically confirms an order when its payment status changes to PAID. |

These database objects implement important business rules and automate operations directly within Oracle Database.

## 📊 Reporting Views

The project implements five database views for business analytics.

| View | Purpose |
|---|---|
| V_MONTHLY_SALES | Displays monthly paid sales revenue and order counts. |
| V_TOP5_PRODUCTS | Identifies the five highest-selling products per business. |
| V_PENDING_DELIVERIES | Displays deliveries awaiting completion or currently in progress. |
| V_LOW_STOCK | Identifies products at or below their reorder levels. |
| V_TOP_CUSTOMERS | Summarizes customer spending on paid orders. |

A materialized view, `MV_MONTHLY_SALES`, is also implemented to store monthly paid-sales summaries for reporting.

---

## 💻 User Interface Prototype

An interactive frontend prototype has also been developed using:

- HTML5
- CSS3
- JavaScript

The prototype demonstrates the intended business workflow through an interactive interface, including:

- Business dashboard
- Product and inventory management
- Customer and order management
- Payment tracking
- Delivery management
- Business reporting

**Note:** The HTML interface is a standalone demonstration prototype with independent sample data. It simulates database operations locally and is not directly connected to the Oracle database.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Oracle Database | Relational database management |
| Oracle SQL | Database creation and queries |
| PL/SQL | Stored procedures, functions, and triggers |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| JavaScript | Interface interactions and local simulation |
| Oracle SQL Developer / Oracle SQL interface | Database development and execution |
| Git & GitHub | Version control and project documentation |

## 🚀 Running the Project

### Database Setup

1. Set up an Oracle Database environment.
2. Create a database schema/user.
3. Open the SQL scripts in Oracle SQL Developer or a compatible Oracle SQL interface.
4. Execute the CREATE TABLE statements in the correct dependency order.
5. Create the required indexes and constraints.
6. Insert the sample business data.
7. Create the reporting views and materialized view.
8. Compile the PL/SQL functions, procedures, and triggers.
9. Execute the demonstration queries to explore the system.

### Frontend Prototype

1. Clone or download this repository.
2. Locate the `LBMS.html` file.
3. Open it in a web browser.
4. Explore the available interface and demonstration features.

---

## 📁 Repository Structure

The repository contains the project documentation, database implementation, and frontend prototype.

A suggested organization is:

```text
LBMS/
│
├── README.md
│
├── Database/
│   ├── Tables/
│   ├── Indexes/
│   ├── Sample_Data/
│   ├── Functions/
│   ├── Procedures/
│   ├── Triggers/
│   ├── Views/
│   └── Queries/
│
├── Frontend/
│   └── LBMS.html
│
└── Documentation/
    └── LBMS_Project_Report_With_Interface.pdf
```

## 👥 Project Team

**Course:** Database Systems  
**Institution:** Punjab University College of Information Technology (PUCIT)  
**Submitted To:** Dr. Asif Sohail

| Team Member | Registration ID |
|---|---|
| Shahwaiz | BAIF25M011 |
| Saim Afzal | BAIF25M005 |
| Muhammad Usman | BAIF25M039 |

---

## 📚 Learning Outcomes

Through this project, we gained practical experience in:

- Relational database design and implementation.
- Entity Relationship Diagrams (ERD).
- Database normalization up to BCNF.
- Primary keys, foreign keys, and composite keys.
- SQL queries and complex joins.
- Database indexing and optimization concepts.
- PL/SQL programming.
- Stored procedures, functions, and triggers.
- Transaction management and data integrity.
- Database reporting and analytics.
- Designing an interactive HTML/CSS/JavaScript prototype.

---

## 🔮 Future Improvements

Potential future enhancements include:

- Direct integration between the frontend and Oracle Database.
- User authentication and role-based access control.
- Automated inventory replenishment notifications.
- Advanced business analytics and dashboards.
- Customer order tracking.
- Refund and cancellation management.
- Automated special-request workflow transitions.

---

## 📄 Project Documentation

The complete project report includes:

- Project introduction and requirements.
- Entity Relationship Diagram.
- Relational schema and normalization.
- Database table definitions.
- SQL implementation.
- PL/SQL functions, procedures, and triggers.
- Reporting views and queries.
- Materialized view implementation.
- Frontend interface prototype.

---

**Developed as an academic Database Systems project at PUCIT Lahore.**

*Learning, designing, and implementing real-world database solutions.*
