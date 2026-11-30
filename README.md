# Property Declaration Management System — Backend API (`property-declaration-api`)

Enterprise backend RESTful API powering the **Property Declaration Management System** (ប្រព័ន្ធគ្រប់គ្រងលិខិតប្រកាស និងផ្ទេរសិទ្ធិកាន់កាប់អចលនទ្រព្យ). Built with **NestJS 12**, **TypeScript**, **Prisma 7 (PostgreSQL)**, and **Express**, providing secure role-based access control, high-performance parcel data migration, land declaration workflows, inheritance requests, and property transfer applications.

---

## 📑 Table of Contents

- [Overview & Architecture](#-overview--architecture)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Modules & Domain Models](#-modules--domain-models)
- [API Reference](#-api-reference)
  - [Authentication (`/api/v1/auth`)](#1-authentication-apiv1auth)
  - [User Management (`/api/v1/users`)](#2-user-management-apiv1users)
  - [Property Declarations (`/api/v1/declarations`)](#3-property-declarations-apiv1declarations)
  - [Inheritance Requests (`/api/v1/inheritance-requests`)](#4-inheritance-requests-apiv1inheritance-requests)
  - [Transfer Applications (`/api/v1/transfer-applications`)](#5-transfer-applications-apiv1transfer-applications)
  - [Parcels Bulk Processing (`/api/v1/parcels`)](#6-parcels-bulk-processing-apiv1parcels)
- [Role-Based Access Control (RBAC)](#-role-based-access-control-rbac)
- [Environment Configuration](#-environment-configuration)
- [Database Setup & Migrations](#-database-setup--migrations)
- [Installation & Running](#-installation--running)
- [Code Quality & Linting](#-code-quality--linting)
- [Project Directory Layout](#-project-directory-layout)
- [Documentation Index](#-documentation-index)

---

## 🏛 Overview & Architecture

`property-declaration-api` serves as the centralized backend service for land administration and property deed recording according to Cambodian legal and cadastral standards. It communicates with the admin frontend (`property-declaration-admin`) running on Next.js 16.

### Core Architectural Highlights
- **Global API Prefix:** `/api/v1`
- **Default Port:** `3003` (configurable via `PORT`)
- **Stateless Authentication:** HttpOnly cookie-based JWT access tokens (`access_token`) and secure refresh tokens (`refresh_token`) with rotation and family-based replay attack mitigation.
- **Prisma with PG Adapter:** Prisma 7 using `@prisma/adapter-pg` pool connection for optimized serverless PostgreSQL performance (Neon DB).
- **High-Speed Bulk Engine:** Custom PostgreSQL `TEMP TABLE` and `UNNEST` batch processing engine capable of processing 100,000+ parcel records in seconds.
- **Khmer Unicode Compatibility:** Full native support for Khmer scripts, numbers, and date formats across all JSON and text columns.

---

## ⚡ Key Features

1. **Authentication & Token Rotation**
   - HttpOnly cookie transport (XSS mitigation).
   - Refresh token rotation with cryptographic SHA-256 hashing.
   - Family-based token tracking; automatic revocation of all active sessions upon replay attack detection.

2. **Fine-Grained RBAC**
   - 4 built-in system roles: `SUPER_ADMIN`, `ADMIN`, `MODERATOR`, `VIEWER`.
   - 6 granular permissions: `READ_USERS`, `WRITE_USERS`, `DELETE_USERS`, `READ_DECLARATIONS`, `WRITE_DECLARATIONS`, `DELETE_DECLARATIONS`.
   - Method-level decorators (`@RequireRoles()`, `@RequirePermissions()`, `@CurrentUser()`).

3. **User Profile & Avatar Management**
   - Multi-role user creation, status toggling (`isActive`), and profile management.
   - Multer-powered image upload (`POST /api/v1/users/upload-avatar`) with 5 MB file size limit, MIME type verification, and static file serving via `/uploads`.

4. **Land Declarations & Cadastral Certificates**
   - Full CRUD for Cambodian land ownership transfer deeds (លិខិតប្រកាសផ្ទេរសិទ្ធិកាន់កាប់អចលនទ្រព្យ).
   - Cadastral Extract Certificates (តារាងសម្រង់វិញ្ញាបនប័ត្រសម្គាល់ម្ចាស់អចលនវត្ថុ - LMAP & HOUSE variants).
   - Dual-party (Husband & Wife) modeling for both Seller and Buyer parties.
   - Legal Entity (នីតិបុគ្គល) and Company Representative support.
   - 2-Witness System with dynamic age calculation.

5. **Inheritance Requests (ពាក្យសុំផ្ទេរសិទ្ធិកាន់កាប់អចលនទ្រព្យដោយទទួលមរតក)**
   - Manages deceased details, legal applicants, witnesses, children, and surviving relatives.
   - Integrated title deed and cadastral location metadata.

6. **Transfer Applications (ពាក្យសុំផ្ទេរសិទ្ធិកាន់កាប់អចលនទ្រព្យ)**
   - Official property transfer forms covering sale, donation, and co-owner share transfers.
   - Dynamic parcel characteristics, boundaries (North, South, East, West), sellers, buyers, and witnesses.
   - Automatic table schema self-healing on boot.

7. **Bulk Parcel Migration Engine**
   - High-performance Excel (`.xlsx`, `.xls`) and `.csv` parser using `ExcelJS`.
   - UNNEST batch updates (5,000 rows/batch) executing inside isolated database transactions.
   - Four distinct operation modes: `update`, `upsert`, `seed_old`, and `insert_new`.
   - Safe `dryRun` simulation mode returning detailed conflict, match, and timing diagnostics.

---

## 🛠 Tech Stack

| Technology | Version / Description |
|---|---|
| **Framework** | [NestJS 12](https://nestjs.com/) (TypeScript) |
| **Runtime** | Node.js (v20+ recommended) |
| **ORM** | [Prisma 7](https://www.prisma.io/) with `@prisma/adapter-pg` |
| **Database** | PostgreSQL (Neon serverless PostgreSQL) |
| **Authentication** | Passport.js, `@nestjs/jwt`, `bcryptjs` |
| **File Uploads** | Multer (`@nestjs/platform-express`) |
| **Spreadsheet Engine** | [ExcelJS 4.4](https://github.com/exceljs/exceljs) |
| **Validation** | `class-validator`, `class-transformer` |
| **Linter / Formatter** | [oxlint](https://oxc.rs/), Prettier |

---

## 📐 System Architecture

```
                                  +-------------------------------+
                                  |   Next.js Frontend (Admin)   |
                                  |    http://localhost:3000      |
                                  +---------------+---------------+
                                                  |
                                HTTP Cookies / REST API Calls
                                (Credentials: true, CORS allowed)
                                                  |
                                                  v
                     +---------------------------------------------------------+
                     |           NestJS 12 Application (Port 3003)             |
                     |                   Prefix: /api/v1                       |
                     +---------------------------------------------------------+
                     | - Global CookieParser                                   |
                     | - ValidationPipe (whitelist: true, transform: true)     |
                     | - Static Uploads Provider (/uploads)                    |
                     +---------------------------------------------------------+
                                                  |
        +------------------+----------------------+--------------------+--------------------+
        |                  |                      |                    |                    |
        v                  v                      v                    v                    v
  [AuthModule]       [UsersModule]       [DeclarationsModule]   [InheritanceModule]   [ParcelsModule]
  - JWT Strategy     - RBAC Guard        - Land Declarations    - Inheritance Forms   - Excel/CSV Parser
  - Token Rotation   - User CRUD         - LMAP & House Cad.    - Deceased/Heirs      - UNNEST Batches
  - HttpOnly Cookie  - Avatar Upload     - Pagination           - Pagination          - Temp Tables
        |                  |                      |                    |                    |
        +------------------+----------------------+--------------------+--------------------+
                                                  |
                                      Prisma 7 / PrismaPg Adapter
                                                  |
                                                  v
                               +-------------------------------------+
                               |    PostgreSQL (Neon Cloud DB)       |
                               |  - users, roles, permissions        |
                               |  - refresh_tokens (SHA-256)         |
                               |  - declarations, parcels            |
                               |  - inheritance_requests             |
                               |  - transfer_applications            |
                               +-------------------------------------+
```

---

## 📦 Modules & Domain Models

### 1. `AuthModule`
Handles credential validation, password hashing via `bcryptjs`, and issuing token pairs. Refresh tokens are never stored in plain text—only their SHA-256 hashes are persisted in the `refresh_tokens` table.

### 2. `UsersModule`
Provides complete user lifecycle operations guarded by `JwtAuthGuard` and `RbacGuard`. Supports assigning multiple roles per user, toggling user activity status, and uploading profile avatars to `./uploads/avatars`.

### 3. `DeclarationsModule`
Coordinates official declaration records. Each declaration stores JSON structures for `seller`, `buyer`, `husband`, `wife`, and `joint` (which includes cadastral details, witness data, and representative information).

### 4. `InheritanceRequestsModule`
Models estate distribution and inheritance deed requests. Tracks heirs, children, witnesses, deceased persons, title deed dates, and commune chief certifications.

### 5. `TransferApplicationsModule`
Manages general property transfers. Automatically ensures database table existence on module initialization and handles sellers, buyers, witnesses, parcel data, and property characteristics.

### 6. `ParcelsModule`
The specialized bulk update engine for parcel numbers. Allows administrators to upload large spreadsheets containing `old_parcel_number` and `new_parcel_number`, verify changes via dry run, and apply batch updates inside a single database transaction.

---

## 📡 API Reference

Base URL: `http://localhost:3003/api/v1`

### 1. Authentication (`/api/v1/auth`)

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `POST` | `/auth/register` | None | Register a new user and automatically log in (sets cookies). |
| `POST` | `/auth/login` | None | Authenticate with email/password (sets `access_token` & `refresh_token` cookies). |
| `POST` | `/auth/refresh` | Refresh Cookie | Rotate refresh token and issue new token pair. Detects replay attacks. |
| `POST` | `/auth/logout` | None | Invalidate active refresh token family and clear auth cookies. |
| `GET` | `/auth/me` | `JwtAuthGuard` | Return currently authenticated user profile, roles, and permissions. |

### 2. User Management (`/api/v1/users`)

| Method | Endpoint | Permission Required | Description |
|---|---|---|---|
| `GET` | `/users` | `READ_USERS` | List users with pagination (`page`, `limit`, `search`, `sortBy`, `order`). |
| `GET` | `/users/:id` | `READ_USERS` | Retrieve detailed user profile by ID. |
| `POST` | `/users` | `WRITE_USERS` | Create a new user with assigned roles and active status. |
| `POST` | `/users/upload-avatar` | `JwtAuthGuard` | Upload user avatar image (`multipart/form-data`, max 5 MB). |
| `PATCH` | `/users/:id` | `WRITE_USERS` | Update user details, roles, password, avatar, or active status. |
| `DELETE` | `/users/:id` | `DELETE_USERS` | Delete user record and revoke active sessions. |

### 3. Property Declarations (`/api/v1/declarations`)

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `GET` | `/declarations` | None / Public | Paginated list of land declarations with search filtering. |
| `GET` | `/declarations/:id` | None / Public | Retrieve full declaration by ID. |
| `POST` | `/declarations` | None / Public | Create new land declaration record. |
| `PATCH` | `/declarations/:id` | None / Public | Partial update of declaration parties, cadastral, or joint info. |
| `DELETE` | `/declarations/:id` | None / Public | Permanently remove a declaration. |

### 4. Inheritance Requests (`/api/v1/inheritance-requests`)

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `GET` | `/inheritance-requests` | None / Public | Paginated list of inheritance applications. |
| `GET` | `/inheritance-requests/:id` | None / Public | Get single inheritance request by ID. |
| `POST` | `/inheritance-requests` | None / Public | Create a new inheritance request record. |
| `PATCH` | `/inheritance-requests/:id` | None / Public | Partial update of deceased, applicants, witnesses, or plot. |
| `DELETE` | `/inheritance-requests/:id` | None / Public | Delete inheritance request. |

### 5. Transfer Applications (`/api/v1/transfer-applications`)

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `GET` | `/transfer-applications` | None / Public | Paginated list of transfer applications. |
| `GET` | `/transfer-applications/:id` | None / Public | Get transfer application details by ID. |
| `POST` | `/transfer-applications` | None / Public | Create new transfer application record. |
| `PATCH` | `/transfer-applications/:id` | None / Public | Update transfer application (upsert supported). |
| `DELETE` | `/transfer-applications/:id` | None / Public | Delete transfer application. |

### 6. Parcels Bulk Processing (`/api/v1/parcels`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/parcels/template-info` | Returns spreadsheet schema requirements, column headers, and options. |
| `POST` | `/parcels/bulk-update` | Upload Excel/CSV file to execute or simulate bulk parcel updates. |

#### Bulk Update Parameters (`POST /parcels/bulk-update`)
- **Headers:** `Content-Type: multipart/form-data`
- **File Field:** `file` (`.xlsx`, `.xls`, or `.csv` - max 50 MB)
- **Query / Form Parameters:**
  - `dryRun` (`boolean`, default: `false`): Run simulation without writing to DB.
  - `operation` (`string`, default: `'update'`): Mode to execute:
    - `'update'`: Update matching old parcel numbers with new parcel numbers.
    - `'upsert'`: Update existing records or insert new ones if not found.
    - `'seed_old'`: Insert old parcel numbers if they do not exist yet.
    - `'insert_new'`: Insert new parcel numbers directly.
  - `tableName` (`string`, default: `'parcels'`): Target SQL table name.
  - `columnName` (`string`, default: `'parcel_number'`): Target parcel number column.
  - `batchSize` (`number`, default: `5000`): Rows per SQL UNNEST batch (500–10000).

---

## 🔐 Role-Based Access Control (RBAC)

The system enforces hierarchical role-based permissions:

```
[SUPER_ADMIN] ──► Full system authority (Users, Roles, Declarations, Bulk operations)
      │
[ADMIN]       ──► Read/Write Users (no deletion), Read/Write Declarations
      │
[MODERATOR]   ──► Read Users, Read/Write Declarations
      │
[VIEWER]      ──► Read-only access to Declarations
```

### System Permissions Matrix

| Permission | SUPER_ADMIN | ADMIN | MODERATOR | VIEWER |
|---|:---:|:---:|:---:|:---:|
| `READ_USERS` | ✅ | ✅ | ✅ | ❌ |
| `WRITE_USERS` | ✅ | ✅ | ❌ | ❌ |
| `DELETE_USERS` | ✅ | ❌ | ❌ | ❌ |
| `READ_DECLARATIONS` | ✅ | ✅ | ✅ | ✅ |
| `WRITE_DECLARATIONS` | ✅ | ✅ | ✅ | ❌ |
| `DELETE_DECLARATIONS` | ✅ | ✅ | ❌ | ❌ |

---

## ⚙️ Environment Configuration

Create a `.env` file in the root of `property-declaration-api`:

```ini
# Application Port (defaults to 3003)
PORT=3003

# Node Environment
NODE_ENV=development

# PostgreSQL Connection String (Neon or Local PostgreSQL)
DATABASE_URL="postgresql://username:password@ep-sample-pooler.region.neon.tech/neondb?sslmode=require"

# JWT Secret for access/refresh signing (ensure strong secret in production)
JWT_SECRET="super-secure-production-jwt-secret-replace-in-env"
```

---

## 🗄 Database Setup & Migrations

The project uses Prisma 7 with a custom output location (`src/generated/prisma`).

```bash
# 1. Pull database schema from existing database
npx prisma db pull

# 2. Generate Prisma Client
npx prisma generate

# 3. Apply schema migrations
npx prisma migrate dev --name init

# 4. Seed database with initial roles, permissions, admin user, and sample declaration
npm run seed
```

### Default Seed Credentials
After running `npm run seed`:
- **Email:** `admin@example.com`
- **Password:** `Password123!`
- **Role:** `SUPER_ADMIN`

---

## 🚀 Installation & Running

```bash
# 1. Install dependencies
npm install

# 2. Run in development watch mode (starts on port 3003)
npm run start:dev

# 3. Build for production
npm run build

# 4. Run production build
npm run start:prod
```

---

## 🧹 Code Quality & Linting

The repository uses `oxlint` for high-speed, type-aware linting alongside Prettier:

```bash
# Run type-aware oxlint across src/ and test/
npm run lint

# Format codebase with Prettier
npm run format
```

---

## 📁 Project Directory Layout

```
property-declaration-api/
├── docs/                               # System documentation (PRD, PLAN, TASKS, README)
│   ├── README.md                       # Documentation index & guide
│   ├── PRD.md                          # Product Requirements Document (v2.0)
│   ├── PLAN.md                         # Implementation roadmap & milestones
│   └── TASKS.md                        # Granular task breakdown & tracking
├── prisma/
│   ├── migrations/                     # Prisma database migrations
│   ├── schema.prisma                   # Database domain models & PostgreSQL configuration
│   └── seed.ts                         # RBAC & initial data seeder
├── src/
│   ├── auth/                           # Authentication, token rotation & guards
│   │   ├── decorators/                 # @CurrentUser, @RequireRoles, @RequirePermissions
│   │   ├── guards/                     # JwtAuthGuard, RbacGuard
│   │   ├── strategies/                 # Passport JWT extraction from cookies
│   │   ├── auth.controller.ts          # Login, register, refresh, logout, me
│   │   ├── auth.service.ts             # Password hashing, token rotation, family logic
│   │   └── auth.types.ts               # AuthenticatedUser, JwtPayload, constants
│   ├── common/                         # Shared utilities & DTOs
│   │   └── pagination.dto.ts           # PaginationQueryDto, PaginatedResponse<T>
│   ├── declarations/                   # Land Declarations & Cadastral Certificates
│   │   ├── declarations.controller.ts  # CRUD endpoints
│   │   ├── declarations.service.ts     # Business logic & Prisma queries
│   │   ├── declarations.dto.ts         # Input validation DTOs
│   │   └── declarations.types.ts       # Domain types (Party, Person, Cadastral)
│   ├── generated/                      # Prisma generated client output
│   ├── inheritance-requests/           # Inheritance requests module
│   │   ├── inheritance-requests.controller.ts
│   │   ├── inheritance-requests.service.ts
│   │   ├── inheritance-requests.dto.ts
│   │   └── inheritance-requests.types.ts
│   ├── parcels/                        # High-speed bulk parcel update engine
│   │   ├── parcels.controller.ts       # Bulk upload & template info endpoints
│   │   ├── parcels.service.ts          # Temp table, UNNEST, ExcelJS processor
│   │   ├── parcels.dto.ts              # BulkUpdateDto validation
│   │   └── parcels.types.ts            # BulkUpdateReport, ParcelMappingRow
│   ├── prisma/                         # Prisma database service provider
│   │   ├── prisma.module.ts
│   │   └── prisma.service.ts           # Extended PrismaClient with @prisma/adapter-pg
│   ├── transfer-applications/          # Property transfer applications module
│   │   ├── transfer-applications.controller.ts
│   │   ├── transfer-applications.service.ts
│   │   ├── transfer-applications.dto.ts
│   │   └── transfer-applications.types.ts
│   ├── users/                          # User management & profile avatars
│   │   ├── users.controller.ts         # User CRUD & avatar upload endpoint
│   │   ├── users.service.ts            # User operations with multi-role support
│   │   └── users.dto.ts                # CreateUserDto, UpdateUserDto
│   ├── app.controller.ts               # Health/root controller
│   ├── app.module.ts                   # Root application module imports
│   ├── app.service.ts
│   └── main.ts                         # Bootstrap, CORS, cookie parser, prefix
├── uploads/                            # Statically served local upload storage
│   └── avatars/                        # User profile avatars
├── package.json                        # Scripts & dependencies
├── tsconfig.json                       # TypeScript compiler configuration
└── .env                                # Environment variables (ignored in git)
```

---

## 📚 Documentation Index

For detailed specifications, task tracking, and implementation roadmaps, visit the [`docs/`](./docs) directory:

- [Product Requirements Document (`docs/PRD.md`)](./docs/PRD.md)
- [Implementation Plan & Roadmap (`docs/PLAN.md`)](./docs/PLAN.md)
- [Granular Task Checklist (`docs/TASKS.md`)](./docs/TASKS.md)

---

## 📄 License

Internal proprietary software — All Rights Reserved.
