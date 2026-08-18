# inventoryvault-decodelabs-3
# 🗄️ InventoryVault — Database Integration & CRUD API

> A RESTful backend that connects application logic to persistent storage — built as **Project 3** of the DecodeLabs Full Stack Development Industrial Training Kit (Batch 2026).

![Node.js](https://img.shields.io/badge/Node.js-18.x-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/status-completed-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 📖 Overview

InventoryVault is a full CRUD (Create, Read, Update, Delete) backend system that manages **Users**, **Products**, and **Orders** with proper relational structure. The goal of this project was to move beyond in-memory/temporary variables and build a system with **true data longevity** — designing a schema first, then bridging application code to the database, then exposing that data safely over a RESTful API.

This project demonstrates the four architectural pillars of backend persistence:

| Pillar | Focus | What I Implemented |
|---|---|---|
| 🧭 The Blueprint | Schema & Design | Normalized relational schema with Primary/Foreign keys |
| 🌉 The Bridge | Integration & Connection | ORM-based connection layer (Prisma / Sequelize) |
| ⚙️ The Action | CRUD & RESTful HTTP | Full CRUD endpoints mapped to REST conventions |
| 🛡️ The Shield | Integrity & Security | Constraints + parameterized queries against SQL injection |

---

## ✨ Features

- 🔐 User registration & management (`UNIQUE`, `NOT NULL` constraints on email/username)
- 📦 Product catalog with full CRUD operations
- 🧾 Order system demonstrating a **One-to-Many** relationship (Customer → Orders)
- 🔗 Junction table example for **Many-to-Many** relationships (Students ↔ Courses style enrollment)
- 🧱 Schema-level data integrity using `UNIQUE`, `NOT NULL`, and `CHECK` constraints
- 🛡️ SQL Injection prevention via parameterized queries (no raw string concatenation)
- 📡 RESTful endpoints mapped cleanly to HTTP verbs and SQL operations

---

## 🏗️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** PostgreSQL (Relational / SQL)
- **ORM / Driver:** Prisma (or Sequelize / native `pg` driver)
- **Testing:** Postman / Thunder Client
- **Version Control:** Git & GitHub

---

## 🗂️ Database Schema

```
Users                    Orders                   Products
──────────               ──────────               ──────────
🔒 user_id (PK)          🔒 order_id (PK)          🔒 product_id (PK)
   name                  🔑 user_id (FK)           name
   email  [UNIQUE]          product_id (FK)        price
   created_at               total    [CHECK >0]    stock  [CHECK >=0]
                             status
```

**Relationship type:** One-to-Many (`Users` → `Orders`) with a Foreign Key (`user_id`) enforcing referential integrity back to the `Users` table.

---

## 🔌 API Endpoints (CRUD ↔ REST ↔ SQL)

| Operation | HTTP Method | Endpoint | SQL Equivalent |
|---|---|---|---|
| Create | `POST` | `/api/users` | `INSERT` |
| Read (all) | `GET` | `/api/users` | `SELECT` |
| Read (one) | `GET` | `/api/users/:id` | `SELECT ... WHERE` |
| Update | `PUT` / `PATCH` | `/api/users/:id` | `UPDATE` |
| Delete | `DELETE` | `/api/users/:id` | `DELETE` |

*(Same pattern repeated for `/api/products` and `/api/orders`)*

---

## 🛡️ Security: Preventing SQL Injection

All queries use **parameterized statements** instead of raw string concatenation, ensuring user input is always treated as data — never executable logic.

```js
// ❌ Vulnerable
const query = "SELECT * FROM users WHERE email = '" + userInput + "'";

// ✅ Secure
const query = "SELECT * FROM users WHERE email = $1";
db.execute(query, [userInput]);
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-username>/inventoryvault.git
cd inventoryvault

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env

# Run database migrations
npx prisma migrate dev

# Start the server
npm run dev
```

Server runs on `http://localhost:5000`

---

## 📸 Screenshots

*(Add screenshots of your Postman/Thunder Client requests, database tables, or terminal output here)*

---

## 📚 What I Learned

- How to translate real-world entities into a normalized relational schema
- The difference between native drivers and ORMs, and when to use each
- How to map CRUD operations cleanly onto RESTful HTTP verbs
- Why schema-level constraints matter more than trusting application logic
- How to defend against SQL injection using parameterized queries

---

## 👤 Author

**Your Name**
Full Stack Development — DecodeLabs Industrial Training Kit, Batch 2026
📍 India

---

*Built as part of Project 3: Database Integration — DecodeLabs Full Stack Development Track*
