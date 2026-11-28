# 📚 Online Bookstore Management System

A full-stack, database-backed bookstore platform built with Spring Boot, featuring a 
customer-facing storefront, JWT-secured authentication, and a complete admin back office 
for catalog, inventory, orders, and sales analytics.

![Java](https://img.shields.io/badge/Java-21-orange?logo=java)
![Maven](https://img.shields.io/badge/Maven-3.9%2B-blue?logo=apachemaven)
![MySQL](https://img.shields.io/badge/MySQL-8-blue?logo=mysql)
![Docker](https://img.shields.io/badge/Docker-Compose-blue?logo=docker)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-green?logo=springboot)

---

## 🔗 Live Demo

**[View Live App](https://online-bookstore-management-system-gmpo.onrender.com/)**

> ⚠️ Hosted on Render's free tier — first load after inactivity can take up to 50 seconds.

> To explore the admin dashboard, register an account and promote it to admin — see Running Locally below.

---

## Architecture

```
src/
├── controller/        # MVC controllers (storefront + admin)
├── service/           # Business logic layer
├── repository/        # Spring Data JPA repositories
├── model/             # JPA entities (Book, Order, User, Category)
├── security/          # JWT filter, auth config, Spring Security
├── config/            # App configuration, env binding
└── resources/
    ├── templates/     # Thymeleaf HTML templates
    └── db/migration/  # Flyway schema migrations
```

The application is layered so security, business logic, and persistence remain independently testable.

---

## Features

| Feature | Status |
|---|---|
| Customer storefront with book search | Implemented |
| JWT-based registration and login | Implemented |
| Admin dashboard (catalog, orders, customers) | Implemented |
| Inventory management with low-stock alerts | Implemented |
| Sales analytics with date-range filtering | Implemented |
| Category management | Implemented |
| Razorpay checkout integration (test mode) | Implemented |
| Flyway schema migrations | Implemented |
| Docker Compose local setup | Implemented |
| Production SSL + Aiven MySQL deployment | Implemented |

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Language | Java 21 |
| Backend Framework | Spring Boot, Spring MVC, Spring Security, Spring Data JPA |
| Templating | Thymeleaf |
| CSS Framework | Bootstrap 5.3.3 + Bootstrap Icons |
| Database | MySQL 8 (Aiven in production), Flyway migrations |
| Build Tool | Maven |
| Payments | Razorpay SDK (test mode) |
| Containerization | Docker, Docker Compose |
| Deployment | Render (web service) + Aiven (managed MySQL) |

---

## Security Model

- JWT tokens issued on login, validated on every protected request
- All secrets supplied via environment variables — nothing committed to the repository
- Production database connections use SSL
- Razorpay test mode keys only — no real transactions processed

---

## 🚀 Running Locally

### Requirements
- Docker and Docker Compose
- Git

### Setup

git clone https://github.com/hack2ai/online-bookstore-management-system.git
cd online-bookstore-management-system
cp .env.example .env

Edit .env with your own values, then:

docker compose up

Visit http://localhost:8080.

To access the admin panel:

UPDATE users SET role='ADMIN' WHERE email='your-email@example.com';

---

## Roadmap

- Add book review and rating system
- Implement order tracking with status history
- Add email notifications for order updates
- Expand analytics with chart visualizations

---

## 📄 License

No license specified.

---

## Author

**Pankaj Kumar**
Full Stack Developer • Java • Spring Boot • Cloud Deployment

[GitHub](https://github.com/hack2ai) • [LinkedIn](https://www.linkedin.com/feed/)