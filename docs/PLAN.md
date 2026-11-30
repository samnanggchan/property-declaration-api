# Implementation Plan & Phased Roadmap (Admin & API)

## Property Declaration Management System

**Based on:** [PRD.md](./PRD.md) | [TASKS.md](./TASKS.md)  
**Last Updated:** 2026-11-30  
**Scope:** Frontend Admin (`property-declaration-admin`) + Backend API (`property-declaration-api`)  
**Current Phase:** Phase 2 & 3 Active (Full-Stack Production Hardening & Workflow Polish)

---

## 🏆 Completed Milestones (Production Ready) ✅

### 1. Authentication, RBAC & State Architecture
- [x] `FE` Glassmorphic login page with animated `ShineBorder` border and persistent "Remember Me".
- [x] `FE` Client-side `AuthGuard` protecting administrative routes and dispatching user credentials to Redux store.
- [x] `FE` Redux Toolkit setup with `authSlice`, `apiSlice`, and `baseQueryWithReauth` for silent, automatic token refresh on `401 Unauthorized`.
- [x] `BE` NestJS 12 + Prisma 7 backend configured with `@prisma/adapter-pg` pool connection on Neon PostgreSQL.
- [x] `BE` Global API routing prefix standardized on `/api/v1` (Port 3003).
- [x] `BE` Stateless authentication using secure HttpOnly cookies (`access_token`, `refresh_token`), eliminating browser localStorage XSS exposure.
- [x] `BE` Refresh token rotation with cryptographic SHA-256 database hashing and family-based replay attack mitigation.
- [x] `BE` Hierarchical RBAC system (`SUPER_ADMIN`, `ADMIN`, `MODERATOR`, `VIEWER`) and 6 granular permissions with `@RequireRoles()`, `@RequirePermissions()`, and `@CurrentUser()` decorators.

### 2. User & Team Administration
- [x] `FE` Dedicated Team Management page (`/team`) displaying staff accounts, role badges, and active/inactive status pills.
- [x] `FE` Modal dialog for creating new staff accounts with multi-role assignments.
- [x] `FE` Interactive profile avatar uploader seamlessly communicating with backend file upload endpoints.
- [x] `BE` Full User CRUD API (`GET /api/v1/users`, `GET /users/:id`, `POST /users`, `PATCH /users/:id`, `DELETE /users/:id`).
- [x] `BE` Multer avatar upload endpoint (`POST /api/v1/users/upload-avatar`) with 5 MB file size limit, MIME type verification, and disk storage to `./uploads/avatars`.
- [x] `BE` Static file delivery provider serving `./uploads` directory at `/uploads`.

### 3. Land Declarations & Cadastral Extract Certificates
- [x] `FE` Declarations management table (`/declarations`) with real-time search by certificate number and party name.
- [x] `FE` 6-tab modal editor (`NaturalPersonModal`) supporting General Information, Cadastral Details, Parties, Legal Entities & Witnesses, Document History, and Verification Seals.
- [x] `FE` Dual-party seller and buyer modeling (Husband & Wife) adhering to Cambodian property registration standards.
- [x] `FE` Authentic 2-page print document layout (`OfficialDeclarationDocument`) replicating official scanned Ministry paperwork.
- [x] `FE` Cadastral Extract Certificate viewer (`OfficialCadastralCertificate`) supporting both **LMAP** and **HOUSE** certificate variants.
- [x] `BE` Declarations CRUD API (`/api/v1/declarations`) with standardized `PaginationQueryDto` pagination, sorting, and search.

### 4. Final Sale Deed Physical Print Calibration (Form No. 6)
- [x] `FE` Standalone Final Sale Deed module (`/final-sale-deed`) for official Form No. 6 (លក់ផ្តាច់ - VENTE DEFINITIVE).
- [x] `FE` Exact physical paper styling for **195mm × 297mm** preprinted official stationery, with dual-mode support (`original` fillOnly vs standard `a4`).
- [x] `FE` Sub-millimeter coordinate layout for Seller, Buyer, middle title, sale price, taxes and fees (តែមប្រែ, ប្រគាប់ត្រា, រង្វាន់លិខិត, ប.ស.អ, បូករួម).
- [x] `FE` Civil Status 2-Column Table (ប្រអប់ទី ៣: តារាងអត្រានុកូលដ្ឋាន) rolled back and calibrated to exact preprinted dotted lines:
  - Row 1 (ឆ្នាំកំណើត): Label 18.5mm, Data 10.5mm, Divider at 29.0mm, Wife 23.0mm.
  - Row 2 (ឃុំ): Label 5.5mm, Data 23.5mm (ឫស្សីកែវ), Divider at 29.0mm, Wife 23.0mm.
  - Row 3 (ឪពុក): Label 7.0mm, Data 22.0mm (ជង់ ប៊ុនសួរ), Divider at 29.0mm, Wife 23.0mm.
  - Row 4 (ម្តាយ): Label 7.0mm, Data 22.0mm (លឹម សេរីចិន្តា), Divider at 29.0mm, Wife 23.0mm.
  - Rows 5–7 (សំបុត្រអាពាហ៍ពិពាហ៍លេខ, ចុះថ្ងៃ, ស្រុក).
- [x] `FE` Anti-clipping typography standards (`whitespace-nowrap`, `leading-normal`, `overflow-visible`) ensuring Khmer upper diacritics (` ិ `, ` ់ ` in `ជង់ វិទូរ`) and lower vowels (` ូ `) are never clipped.
- [x] `FE` Page 2 cadastral table, Cadastral Director certification statement, and bottom footer signatures (`top: 282.0mm`).

### 5. Inheritance Deed Requests Module
- [x] `FE` Inheritance request form (`/inheritance`) capturing title deed numbers, deceased individuals, legal heirs (`applicants`), witnesses, children, and relatives.
- [x] `FE` Official print document layout (`inheritance-request-print.tsx`) with relationship descriptions, dynamic Khmer numeral age calculations, and commune chief certification.
- [x] `BE` `InheritanceRequestsModule` with paginated CRUD API (`/api/v1/inheritance-requests`) storing JSON arrays for deceased and heirs.

### 6. Property Transfer Applications Module
- [x] `FE` Property transfer form (`/transfer-application`) capturing transfer causes (sale, donation, exchange, division), parcel characteristics, boundaries (North, South, East, West), and co-owner shares.
- [x] `FE` Authentic transfer deed print layout (`transfer-application-print.tsx` and `official-transfer-application.tsx`).
- [x] `BE` `TransferApplicationsModule` with paginated CRUD API (`/api/v1/transfer-applications`) and automatic table schema self-healing on boot.

### 7. High-Performance Bulk Parcel Processing Engine
- [x] `FE` Bulk parcel migration interface (`/parcels`) with drag-and-drop file uploader (`.xlsx`, `.xls`, `.csv`).
- [x] `FE` Real-time configuration controls: operation mode (`update`, `upsert`, `seed_old`, `insert_new`), custom table/column, batch size, and `dryRun` simulation toggle.
- [x] `FE` Interactive analytics report showing total processed rows, matches, conflicts, duplicates, and execution duration.
- [x] `BE` `ParcelsModule` with high-speed PostgreSQL `TEMP TABLE` and `UNNEST` batch processing engine capable of migrating 100,000+ rows in seconds (5,000 rows/batch).
- [x] `BE` Template structure guide endpoint (`GET /api/v1/parcels/template-info`).

### 8. Khmer Lunar Calendar Engine
- [x] `FE` Traditional Khmer lunar calendar calculator (`khmer-lunar-calendar.ts`) converting Gregorian dates into authentic Khmer lunar dates (ថ្ងៃ, ខែ, ឆ្នាំ, ស័ក, ព.ស., គ.ស.).
- [x] `FE` Reusable date card component (`khmer-calendar-input-card.tsx`).

---

## 🗺️ Phased Roadmap for Admin & API

```mermaid
graph TD
    P0[Phase 0: Security, RBAC & Core Architecture] -->|Completed| P1[Phase 1: Full-Stack Domain Modules & Forms]
    P1 -->|Completed| P2[Phase 2: Form No. 6 Calibration & Bulk Processing Engine]
    P2 -->|Active| P3[Phase 3: OpenAPI / Swagger, Rate Limiting & Health Probes]
    P3 --> P4[Phase 4: Audit Trails, State Machine Workflows & Digital Attachments]
    P4 --> P5[Phase 5: Production Containerization, CI/CD & End-to-End Testing]
```

---

## 🚀 Active & Upcoming Implementation Phases

### Phase 3: API Documentation, Throttling & Health Probes (Current Active Phase)

#### 3.1 OpenAPI / Swagger API Documentation
- **Objective**: Provide interactive, auto-generated documentation for all 6 API modules.
- **Backend Tasks**:
  - Install `@nestjs/swagger` and initialize Swagger UI at `/api/v1/docs`.
  - Add `@ApiTags()`, `@ApiOperation()`, and `@ApiResponse()` across all controllers.
  - Document cookie authentication scheme so engineers can test endpoints interactively.
- **Frontend Benefit**: Enables easy inspection of request/response payloads when building new admin screens.

#### 3.2 Rate Limiting & Brute-Force Protection
- **Objective**: Protect authentication endpoints against credential stuffing and brute-force attacks.
- **Backend Tasks**:
  - Add `@nestjs/throttler` to `AppModule`.
  - Apply strict limit on `POST /api/v1/auth/login` (5 requests / minute per IP).
  - Apply strict limit on `POST /api/v1/auth/register` (3 requests / minute per IP).
  - Apply general limit on public read endpoints (120 requests / minute).

#### 3.3 System Health & Database Diagnostics
- **Objective**: Standardized health check endpoint for uptime monitoring and Kubernetes/Docker health checks.
- **Backend Tasks**:
  - Implement `GET /api/v1/health` returning server timestamp, uptime, memory usage, and database ping latency.

---

### Phase 4: Audit Trails, State Machine Workflows & Attachments (Scheduled)

#### 4.1 Enterprise Audit Trail & Mutation Logging
- **Objective**: Track every administrative change made to property records for legal compliance.
- **Backend Tasks**:
  - Create `audit_logs` model in Prisma (`userId`, `action`, `entity`, `entityId`, `changes`, `createdAt`).
  - Implement NestJS interceptor to auto-capture create, update, and delete mutations.
  - Build `GET /api/v1/audit-logs` endpoint with entity and date range filters.
- **Frontend Tasks**:
  - Build an Audit Log Viewer page in `property-declaration-admin` displaying change diffs and user timestamps.

#### 4.2 Document Status Workflow & State Machine
- **Objective**: Formalize the approval pipeline for land titles and transfer applications.
- **Flow**: `DRAFT` ──► `SUBMITTED` ──► `UNDER_REVIEW` ──► `APPROVED` / `REJECTED`
- **Backend Tasks**:
  - Add `status` enum field to Declarations and Transfer Applications.
  - Create status transition endpoints guarded by `ADMIN` or `SUPER_ADMIN` roles.
- **Frontend Tasks**:
  - Status badges, Kanban or timeline view, and action buttons on declaration details.

#### 4.3 Scanned Document Attachments
- **Objective**: Store physical scanned documents (National IDs, Cadastral Deeds, Family Books).
- **Backend Tasks**:
  - Create `attachments` model in Prisma linked to declarations.
  - Multi-file upload endpoint supporting PDFs and high-resolution images.
- **Frontend Tasks**:
  - File upload dropzone in `NaturalPersonModal` with thumbnail previews and download actions.

---

### Phase 5: Production Deployment, CI/CD & Automated Testing (Scheduled)

#### 5.1 End-to-End & Unit Testing
- **Backend**: Unit tests for `AuthService` token rotation, `ParcelsService` UNNEST engine, and controller integration tests.
- **Frontend**: Component tests for `NaturalPersonModal`, `FinalSaleDeedPrint`, and E2E login-to-print workflows using Playwright.

#### 5.2 Containerization & DevOps
- **Docker**: Production-ready multi-stage Dockerfiles for both `property-declaration-admin` and `property-declaration-api`.
- **Docker Compose**: Unified `docker-compose.yml` for running frontend, backend, and PostgreSQL locally.
- **CI/CD Pipeline**: GitHub Actions workflow running linting (`oxlint`), TypeScript verification, build, and automated tests on pull requests.

---

## 📊 Summary Phase Timeline

| Phase | Core Milestone | Subsystem | Status | Priority |
|---|---|---|:---:|:---:|
| **Phase 0** | Security, RBAC & Cookie Token Rotation | Admin + API | ✅ Complete | 🔴 CRITICAL |
| **Phase 1** | Declarations, Users & Avatar Uploads | Admin + API | ✅ Complete | 🟠 HIGH |
| **Phase 2** | Form No. 6 Calibration & Bulk Parcel Engine | Admin + API | ✅ Complete | 🟠 HIGH |
| **Phase 3** | Swagger Docs, Rate Limiting & Health Checks | Backend API | 🟡 In Progress | 🟠 HIGH |
| **Phase 4** | Audit Trail, Lifecycles & Attachments | Admin + API | 📋 Scheduled | 🟡 MEDIUM |
| **Phase 5** | Containerization, CI/CD & E2E Testing | Admin + API | 📋 Scheduled | 🟡 MEDIUM |
