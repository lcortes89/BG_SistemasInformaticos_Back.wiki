# 5. 🏛️Architecture

The backend is a **Spring Boot REST API** built as a **monolith with a layered architecture**, organized **package by feature**. It is completely decoupled from the frontend: the Vue app only talks to it through JSON over HTTP, so each side can be developed, tested and deployed on its own.

## Overview

```mermaid
flowchart LR
    visitor([Visitor]) --> spa
    admin([Admin]) --> spa
    subgraph front["Frontend · Vue 3 + Vite :5173"]
        spa["Views + components"] --> comp["Composables"]
        comp --> svc["Services + mappers + models"]
        svc --> repo["Repositories (axios)"]
        store["Pinia auth store (JWT)"] -.-> repo
    end
    repo -- "REST JSON · Bearer JWT" --> sec
    subgraph back["Backend · Spring Boot 4 :8080"]
        sec["Spring Security<br/>JWT · 2FA · login lock<br/>/api/admin/** = ADMIN"] --> ctrl["Controllers + DTOs"]
        ctrl --> service["Services (interfaces + Impl)"]
        service --> jpa["Spring Data JPA repositories"]
        service --> mail["EmailNotificationService @Async"]
        service --> files["Exporters (Excel / PDF)"]
        service --> storage["ImageStorageService"]
        jobs["Nightly cleanups @Scheduled"] --> jpa
        jobs --> storage
    end
    jpa --> db[("MySQL 8 · Docker (dev)<br/>PostgreSQL · Supabase (prod)")]
    storage --> img[("uploads/ folder<br/>or Supabase Storage")]
    mail --> smtp["Gmail SMTP"]
```

| Layer | Responsibility | Examples |
| --- | --- | --- |
| **Security** | Authenticates the JWT, applies the role rules, locks the login after 5 failures and checks the password confirmation of sensitive actions | `SecurityConfig`, `LoginAttemptFilter`, `ConfirmationInterceptor` |
| **Controllers** | Receive the HTTP request, validate the DTO with `@Valid` and return the right status code. No business logic | `AdminBrandController`, `ContactController` |
| **Services** | Business rules, transactions and the conversion entity ↔ DTO with the mappers. Always behind an interface | `BrandService` → `BrandServiceImpl` |
| **Repositories** | Database access with Spring Data JPA and JPQL queries | `BrandRepository`, `ContactRepository` |
| **Entities** | JPA classes mapped to the tables. They never leave the API: the responses are DTOs | `Brand`, `Service`, `Contact`, `User` |

## Project Structure

```
src/main/
├── java/com/bgsistemas/api/
│   ├── account/        # Change password and confirm the password before sensitive actions
│   ├── adminuser/      # Administrators: invite, resend invitation, block, unblock, reset 2FA, delete
│   ├── auth/           # Login (HTTP Basic -> JWT), register another admin, JwtService
│   ├── brand/          # Official brands: public catalog and admin CRUD
│   ├── client/         # Clients and testimonials: published list and admin CRUD
│   ├── config/         # Security, CORS, async, scheduling, uploads and the demo data seeder
│   ├── contact/        # Contact form and the admin contacts inbox
│   ├── emailchange/    # Change the admin email with a confirmation link
│   ├── export/         # Excel / PDF exports (Strategy pattern)
│   ├── globals/        # Error handler, page DTO, password policy, search helper, shared exceptions
│   ├── maintenance/    # Nightly cleanups: expired links and unused images
│   ├── notification/   # Emails (@Async) and the mail settings of the panel
│   ├── passwordreset/  # Forgot password, reset link, invitations and the unknown-email alarm
│   ├── rate/           # Rates wizard: questions, options and the price calculator
│   ├── security/       # Login lock, password confirmation, JSON 401/403, user details
│   ├── service/        # Products of each brand: public catalog, product sheet and admin CRUD
│   ├── setting/        # Website settings (hero image) stored as key / value
│   ├── summary/        # Counters and latest contacts of the dashboard
│   ├── twofactor/      # Two-step verification: TOTP, encrypted secret, recovery codes
│   ├── upload/         # Image upload and storage (local folder or Supabase Storage)
│   ├── user/           # User entity, roles, statuses and the first admin
│   └── ApiApplication.java
└── resources/
    ├── application.yml        # Shared configuration (reads .env)
    ├── application-dev.yml    # MySQL in Docker
    ├── application-prod.yml   # PostgreSQL on Supabase, values from environment variables
    └── pdf/logo.png           # Logo of the PDF exports
```

Every feature package follows the same inner structure:

```
brand/
├── Brand.java                 # JPA entity
├── BrandRepository.java       # Spring Data JPA
├── BrandService.java          # Interface
├── BrandServiceImpl.java      # Business rules
├── BrandController.java       # Public endpoints   (/api/brands)
├── AdminBrandController.java  # Private endpoints  (/api/admin/brands)
├── dtos/                      # Request and response records
├── mappers/                   # Entity <-> DTO
└── exceptions/                # Errors of this feature
```

## Design patterns and principles

| Pattern / principle | Where | Why |
| --- | --- | --- |
| **Layered architecture** | Every feature | Each class has one job and can be tested alone |
| **Package by feature** | `brand/`, `contact/`, `rate/`… | Everything about one feature is in one place; features grow without touching the others |
| **DTO** (Java `record`) | `dtos/` | The API contract does not depend on the database and never exposes passwords or hashes |
| **Mapper** | `mappers/` | One place to convert entities and DTOs |
| **Dependency inversion** | `NotificationService`, `ImageStorageService`, every `*Service` | The services depend on interfaces: the image storage changes from the local folder to Supabase with one property |
| **Strategy** | `Exporter` → `ExcelExporter`, `PdfExporter` | A new export format is a new class, without changing the controller |
| **Interceptor + annotation** | `@RequiresConfirmation` + `ConfirmationInterceptor` | Adding the password confirmation to an endpoint is one annotation |
| **Global exception handler** | `GlobalExceptionHandler` | One JSON error format for the whole API |

## Technical decisions

| Decision | Reason |
| --- | --- |
| **Decoupled front and back** | Two repositories, each with its own tests and deployment |
| **Stateless JWT** instead of sessions | The API does not keep sessions, so it scales and works the same with any client |
| **Only the `ADMIN` role** | Visitors never need an account: the website is public and only the company logs in |
| **MySQL in Docker for development** | The same database for everyone, started with one command |
| **PostgreSQL on Supabase for production** | Managed database with encrypted connections and backups. Every query is JPQL, so the code is the same for both databases |
| **H2 for the tests** | Tests run anywhere without Docker |
| **Images out of the database** | Only the URL is saved; the file goes to `uploads/` or to Supabase Storage (CDN). The database stays small |
| **`contact.interested_service` as text** | A contact keeps its history even if the product is deleted later |
| **Emails with `@Async`** | The visitor gets the answer at once, even if Gmail is slow |
| **Nightly cleanups** | Expired links and unused images are deleted every night, so the database and the storage only keep what is useful |
| **Pagination, indexes and `readOnly` transactions** | The admin lists stay fast when there are many contacts |
