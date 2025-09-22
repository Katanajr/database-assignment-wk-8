# E-commerce Store Database Schema

This project provides a **MySQL relational database schema** for an e-commerce platform. It covers users, products, categories, suppliers, orders, payments, reviews, and inventory tracking with well-defined constraints and relationships.

## Features
* **Users & Profiles**: User accounts with optional profile details and multiple addresses.
* **Products & Categories**: Products can belong to multiple categories.
* **Suppliers**: Products can have multiple suppliers.
* **Orders & Payments**: Orders track customer purchases with related payments.
* **Reviews**: Customers can leave product reviews with a rating system.
* **Inventory Movements**: Track stock changes over time.

## Relationships

* **One-to-One**: `users` → `user_profiles`, `orders` → `payments`
* **One-to-Many**: `users` → `addresses`, `users` → `orders`, `orders` → `order_items`
* **Many-to-Many**: `products` ↔ `categories`, `products` ↔ `suppliers`

## Installation

1. Clone or download this repository.
2. Open MySQL terminal or client.
3. Run the schema file:

   ```bash
   mysql -u <username> -p < ecommerce_schema.sql
   ```

## Schema File Contents

* `CREATE DATABASE` statement
* `CREATE TABLE` statements
* Primary keys, foreign keys, unique constraints, and indexes
* ENUM fields for statuses and methods
* Basic data integrity checks (e.g., review rating between 1–5)

## Next Steps

* Add **sample data** (`INSERT` statements).
* Build **queries** for analytics (e.g., sales per product, inventory reports).
* Add **stored procedures & views**.
* Extend with **authentication & roles** for real-world use.