<div align="center">

# Enterprise Banking Management System

**Full-stack banking platform · Java · Spring Boot · React**

Customer banking workflows, administrative oversight, and transactional integrity.

![Status](https://img.shields.io/badge/Status-In%20Development-amber?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## Table of contents

- [Project overview](#project-overview)
- [Key features](#key-features)
- [Technology stack](#technology-stack)
- [Backend architecture](#backend-architecture)
- [Database design](#database-design)
- [REST API documentation](#rest-api-documentation)
- [Swagger / OpenAPI](#swagger--openapi)
- [Environment variables](#environment-variables)
- [Local setup](#local-setup)
- [Docker deployment](#docker-deployment)
- [Testing](#testing)
- [Roadmap](#roadmap)

---

## Project overview

The **Enterprise Banking Management System** is an end-to-end financial transaction platform built to handle core retail banking workflows. It provides separate portals for **Customers** (account balances, deposits, withdrawals, fund transfers, transaction histories with multi-criteria filtering) and **Administrators** (system-wide oversight, real-time metrics, customer audits, and instant account freezing/unfreezing).

The system enforces strict financial business rules:
- **No negative balances or invalid withdrawals**
- **Strict balance checks before processing fund transfers**
- **Permanent, immutable transaction ledgers**
- **Optimistic concurrency control (`@Version`)** to prevent race conditions during simultaneous deposits/transfers
- **BCrypt password hashing** with stateless JWT authentication and role-based authorization

---

## Key features

### Customer portal
- **Authentication**: Registration with auto-provisioned checking/savings accounts, secure JWT login, and session persistence.
- **Account Dashboard**: Live balance tracking, account details, and real-time status monitoring (ACTIVE / FROZEN).
- **Deposit Operations**: Funds deposit with instant balance updates and audit trail reference generation.
- **Withdrawal Operations**: Balance checks ensuring overdraft protection; blocked automatically if the account is frozen.
- **Inter-Account Transfers**: ACID-compliant fund transfers between accounts with source/target account validation.
- **Transaction History**: Filter by transaction type (`DEPOSIT`, `WITHDRAWAL`, `TRANSFER`), date ranges, and reference number search.

### Administrator portal
- **Executive Metrics**: High-level financial KPIs including Total Deposited Volume, Total Active Accounts, Customer Count, and System Volume.
- **Account Oversight & Freezing**: Real-time control to freeze suspicious accounts or unfreeze cleared accounts, immediately preventing or re-enabling transactional capabilities.
- **Customer Directory**: Paginated search across customer names, emails, and linked bank accounts.
- **Global Transaction Ledger**: Complete chronological audit log of all system transactions.

---

## Technology stack

| Layer | Technologies |
|---|---|
| **Backend** | Java 21, Spring Boot 3.3.4, Spring Web, Spring Data JPA, Spring Security, Hibernate |
| **Security** | JSON Web Tokens (JJWT 0.12.5), BCrypt Password Hashing, Role-Based Access Control (RBAC) |
| **Database** | PostgreSQL 16 (Primary Production), H2 Database (In-Memory Development/Test Fallback) |
| **Build & Tooling** | Apache Maven 3.9+, Spring Boot Maven Plugin, Lombok |
| **API Docs** | OpenAPI 3.0 / Swagger UI (`springdoc-openapi-starter-webmvc-ui`) |
| **Testing** | JUnit 5, Mockito, Spring Boot Test |
| **Frontend** | React 18, Vite, Vanilla CSS (Modern Fintech Glassmorphism), Lucide Icons |
| **DevOps** | Multi-Stage Dockerfile, Docker Compose |

---

## Backend architecture

The backend follows the industry-standard clean layered architecture:

```
com.portfolio.banking/
├── config/                 # Security, CORS, Swagger, Database seed runner
├── controller/             # RESTful API controllers with HTTP status mapping
├── dto/
│   ├── request/            # Validated request payloads (@Valid, @NotNull, @DecimalMin)
│   └── response/           # Structured response payloads
├── entity/                 # JPA Entities (User, Account, Transaction, Role)
├── exception/              # GlobalExceptionHandler (@RestControllerAdvice) & domain exceptions
├── mapper/                 # Entity <-> DTO translation components
├── repository/             # Spring Data JPA repositories with custom queries
├── security/               # Custom UserDetails, JWT Filter, Token Provider
├── service/                # Business logic contracts
│   └── impl/               # Transactional implementations (@Transactional)
└── util/                   # Account number generators & helpers
```

### Concurrency and transactions
- Financial operations execute inside `@Transactional(isolation = Isolation.READ_COMMITTED)`.
- The `Account` entity leverages `@Version private Long version;`. If two simultaneous requests attempt to debit or credit the same account concurrently, JPA detects the version conflict, aborts the second transaction, and throws an `OptimisticLockingFailureException`, which our `GlobalExceptionHandler` converts into a clean `409 CONFLICT` response rather than corrupting balances.

---

## Database design

```
+--------------------+            +------------------------+
|       users        | 1        * |        accounts        |
+--------------------+------------+------------------------+
| id (PK)            |            | id (PK)                |
| full_name          |            | account_number (UNIQUE)|
| email (UNIQUE)     |            | balance (DECIMAL 19,4) |
| password (HASHED)  |            | account_type           |
| role_id (FK)       |            | status (ACTIVE/FROZEN) |
| created_at         |            | version (LOCKING)      |
+--------------------+            | user_id (FK)           |
                                  +------------------------+
                                              | 1
                                              |
                                              | *
                                  +------------------------+
                                  |      transactions      |
                                  +------------------------+
                                  | id (PK)                |
                                  | reference_number (UNQ) |
                                  | from_account_id (FK)   |
                                  | to_account_id (FK)     |
                                  | transaction_type       |
                                  | amount (DECIMAL 19,4)  |
                                  | balance_after          |
                                  | status                 |
                                  | timestamp              |
                                  +------------------------+
```

---

## REST API documentation

### Authentication (`/api/v1/auth`)
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Register customer & provision initial account | None |
| `POST` | `/api/v1/auth/login` | Login and obtain JWT token | None |

### Customer Endpoints (`/api/v1/customer`)
| Method | Endpoint | Description | Role |
|---|---|---|---|
| `GET` | `/api/v1/customer/profile` | View profile and accounts | `CUSTOMER`, `ADMIN` |
| `GET` | `/api/v1/customer/accounts` | List customer bank accounts | `CUSTOMER`, `ADMIN` |
| `GET` | `/api/v1/customer/accounts/{acc}/balance` | Live balance inquiry | `CUSTOMER`, `ADMIN` |
| `POST` | `/api/v1/customer/accounts` | Open additional savings/checking account | `CUSTOMER` |
| `POST` | `/api/v1/customer/transactions/deposit` | Deposit funds | `CUSTOMER` |
| `POST` | `/api/v1/customer/transactions/withdraw` | Withdraw funds | `CUSTOMER` |
| `POST` | `/api/v1/customer/transactions/transfer` | Transfer funds | `CUSTOMER` |
| `GET` | `/api/v1/customer/accounts/{acc}/transactions` | Paginated & filtered transaction history | `CUSTOMER` |

### Admin Endpoints (`/api/v1/admin`)
| Method | Endpoint | Description | Role |
|---|---|---|---|
| `GET` | `/api/v1/admin/dashboard` | Platform metrics & totals | `ADMIN` |
| `GET` | `/api/v1/admin/customers` | Search customers with pagination | `ADMIN` |
| `GET` | `/api/v1/admin/accounts` | View all system accounts | `ADMIN` |
| `PUT` | `/api/v1/admin/accounts/{acc}/freeze` | Freeze an account | `ADMIN` |
| `PUT` | `/api/v1/admin/accounts/{acc}/unfreeze` | Unfreeze an account | `ADMIN` |
| `GET` | `/api/v1/admin/transactions` | Full system audit trail | `ADMIN` |

---

## Swagger / OpenAPI

Once running locally, interactive OpenAPI documentation with "Try it out" capabilities is accessible at:
```
http://localhost:8080/swagger-ui.html
```
Raw OpenAPI 3 JSON schema:
```
http://localhost:8080/v3/api-docs
```

---

## Environment variables

Create an `.env` file or export the following variables:

| Variable | Description | Default |
|---|---|---|
| `PORT` | Backend server port | `8080` |
| `SPRING_PROFILES_ACTIVE` | Active Spring profile (`dev`, `prod`, `test`) | `dev` |
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC Connection URL | `jdbc:postgresql://localhost:5432/banking_db` |
| `SPRING_DATASOURCE_USERNAME` | PostgreSQL User | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | PostgreSQL Password | `postgres` |
| `JWT_SECRET` | 256-bit Base64 secret key | Pre-configured safe default |
| `JWT_EXPIRATION_MS` | Token validity in milliseconds | `86400000` (24 Hours) |

---

## Local setup

### Prerequisites
- **Java 21 JDK**
- **Maven 3.9+**
- **Node.js 18+ & npm**
- **PostgreSQL 16** (or use Docker Compose)

### 1. Backend Setup
```bash
cd backend

# Run automated tests
mvn test

# Start the Spring Boot application (defaults to dev profile with automatic in-memory DB or PostgreSQL)
mvn spring-boot:run
```

The application pre-populates demo accounts on first launch:
- **Admin**: `admin@bank.com` / `AdminPassword@123`
- **Customer 1**: `customer@bank.com` / `CustomerPassword@123` (Acc: `101000000001`, Balance: `$15,000.00`)
- **Customer 2**: `alice@bank.com` / `CustomerPassword@123` (Acc: `101000000002`, Balance: `$8,500.00`)

### 2. Frontend Setup
```bash
cd frontend

# Install dependencies
npm install

# Start Vite dev server
npm run dev
```
Open your browser at `http://localhost:5173`.

---

## Docker deployment

To spin up the entire production environment with PostgreSQL and Spring Boot:

```bash
# From the project root
docker-compose up --build
```
This runs PostgreSQL on port `5432` and the Spring Boot backend on port `8080`.

---

## Testing

Execute unit and integration tests verifying deposit logic, withdrawal protection, transfer concurrency, and account freezing:

```bash
cd backend
mvn test
```

Test suite coverage highlights:
- `testDeposit_Success`: Balance increase and permanent transaction creation
- `testDeposit_InvalidAmount`: Rejection of <= $0 amounts
- `testWithdrawal_Success`: Debit logic and post-transaction balance calculation
- `testWithdrawal_InsufficientBalance`: Prevention of overdraft and account protection
- `testWithdrawal_FrozenAccount`: Immediate rejection when account status is `FROZEN`
- `testTransfer_Success`: Atomic sender debit, recipient credit, and reference creation
- `testTransfer_InsufficientBalance`: Safe rollback on insufficient sender funds
- `testTransfer_SameAccount_Fails`: Disallows self-transfer loops

---

## Roadmap
- Scheduled recurring transfers and standing orders
- Two-Factor Authentication (2FA via TOTP / SMS OTP)
- Statement generation in PDF format with digital signatures
- Webhook notifications for credit/debit alerts

---
