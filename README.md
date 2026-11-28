# 📚 Bookstore — Online Bookstore Management System

A full-stack web application for managing an online bookstore, with a customer-facing storefront, 
JWT-secured authentication, and a full admin back office for catalog, inventory, orders, and sales analytics.

[UNANSWERED — tell me: did you write this code yourself, or is it forked/downloaded/templated? 
If forked: "Originally based on [source]. This version adds production SSL/JWT configuration, 
Aiven MySQL integration, and a live Render deployment." If original: delete this line entirely.]

---

## 🔗 Live Demo

**[View Live App](https://online-bookstore-management-system-gmpo.onrender.com/)**

> ⚠️ Hosted on Render's free tier — the app spins down after inactivity, so the first load 
> after a period of idle time can take up to 50 seconds.

> To explore the admin dashboard, register an account and promote it to admin — see "Running Locally" below for the SQL command.

---

## 🛠️ Tech Stack

**Language:** Java

**Backend Framework:** Spring Boot
- Spring MVC
- Spring Security (JWT-based authentication)
- Spring Data JPA / Hibernate

**Templating:** Thymeleaf

**CSS Framework:** Bootstrap 5.3.3 (+ Bootstrap Icons)

**Database:** MySQL, hosted on [Aiven](https://aiven.io) in production, with Flyway for schema migrations

**Build Tool:** Maven

**Payments:** Razorpay SDK (test mode — no real transactions are processed)

**Containerization:** Docker

**Deployment:** [Render](https://render.com) (web service) + Aiven (managed MySQL)

---

## ✨ Features

- Customer storefront with book search and catalog browsing
- JWT-authenticated registration and login
- Admin dashboard with real-time catalog, order, and customer overview
- Inventory management with configurable low-stock threshold alerts
- Sales analytics with date-range filtering (revenue, paid/pending/cancelled orders, top sellers)
- Category and catalog management
- Razorpay checkout integration (test mode)
- Database schema versioned and migrated automatically via Flyway

---

## 📸 Screenshots

### Storefront
![Homepage](docs/screenshots/homepage.png)

### Admin Dashboard
![Admin Dashboard](docs/screenshots/admin-dashboard.png)

### Analytics
![Analytics](docs/screenshots/analytics.png)

### Inventory Management
![Inventory](docs/screenshots/inventory.png)

### Category Management
![Categories](docs/screenshots/categories.png)

---

## 🚀 Running Locally

### Prerequisites
- Docker and Docker Compose
- Git

### Setup

```bash
git clone https://github.com/hack2ai/online-bookstore-management-system.git
cd online-bookstore-management-system
cp .env.example .env
```

Edit `.env` and fill in your own values (database credentials, JWT secret, Razorpay test keys).

```bash
docker compose up
```

Visit `http://localhost:8080`.

To access the admin panel, promote a registered user to admin directly in the database:

```sql
UPDATE users SET role='ADMIN' WHERE email='your-email@example.com';
```

---

## 🔒 Security Notes

- All secrets (database credentials, JWT signing key, payment keys) are supplied via environment 
  variables — no secrets are committed to this repository.
- Production database connections use SSL.
- Payment integration uses Razorpay **test mode** keys only.

---

## 📄 License

No license specified.