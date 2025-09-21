# E-commerce Store Database Management System

This project implements a **relational database** for an e-commerce store.
It supports users, customers, products, categories, suppliers, orders, and payments.

---

## 🚀 Getting Started

### Prerequisites

* [MySQL 8+](https://dev.mysql.com/downloads/) installed
* MySQL Workbench or command-line access
* Git (optional, for version control)

### Installation

1. Clone or download this repository.

   ```bash
   git clone https://github.com/yourusername/ecommerce-store-db.git
   cd ecommerce-store-db
   ```

2. Log in to MySQL and create the database:

   ```bash
   mysql -u root -p < ecommerce_store_with_data.sql
   ```

   This will:

   * Create the `ecommerce_store` database
   * Build all tables
   * Insert sample data

3. Verify:

   ```sql
   USE ecommerce_store;
   SHOW TABLES;
   ```

---

## 📦 Database Schema

**Core tables:**

* `users` – login information
* `roles` – defines admin, customer, supplier roles
* `customers` – customer profiles
* `suppliers` – suppliers of products
* `categories` – product categories
* `products` – store products
* `orders` – customer orders
* `order_items` – products within orders
* `payments` – payment transactions
* `addresses` – customer addresses

---

## 🔗 API Endpoints (Sample)

If you build an API (e.g., with Node.js/Express, Laravel, or Flask), here are suggested endpoints:

### Users & Authentication

* `POST /api/register` → Register a new user
* `POST /api/login` → Authenticate and return token
* `GET /api/users/:id` → Get user profile

### Products

* `GET /api/products` → List all products
* `GET /api/products/:id` → Get product details
* `POST /api/products` → Add new product (admin only)
* `PUT /api/products/:id` → Update product
* `DELETE /api/products/:id` → Remove product

### Orders

* `POST /api/orders` → Create a new order
* `GET /api/orders/:id` → View an order
* `GET /api/customers/:id/orders` → All orders by customer

### Payments

* `POST /api/payments` → Record a payment
* `GET /api/payments/:id` → Payment details

---

## 🧪 Testing Queries

Try some example SQL queries:

* List all active products:

  ```sql
  SELECT * FROM products WHERE is_active = 1;
  ```

* Get orders with customer names:

  ```sql
  SELECT o.order_id, c.first_name, c.last_name, o.order_date
  FROM orders o
  JOIN customers c ON o.customer_id = c.customer_id;
  ```

---

## 📌 Notes

* All tables use **InnoDB** for foreign key support.
* Constraints (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`) ensure data integrity.
* The schema can be extended with shipments, discounts, and inventory logs.

---

## 👨‍💻 Author

Nelson Kemboi
Email: [nelsonkemboiads9@gmail.com](mailto:nelsonkemboiads9@gmail.com)
