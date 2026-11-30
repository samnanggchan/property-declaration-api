# Product Requirements Document (PRD)

## Property Declaration Management System (ប្រព័ន្ធគ្រប់គ្រងលិខិតប្រកាស និងផ្ទេរសិទ្ធិកាន់កាប់អចលនទ្រព្យ)

**Version:** 2.1 (Full-Stack Unified)  
**Last Updated:** 2026-11-30  
**Scope:** Frontend Admin (`property-declaration-admin`) + Backend API (`property-declaration-api`)  
**Status:** In Active Production & Continuous Enhancement

---

## 1. Executive Summary & Purpose

The **Property Declaration Management System** is a mission-critical full-stack platform built to digitize, manage, print, and process official land and property ownership transfer instruments in accordance with the regulatory standards of the Kingdom of Cambodia (Ministry of Land Management, Urban Planning and Construction).

The system consists of two tightly integrated sub-projects:
1. **Admin Frontend (`property-declaration-admin`)**: Next.js 16 (App Router) + React 19 + Redux Toolkit (RTK Query) + TailwindCSS 4 + shadcn/ui.
2. **Backend API (`property-declaration-api`)**: NestJS 12 + TypeScript + Prisma 7 + PostgreSQL (Neon Cloud) with global `/api/v1` prefix.

### Core Business Objectives
- **Standardized Legal Form Generation**: Produce authentic, print-ready Cambodian legal documents including Land Transfer Declarations, Cadastral Extract Certificates (LMAP & HOUSE), Final Sale Deeds (លក់ផ្តាច់ - Form No. 6), Inheritance Requests (ផ្ទេរមរតក), and Title Transfer Applications.
- **Physical Stationery Alignment**: Exact millimeter calibration to support direct feeding of preprinted official government stationery (195mm × 297mm) into physical printers (`fillOnly` mode), as well as standard full-page A4 printing.
- **High-Throughput Parcel Renumbering**: Capability to bulk migrate 100,000+ cadastral parcel numbers via Excel/CSV spreadsheets within seconds.
- **Security & RBAC**: Transparent cookie-based authentication, token rotation with replay detection, and multi-role user governance.
- **Bilingual & Khmer Unicode Native**: Flawless Khmer typography rendering preventing diacritic clipping on complex scripts (` ិ `, ` ់ `, ` ូ `).

---

## 2. Target Users & Permissions Matrix

### 2.1 User Personas

| Role | Target User Persona | Primary Responsibilities |
|---|---|---|
| **`SUPER_ADMIN`** | System Administrator / Cadastral Director | Full system authority: user lifecycle, role delegation, bulk parcel updates, system configuration, all document operations. |
| **`ADMIN`** | Land Office Cadastral Officer | Staff user management (create, update, activate/deactivate), review and approval of all land declarations and deeds. |
| **`MODERATOR`** | Legal Clerks & Registry Staff | Drafting, editing, searching, and printing official property declarations, inheritance deeds, and transfer forms. |
| **`VIEWER`** | External Auditors / Inspectors | Read-only access to browse declarations, view ledger logs, and print audit reports. |

### 2.2 Permissions Matrix

| Granular Permission | `SUPER_ADMIN` | `ADMIN` | `MODERATOR` | `VIEWER` |
|---|:---:|:---:|:---:|:---:|
| `READ_USERS` | ✅ | ✅ | ✅ | ❌ |
| `WRITE_USERS` | ✅ | ✅ | ❌ | ❌ |
| `DELETE_USERS` | ✅ | ❌ | ❌ | ❌ |
| `READ_DECLARATIONS` | ✅ | ✅ | ✅ | ✅ |
| `WRITE_DECLARATIONS` | ✅ | ✅ | ✅ | ❌ |
| `DELETE_DECLARATIONS` | ✅ | ✅ | ❌ | ❌ |

---

## 3. Full-Stack System Architecture

```
+-----------------------------------------------------------------------------------------+
|                               Next.js 16 Admin Frontend                                 |
|                             (Port 3000 | App Router)                                    |
|                                                                                         |
|  [Pages]                                                                                |
|  ├── /login                  (Glassmorphism + ShineBorder Animation + Remember Me)      |
|  ├── /dashboard              (Summary Metrics, ChartAreaInteractive, Recent Table)      |
|  ├── /declarations           (DeclarationsView CRUD + 6-Tab NaturalPersonModal)         |
|  ├── /final-sale-deed        (FinalSaleDeedForm + Form No. 6 195x297mm Preprinted Print)|
|  ├── /inheritance            (InheritanceRequestForm + Heirs/Deceased Print Layout)     |
|  ├── /transfer-application   (TransferApplicationForm + Boundaries/Shares Print Layout) |
|  ├── /parcels                (Excel/CSV Drag-Drop Bulk Update + DryRun Diagnostics)     |
|  ├── /team                   (Staff Users Table + Multi-Role Modal + Avatar Uploader)   |
|  ├── /cis                    (Cadastral Information System Ledger Viewer)               |
|  └── /required-document      (Official Transfer Requirements Checklist)                 |
|                                                                                         |
|  [State & Networking]                                                                   |
|  ├── Redux Toolkit Store (`authSlice`, `apiSlice`)                                      |
|  ├── RTK Query API Clients (`authApi`, `usersApi`, `baseQueryWithReauth`)              |
|  └── Khmer Lunar Calendar Engine (`khmer-lunar-calendar.ts`)                            |
+--------------------------------------------+--------------------------------------------+
                                             |
                         HTTP Cookies / REST API (/api/v1)
                         (credentials: true, SameSite: strict)
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
|                                 NestJS 12 Backend API                                   |
|                             (Port 3003 | Prefix: /api/v1)                               |
|                                                                                         |
|  [Core Middleware & Providers]                                                          |
|  ├── CookieParser, Global ValidationPipe (whitelist: true, transform: true)             |
|  ├── Static Asset Provider (`/uploads` -> `./uploads`)                                  |
|  └── Whitelisted CORS (`http://localhost:3000`, `http://127.0.0.1:3000`)                |
|                                                                                         |
|  [API Modules]                                                                          |
|  ├── AuthModule              (HttpOnly JWTs, SHA-256 Refresh Rotation, Family Replay)  |
|  ├── UsersModule             (User CRUD, Multi-Roles, Status Toggle, Multer Avatars)   |
|  ├── DeclarationsModule      (Land Deeds, LMAP/HOUSE Cadastral, Dual-Party Parties)     |
|  ├── InheritanceRequestsModule (Estate Deceased, Applicants, Offspring, Witnesses)       |
|  ├── TransferApplicationsModule (Property Transfers, Causes, Boundaries, Co-Owners)     |
|  ├── ParcelsModule           (PostgreSQL TEMP TABLE + UNNEST High-Speed Batch Engine)   |
|  └── PrismaModule            (@prisma/adapter-pg Connection Pool)                       |
+--------------------------------------------+--------------------------------------------+
                                             |
                                  SQL Queries / Mutations
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
|                             PostgreSQL Database (Neon Cloud)                            |
|                                                                                         |
|  - `users`, `roles`, `permissions`, `users_roles`, `roles_permissions`                  |
|  - `refresh_tokens` (SHA-256 hashed token rotation records with family tracking)        |
|  - `declarations` (Official land declarations with JSON party/cadastral attributes)     |
|  - `inheritance_requests` (Estate requests with JSON deceased/heirs/witness arrays)     |
|  - `transfer_applications` (Transfer records with JSON property/boundary attributes)    |
|  - `parcels` (Indexed parcel registry supporting high-speed migration)                  |
+-----------------------------------------------------------------------------------------+
```

---

## 4. Frontend Subsystem Specifications (`property-declaration-admin`)

### 4.1 Authentication & Security (`/login`)
- **Visual Design**: Modern glassmorphic card with animated `ShineBorder` border effect.
- **Form Controls**: Email input, password with visibility toggle, "Remember Me" preference, and interactive sign-in button with loading spinner.
- **Session Governance**: Uses `authApi.login` dispatching token cookies; authenticated state is synced into `authSlice`.
- **Client Route Guard (`auth-guard.tsx`)**: Intercepts protected routes, redirects unauthenticated requests to `/login`, and prevents unauthorized access while tokens refresh.
- **Automatic Silent Re-authentication**: `baseQueryWithReauth` intercepts `401 Unauthorized` responses and silently requests a new access token via `POST /api/v1/auth/refresh`.

### 4.2 Executive Dashboard (`/dashboard`)
- **Metric Cards (`section-cards.tsx`)**: Live cards displaying Total Declarations, Monthly Transfers, Active Cadastral Records, and Pending Reviews.
- **Interactive Chart (`chart-area-interactive.tsx`)**: Recharts area visualization allowing users to filter trends by 3-month, 30-day, or 7-day intervals.
- **Recent Declarations Table (`data-table.tsx`)**: Paginated overview with certificate numbers, party names, locations, and direct links to print preview.

### 4.3 Property Declarations Management (`/declarations`)
- **Data Table View (`declarations-view.tsx`)**: Search by certificate number or party name, date filters, view modal, print preview modal, and delete confirmation dialogs.
- **6-Tab Modal Editor (`natural-person-modal.tsx`)**:
  - *Tab 1: General Info* — Certificate number, province, khan, sangkat, village.
  - *Tab 2: Cadastral Details* — Parcel number, sheet number, area, boundaries, land type.
  - *Tab 3: Parties (ភាគី)* — Dual-party Husband & Wife for both Seller and Buyer parties.
  - *Tab 4: Legal Entities & Witnesses* — Company name, registered address, dedicated 1-person company representative, and 2-witness form.
  - *Tab 5: Document Details* — Possession source, acquisition dates, encumbrances.
  - *Tab 6: Notes & Verification* — Cadastral remarks and official seals.
- **Official Print Layouts**:
  - `OfficialDeclarationDocument`: 2-page scanned deed replica matching Ministry of Land Management standards.
  - `OfficialCadastralCertificate`: Cadastral extract certificate supporting **LMAP** and **HOUSE** document variants.

### 4.4 Final Sale Deed Module (`/final-sale-deed`)
- **Purpose**: Specialized standalone module for authentic **Final Sale Deed (លក់ផ្តាច់ - VENTE DEFINITIVE - Form No. 6)**.
- **Paper Dimensions**: Strictly calibrated for **195mm × 297mm** preprinted official stationery, with fallback to standard A4 (210mm × 297mm).
- **Print Modes**:
  - `original` (`fillOnly: true`): Invisibility masking on all static backgrounds, lines, and preprinted headings so only user-entered data prints precisely onto pre-manufactured stationery.
  - `a4` (`fillOnly: false`): Complete layout with all border lines, headers, and seals for blank paper printing.
- **Calibrated Coordinate Layout**:
  - *Header & Sellers* (`top: 50.0mm` – `85.0mm`): Dual seller lines, identity cards (`IdCardStacked`), capacity notes.
  - *Middle Title*: "សុខចិត្តព្រមលក់ផ្តាច់ឥតមានសង្កត់អ្វីឡើយ"
  - *Buyer Section* (`top: 116.0mm` – `138.0mm`): Buyer name, age, nationality, address, identity card, capacity text.
  - *Civil Status Table* (ប្រអប់ទី ៣: តារាងអត្រានុកូលដ្ឋាន):
    - Row 1 (ឆ្នាំកំណើត): Label 18.5mm, Husband value 10.5mm, Divider at 29.0mm, Wife value 23.0mm.
    - Row 2 (ឃុំ): Label 5.5mm, Husband value 23.5mm (ឫស្សីកែវ), Divider at 29.0mm, Wife value 23.0mm.
    - Row 3 (ឪពុក): Label 7.0mm, Husband value 22.0mm (ជង់ ប៊ុនសួរ), Divider at 29.0mm, Wife value 23.0mm.
    - Row 4 (ម្តាយ): Label 7.0mm, Husband value 22.0mm (លឹម សេរីចិន្តា), Divider at 29.0mm, Wife value 23.0mm.
    - Rows 5–7 (សំបុត្រអាពាហ៍ពិពាហ៍លេខ, ចុះថ្ងៃ, ស្រុក).
  - *Sale Price & Tax Fees* (`top: 219.0mm` – `280.0mm`): Total price in Khmer words and riel numerals, stamp duty (តែមប្រែ), tax seal fees (ប្រគាប់ត្រា), and receipt signatures.
  - *Page 2 Cadastral Table & Signatures*: Parcel table (sheet, area, type, boundaries), Cadastral Director certification, witness statements, and bottom footer signatures (`top: 282.0mm`).

### 4.5 Inheritance Requests Module (`/inheritance`)
- **Form Interface (`inheritance-request-form.tsx`)**: Input controls for title deed numbers, deceased person records, legal applicants, certifying witnesses, surviving children, and relatives.
- **Authentic Print Layout (`inheritance-request-print.tsx`)**: Renders official Khmer inheritance certificate with dynamic age calculation, relationship descriptions, and commune chief sign-off.
- **Backend Sync**: Directly integrated with backend `/api/v1/inheritance-requests`.

### 4.6 Property Transfer Applications (`/transfer-application`)
- **Form Interface (`transfer-application-form.tsx`)**: Captures transfer causes (sale, inheritance, gift, donation, division), parcel characteristics, boundaries (North, South, East, West), co-owner shares, and party details.
- **Print Layout (`transfer-application-print.tsx`)**: Full Khmer official transfer deed layout with signature and thumbprint blocks.
- **Backend Sync**: Connected to `/api/v1/transfer-applications`.

### 4.7 Bulk Parcel Management (`/parcels`)
- **Interface**: Drag-and-drop file uploader supporting `.xlsx`, `.xls`, and `.csv` files up to 50 MB.
- **Options**: `dryRun` simulation toggle, custom table/column selector, batch size (500–10,000), and operational modes (`update`, `upsert`, `seed_old`, `insert_new`).
- **Interactive Report**: Real-time diagnostic summary cards showing Total Processed Rows, Matches, Conflicts, Duplicates, and Execution Duration (ms).

### 4.8 Staff User Management (`/team`)
- **Staff Table**: Lists all system users, avatars, email, active/inactive badges, role pills (`SUPER_ADMIN`, `ADMIN`, etc.).
- **User Dialog**: Create staff accounts with multi-role selection and default password.
- **Avatar Upload**: Interactive file uploader uploading images directly to backend `/api/v1/users/upload-avatar`.
- **Role Assignment & Deletion**: Edit roles in-place or soft-delete user accounts with confirmation dialog.

### 4.9 Khmer Lunar Calendar & Typography Engine
- **Engine (`khmer-lunar-calendar.ts`)**: Automatic translation of Gregorian dates to traditional Cambodian lunar calendar formats (e.g., ថ្ងៃចន្ទ ៥កើត ខែមិគសិរ ឆ្នាំរោង ឆស័ក ព.ស. ២៥៦៨).
- **Interactive Component (`khmer-calendar-input-card.tsx`)**: Reusable calendar picker for deed generation.
- **Diacritic Clipping Prevention**: Rigorous CSS standards (`leading-normal`, `whitespace-nowrap`, `overflow-visible`) guaranteeing Khmer upper diacritics (` ិ `, ` ់ `) and lower vowels (` ូ `) are never truncated or clipped.

---

## 5. Backend Subsystem Specifications (`property-declaration-api`)

### 5.1 Authentication Module (`src/auth/`)
- `POST /api/v1/auth/register`: Creates user with default `VIEWER` role and sets HttpOnly cookies.
- `POST /api/v1/auth/login`: Validates bcrypt password hash, issues access token (TTL: 7 days) and refresh token (TTL: 14 days).
- `POST /api/v1/auth/refresh`: Reads incoming refresh token cookie, checks against SHA-256 hash in DB, revokes old token, issues new token pair. If a revoked token is reused, revokes the entire `familyId` token family.
- `POST /api/v1/auth/logout`: Revokes token family and clears cookies.
- `GET /api/v1/auth/me`: Returns profile, active roles, and permissions of the authenticated user.

### 5.2 Users Module (`src/users/`)
- `GET /api/v1/users`: Paginated list of users (`page`, `limit`, `search`, `sortBy`, `order`). Requires `READ_USERS`.
- `GET /api/v1/users/:id`: Single user profile by ID. Requires `READ_USERS`.
- `POST /api/v1/users`: Create user with assigned roles and `isActive` flag. Requires `WRITE_USERS`.
- `POST /api/v1/users/upload-avatar`: Multer file interceptor storing images to `./uploads/avatars`.
- `PATCH /api/v1/users/:id`: Partial update of user email, password, avatar, roles, and status. Requires `WRITE_USERS`.
- `DELETE /api/v1/users/:id`: Delete user record. Requires `DELETE_USERS`.

### 5.3 Declarations Module (`src/declarations/`)
- `GET /api/v1/declarations`: Paginated list with search on certificate number and location.
- `GET /api/v1/declarations/:id`: Get full declaration record.
- `POST /api/v1/declarations`: Create new declaration.
- `PATCH /api/v1/declarations/:id`: Partial update of party details, cadastral specifications, or joint info.
- `DELETE /api/v1/declarations/:id`: Delete declaration.

### 5.4 Inheritance Requests Module (`src/inheritance-requests/`)
- `GET /api/v1/inheritance-requests`: Paginated list of inheritance applications.
- `GET /api/v1/inheritance-requests/:id`: Get single inheritance record.
- `POST /api/v1/inheritance-requests`: Create new inheritance request.
- `PATCH /api/v1/inheritance-requests/:id`: Update deceased, heirs, or witness arrays.
- `DELETE /api/v1/inheritance-requests/:id`: Delete inheritance record.

### 5.5 Transfer Applications Module (`src/transfer-applications/`)
- `GET /api/v1/transfer-applications`: Paginated list of transfer applications.
- `GET /api/v1/transfer-applications/:id`: Get transfer application record.
- `POST /api/v1/transfer-applications`: Create transfer application.
- `PATCH /api/v1/transfer-applications/:id`: Partial update / upsert.
- `DELETE /api/v1/transfer-applications/:id`: Delete transfer application.

### 5.6 Parcels Module (`src/parcels/`)
- `GET /api/v1/parcels/template-info`: Ingestion guide for spreadsheets.
- `POST /api/v1/parcels/bulk-update`: High-speed batch processor using `PoolClient`, session `TEMP TABLE`, and `UNNEST` queries (5,000 rows/batch). Supports `dryRun`, `update`, `upsert`, `seed_old`, and `insert_new` modes.

---

## 6. Non-Functional Requirements & Compliance

| Domain | Requirement Specification |
|---|---|
| **Typography & Fonts** | Full native support for Khmer Unicode using Battambang, Moul, and Khmer OS fonts with zero glyph clipping. |
| **Print Accuracy** | Sub-millimeter coordinate precision for 195mm × 297mm preprinted Form No. 6 stationery and standard A4 sheets. |
| **Throughput & Speed** | Sub-150ms response for standard CRUD endpoints; sub-3000ms for 100k-row parcel bulk updates. |
| **Browser Compatibility** | Google Chrome, Microsoft Edge, Mozilla Firefox, Apple Safari (latest 2 versions). |
| **Security Standards** | HttpOnly SameSite: strict cookies, SHA-256 hashed refresh tokens, bcrypt salt rounds: 12, zero plain-text secrets in git. |
| **Database Pool** | Neon serverless PostgreSQL with pooled connections via `@prisma/adapter-pg`. |
