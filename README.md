# IT Solutions Portfolio Website (Full-Stack Web Application)

A modern, full-stack IT Solutions & Services Portfolio web application developed as a BSCS Final Year Project (FYP) at Virtual University of Pakistan. This project integrates a responsive **WordPress (Divi)** frontend with a custom **ASP.NET Core 8 REST API** and **SQLite** backend to manage IT services, portfolio showcases, and client inquiries seamlessly.

---

## Key Features

- **Responsive Service & Portfolio Showcase:** Clean, modern UI built with WordPress and Divi Builder, optimized for desktop, tablet, and mobile devices.
- **RESTful Backend Architecture:** Custom-built ASP.NET Core 8 Web API handling dynamic service listings, project details, and client contact submissions.
- **Secure Authentication:** Implemented **JWT (JSON Web Token)** authentication to protect administrative endpoints and manage content securely.
- **Lightweight Relational Database:** Powered by **SQLite** with **Entity Framework Core** for fast data access, clean schema migrations, and zero-overhead deployment.
- **Interactive API Documentation:** Integrated Swagger UI for testing and documenting all API endpoints.

---

## Tech Stack

### Frontend
- **CMS & Builder:** WordPress, Divi Builder
- **Languages:** HTML5, CSS3, JavaScript, PHP

### Backend
- **Framework:** ASP.NET Core 8 (C#)
- **ORM & Database:** Entity Framework Core, SQLite
- **Security & Testing:** JWT Authentication, Swagger / OpenAPI

---

## Project Architecture

```text
├── Frontend (WordPress + Divi)
│   ├── Custom Child Theme & Layouts
│   ├── Responsive Service & Portfolio Pages
│   └── API Integration Scripts (JS / PHP)
│
└── Backend (ASP.NET Core 8 Web API)
    ├── Controllers/        # REST API endpoints (Services, Projects, Inquiries, Auth)
    ├── Models/             # Data entities and DTOs
    ├── Data/               # EF Core DbContext & SQLite configuration
    └── Program.cs          # Middleware, CORS, JWT, and Swagger setup
