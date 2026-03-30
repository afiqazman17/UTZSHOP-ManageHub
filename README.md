# 🏪 UTZSHOP ManageHub - Centralized Database Management System

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Database](https://img.shields.io/badge/database-Oracle-blue)
![UI](https://img.shields.io/badge/UI-Oracle%20APEX-orange)
![Team](https://img.shields.io/badge/team-4%20members-purple)

## 📌 Overview

**UTZSHOP ManageHub** is a centralized database management system designed for **UTZSHOP SDN BHD**, a Malaysian retail chain with 7 branches specializing in mobile phone accessories. This system replaces the company's manual Excel-based record-keeping with a robust, centralized solution.

### The Problem We Solved
- ❌ **Data Loss Risk**: Excel files stored locally on branch computers
- ❌ **Data Inconsistency**: No synchronization between branches
- ❌ **Inefficient Reporting**: Manual data aggregation across 7 branches
- ❌ **Limited Scalability**: Unable to support business growth

### Our Solution
✅ Centralized Oracle Database  
✅ Real-time inventory tracking across branches  
✅ Staff attendance and payroll management  
✅ Supplier and restock management  
✅ Interactive dashboard with 10+ reports  

---

## 🏗️ Database Schema

### Entity Relationship Diagram (ERD)
![ERD](images/erd.png)

### Core Tables (11 Tables)
| Table | Description |
|-------|-------------|
| `Branch` | 7 branch locations |
| `Staff` | Employee information |
| `Full_time` / `Part_time` | Employee type specialization |
| `Attendance` | Daily check-in/out records |
| `Product` | Product catalog |
| `Inventory` | Stock per branch |
| `Supplier` | Vendor information |
| `Restock` | Inventory replenishment |
| `Sales` | Daily sales transactions |
| `StaffCategory` | Job roles (Manager, Cashier, etc.) |

---

## 📊 Key SQL Queries

Here are some of the analytical queries implemented:

### 1. Total Inventory by Product Across Branches
```sql
SELECT i.product_id, SUM(i.inv_quantity) AS total_quantity
FROM Inventory i
GROUP BY i.product_id;

=====================================================================

SELECT r.supplier_id, s.supplier_name,
       SUM(r.restock_quantity * r.restock_price) AS total_restock_cost
FROM Restock r
JOIN Supplier s ON r.supplier_id = s.supplier_id
GROUP BY r.supplier_id, s.supplier_name
HAVING SUM(r.restock_quantity * r.restock_price) > 1000;

=====================================================================

SELECT b.branch_id, b.branch_address, p.product_name,
       MAX(i.inv_price) AS highest_price, i.inv_quantity
FROM Product p
JOIN Inventory i ON p.product_id = i.product_id
JOIN Branch b ON i.branch_id = b.branch_id
GROUP BY b.branch_id, b.branch_address, p.product_name, i.inv_quantity;
