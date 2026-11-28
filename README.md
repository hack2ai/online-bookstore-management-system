# 📚 Bookstore — Online Bookstore Management System

A full-stack web application for managing an online bookstore, with a customer-facing storefront, 
JWT-secured authentication, and a full admin back office for catalog, inventory, orders, and sales analytics.

[FILL IN: If this project is forked/based on someone else's work, state that here, e.g.
"Originally based on [original author/repo link]. This version adds production SSL/JWT 
configuration, Aiven MySQL integration, and a live Render deployment." 
If you wrote this yourself from scratch, replace this bracket with nothing / remove the line.]

---

## 🔗 Live Demo

**[View Live App](https://online-bookstore-management-system-gmpo.onrender.com/)**

> ⚠️ Hosted on Render's free tier — the app spins down after inactivity, so the first load 
> after a period of idle time can take up to 50 seconds.

**Demo admin login:**
- Email: `[FILL IN — you have not confirmed a working admin account on the live URL yet]`
- Password: `[FILL IN]`

*(This is a demo account on a test database — do not reuse this password anywhere else.)*

---

## 🛠️ Tech Stack

**Language:** Java

**Backend Framework:** Spring Boot
- Spring MVC
- Spring Security (JWT-based authentication)
- Spring Data JPA / Hibernate

**Templating:** Thymeleaf

[FILL IN: run `Get-ChildItem -Recurse -Include *.html | Select-Object -First 1 | Get-Content | Select-String "bootstrap|tailwind|css"` 
and add the result here, e.g. "**CSS Framework:** Bootstrap 5" — you have not confirmed this yet.]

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

[FILL IN — check the repo root for a LICENSE file; if none exists, state "No license specified" 
or add one]