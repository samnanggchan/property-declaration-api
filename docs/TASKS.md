# Property Declaration System — Unified Task Checklist (Admin & API)

**Based on:** [PRD.md](./PRD.md) | [PLAN.md](./PLAN.md)  
**Last Updated:** 2026-11-30  
**Scope:** Frontend Admin (`property-declaration-admin`) + Backend API (`property-declaration-api`)  
**Current Status:** Phases 0, 1 & 2 Completed ✅ | Phase 3 In Progress 🟡

> Legend: ⬜ Not started | 🟡 In progress | ✅ Done / Verified in Codebase | ❌ Blocked  
> Subsystem Tags: `FE` = Frontend Admin (`property-declaration-admin`) | `BE` = Backend API (`property-declaration-api`)

---

## 🏆 Completed Milestones (Verified in Codebase) ✅

### 1. Authentication, State & Security Architecture
- [x] `FE` Glassmorphic Login page with animated `ShineBorder` border and persistent "Remember Me" ([`app/login/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/login/page.tsx))
- [x] `FE` Client-side `AuthGuard` protecting administrative routes ([`components/auth-guard.tsx`](file:///d:/David/New-System/property-declaration-admin/components/auth-guard.tsx))
- [x] `FE` Redux Toolkit store with `authSlice`, `apiSlice`, and `ReduxProvider` ([`lib/redux/`](file:///d:/David/New-System/property-declaration-admin/lib/redux/))
- [x] `FE` Silent, automatic token refresh interceptor on 401 Unauthorized ([`lib/redux/api/baseQueryWithReauth.ts`](file:///d:/David/New-System/property-declaration-admin/lib/redux/api/baseQueryWithReauth.ts))
- [x] `FE` RTK Query authentication client endpoints ([`lib/redux/api/authApi.ts`](file:///d:/David/New-System/property-declaration-admin/lib/redux/api/authApi.ts))
- [x] `BE` NestJS 12 + Prisma 7 backend configured with `@prisma/adapter-pg` pool connection on Neon PostgreSQL ([`src/prisma/prisma.service.ts`](file:///d:/David/New-System/property-declaration-api/src/prisma/prisma.service.ts))
- [x] `BE` Global route prefixing standardized on `/api/v1` (Port 3003) in [`src/main.ts`](file:///d:/David/New-System/property-declaration-api/src/main.ts)
- [x] `BE` Stateless authentication using secure HttpOnly cookies (`access_token`, `refresh_token`), eliminating browser localStorage XSS exposure ([`src/auth/auth.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/auth/auth.controller.ts))
- [x] `BE` Refresh token rotation with SHA-256 database hashing and family-based replay attack mitigation ([`src/auth/auth.service.ts`](file:///d:/David/New-System/property-declaration-api/src/auth/auth.service.ts))
- [x] `BE` Hierarchical RBAC system (`SUPER_ADMIN`, `ADMIN`, `MODERATOR`, `VIEWER`) and 6 granular permissions with `@RequireRoles()`, `@RequirePermissions()`, and `@CurrentUser()` decorators ([`src/auth/decorators/`](file:///d:/David/New-System/property-declaration-api/src/auth/decorators/))
- [x] `BE` Whitelisted CORS configuration with credentials support for Next.js frontend in [`src/main.ts`](file:///d:/David/New-System/property-declaration-api/src/main.ts)

### 2. User & Team Management
- [x] `FE` Team management view displaying staff accounts, role badges, and active/inactive status pills ([`app/team/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/team/page.tsx))
- [x] `FE` Create user modal dialog with multi-role assignment
- [x] `FE` Interactive profile avatar uploader integrating with backend upload endpoint
- [x] `FE` RTK Query users client endpoints (`list`, `get`, `create`, `update`, `delete`, `uploadAvatar`) in [`lib/redux/api/usersApi.ts`](file:///d:/David/New-System/property-declaration-admin/lib/redux/api/usersApi.ts)
- [x] `BE` Full User CRUD API (`GET /api/v1/users`, `GET /users/:id`, `POST /users`, `PATCH /users/:id`, `DELETE /users/:id`) in [`src/users/users.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/users/users.controller.ts)
- [x] `BE` Multer avatar upload endpoint (`POST /api/v1/users/upload-avatar`) with 5 MB file size limit, MIME type verification, and disk storage to `./uploads/avatars` ([`src/users/users.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/users/users.controller.ts))
- [x] `BE` Static file delivery provider serving `./uploads` directory at `/uploads` in [`src/main.ts`](file:///d:/David/New-System/property-declaration-api/src/main.ts)
- [x] `BE` Guard user management routes with `JwtAuthGuard`, `RbacGuard`, and user permissions

### 3. Land Declarations & Cadastral Extract Certificates
- [x] `FE` Declarations CRUD management table with search and pagination controls ([`components/declarations-view.tsx`](file:///d:/David/New-System/property-declaration-admin/components/declarations-view.tsx))
- [x] `FE` 6-tab modal editor supporting General Info, Cadastral Details, Parties, Representatives/Witnesses, Document History, and Verification Seals ([`components/natural-person-modal.tsx`](file:///d:/David/New-System/property-declaration-admin/components/natural-person-modal.tsx))
- [x] `FE` Dual-party seller and buyer modeling (Husband & Wife) adhering to Cambodian property registration standards
- [x] `FE` Authentic 2-page print layout matching official scanned Ministry paperwork ([`components/official-declaration-document.tsx`](file:///d:/David/New-System/property-declaration-admin/components/official-declaration-document.tsx))
- [x] `FE` Cadastral Extract Certificate viewer supporting both **LMAP** and **HOUSE** certificate variants ([`components/official-cadastral-certificate.tsx`](file:///d:/David/New-System/property-declaration-admin/components/official-cadastral-certificate.tsx))
- [x] `BE` Declarations CRUD API (`/api/v1/declarations`) with standardized `PaginationQueryDto` pagination, sorting, and search ([`src/declarations/`](file:///d:/David/New-System/property-declaration-api/src/declarations/))
- [x] `BE` Zero unhandled floating promises in declarations controller (verified with oxlint)

### 4. Final Sale Deed Physical Print Calibration (Form No. 6)
- [x] `FE` Standalone Final Sale Deed module ([`app/final-sale-deed/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/final-sale-deed/page.tsx))
- [x] `FE` Comprehensive form editor for Form No. 6 ([`components/final-sale-deed-form.tsx`](file:///d:/David/New-System/property-declaration-admin/components/final-sale-deed-form.tsx))
- [x] `FE` Authentic print engine for **195mm × 297mm** preprinted official stationery, with dual-mode support (`original` fillOnly vs standard `a4`) in [`components/final-sale-deed-print.tsx`](file:///d:/David/New-System/property-declaration-admin/components/final-sale-deed-print.tsx)
- [x] `FE` Sub-millimeter coordinate layout for Seller, Buyer, middle title, sale price, taxes and fees (តែមប្រែ, ប្រគាប់ត្រា, រង្វាន់លិខិត, ប.ស.អ, បូករួម)
- [x] `FE` Calibrated Civil Status Table (ប្រអប់ទី ៣: តារាងអត្រានុកូលដ្ឋាន) to exact physical preprinted dotted lines:
  - Row 1 (ឆ្នាំកំណើត): Label 18.5mm, Data 10.5mm, Divider at 29.0mm, Wife 23.0mm
  - Row 2 (ឃុំ): Label 5.5mm, Data 23.5mm (ឫស្សីកែវ), Divider at 29.0mm, Wife 23.0mm
  - Row 3 (ឪពុក): Label 7.0mm, Data 22.0mm (ជង់ ប៊ុនសួរ), Divider at 29.0mm, Wife 23.0mm
  - Row 4 (ម្តាយ): Label 7.0mm, Data 22.0mm (លឹម សេរីចិន្តា), Divider at 29.0mm, Wife 23.0mm
  - Rows 5–7 (សំបុត្រអាពាហ៍ពិពាហ៍លេខ, ចុះថ្ងៃ, ស្រុក)
- [x] `FE` Typography standards (`whitespace-nowrap`, `leading-normal`, `overflow-visible`) ensuring Khmer upper diacritics (` ិ `, ` ់ ` in `ជង់ វិទូរ`) and lower vowels (` ូ `) are never clipped
- [x] `FE` Page 2 cadastral table, Cadastral Director certification statement, and bottom footer signatures (`top: 282.0mm`)

### 5. Inheritance Deed Requests Module
- [x] `FE` Inheritance request form ([`app/inheritance/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/inheritance/page.tsx) and [`components/inheritance-request-form.tsx`](file:///d:/David/New-System/property-declaration-admin/components/inheritance-request-form.tsx))
- [x] `FE` Official print document layout ([`components/inheritance-request-print.tsx`](file:///d:/David/New-System/property-declaration-admin/components/inheritance-request-print.tsx))
- [x] `FE` TypeScript definitions in [`lib/inheritance-request-types.ts`](file:///d:/David/New-System/property-declaration-admin/lib/inheritance-request-types.ts)
- [x] `BE` `InheritanceRequestsModule` with paginated CRUD API (`/api/v1/inheritance-requests`) in [`src/inheritance-requests/`](file:///d:/David/New-System/property-declaration-api/src/inheritance-requests/)
- [x] `BE` Domain model in Prisma: `inheritance_requests`

### 6. Property Transfer Applications Module
- [x] `FE` Property transfer form ([`app/transfer-application/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/transfer-application/page.tsx) and [`components/transfer-application-form.tsx`](file:///d:/David/New-System/property-declaration-admin/components/transfer-application-form.tsx))
- [x] `FE` Authentic transfer deed print layout ([`components/transfer-application-print.tsx`](file:///d:/David/New-System/property-declaration-admin/components/transfer-application-print.tsx) and [`components/official-transfer-application.tsx`](file:///d:/David/New-System/property-declaration-admin/components/official-transfer-application.tsx))
- [x] `FE` TypeScript definitions in [`lib/transfer-application-types.ts`](file:///d:/David/New-System/property-declaration-admin/lib/transfer-application-types.ts)
- [x] `BE` `TransferApplicationsModule` with paginated CRUD API (`/api/v1/transfer-applications`) in [`src/transfer-applications/`](file:///d:/David/New-System/property-declaration-api/src/transfer-applications/)
- [x] `BE` Automated schema self-healing on module startup (`ensureTable()`)

### 7. High-Performance Bulk Parcel Processing Engine
- [x] `FE` Bulk parcel migration interface with drag-and-drop file uploader ([`app/parcels/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/parcels/page.tsx))
- [x] `FE` Real-time configuration controls: operation mode (`update`, `upsert`, `seed_old`, `insert_new`), custom table/column, batch size, and `dryRun` simulation toggle
- [x] `FE` Interactive analytics report showing total processed rows, matches, conflicts, duplicates, and execution duration
- [x] `BE` `ParcelsModule` with high-speed PostgreSQL `TEMP TABLE` and `UNNEST` batch processing engine capable of migrating 100,000+ rows in seconds ([`src/parcels/parcels.service.ts`](file:///d:/David/New-System/property-declaration-api/src/parcels/parcels.service.ts))
- [x] `BE` Ingestion of `.xlsx`, `.xls`, and `.csv` files via `ExcelJS`
- [x] `BE` Template structure guide endpoint (`GET /api/v1/parcels/template-info`)
- [x] `BE` Cleaned up unused imports in parcels DTOs

### 8. Additional Administrative Features & Engines
- [x] `FE` Executive Dashboard with summary cards, Recharts interactive area chart, and recent declarations table ([`app/dashboard/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/dashboard/page.tsx))
- [x] `FE` Cadastral Information System ledger viewer ([`app/cis/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/cis/page.tsx))
- [x] `FE` Required documents checklist and guide ([`app/required-document/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/required-document/page.tsx))
- [x] `FE` Traditional Khmer lunar calendar calculator engine ([`lib/khmer-lunar-calendar.ts`](file:///d:/David/New-System/property-declaration-admin/lib/khmer-lunar-calendar.ts)) and picker ([`components/khmer-calendar-input-card.tsx`](file:///d:/David/New-System/property-declaration-admin/components/khmer-calendar-input-card.tsx))
- [x] `FE` Internationalization structure with Khmer (`km.json`) and English (`en.json`) locale files in [`lib/i18n/`](file:///d:/David/New-System/property-declaration-admin/lib/i18n/)
- [x] `BE` Neon PostgreSQL database seeder populating roles, permissions, default Super Admin, and sample declaration ([`prisma/seed.ts`](file:///d:/David/New-System/property-declaration-api/prisma/seed.ts))
- [x] `BE` Zero TypeScript compilation errors and zero oxlint errors across all 44 backend source files

---

## 🟡 Phase 3: API Documentation, Throttling & Health (Active Phase)

### 3.1 — OpenAPI / Swagger Documentation
- [ ] `BE` Install `@nestjs/swagger` package
- [ ] `BE` Configure Swagger document builder in `src/main.ts` served at `/api/v1/docs`
- [ ] `BE` Add `@ApiTags()` across all 6 controllers
- [ ] `BE` Add `@ApiOperation()` and `@ApiResponse()` descriptions to all endpoints
- [ ] `BE` Add `@ApiProperty()` annotations to input DTOs
- [ ] `BE` Document cookie-based authentication scheme for interactive Swagger testing

### 3.2 — Rate Limiting & Brute-Force Protection
- [ ] `BE` Install `@nestjs/throttler` package
- [ ] `BE` Configure ThrottlerModule in `src/app.module.ts`
- [ ] `BE` Apply strict limiter to `POST /api/v1/auth/login` (5 requests / min per IP)
- [ ] `BE` Apply strict limiter to `POST /api/v1/auth/register` (3 requests / min per IP)
- [ ] `BE` Apply standard limiter across public read routes (120 requests / min)

### 3.3 — Health & Readiness Diagnostics
- [ ] `BE` Create dedicated `HealthController` at `GET /api/v1/health`
- [ ] `BE` Add database connection ping using `PrismaService.$queryRaw`
- [ ] `BE` Return memory usage, uptime, and server timestamp

---

## 📋 Phase 4: Audit Trails & Advanced Lifecycles (Scheduled)

### 4.1 — Audit Logging
- [ ] `BE` Create `audit_logs` model in `prisma/schema.prisma`
- [ ] `BE` Implement audit logging interceptor for state mutations
- [ ] `BE` Expose `GET /api/v1/audit-logs` endpoint with pagination and date range filters
- [ ] `FE` Build Audit Log Viewer page in `property-declaration-admin`

### 4.2 — State Machine Workflow
- [ ] `BE` Add `status` enum (`DRAFT`, `SUBMITTED`, `UNDER_REVIEW`, `APPROVED`, `REJECTED`) to declarations and transfer applications
- [ ] `BE` Add status transition endpoints with role-based authorization
- [ ] `FE` Add status badges, Kanban/timeline view, and approval buttons to admin UI

### 4.3 — Physical Document Attachments
- [ ] `BE` Add `attachments` relational table linked to declarations
- [ ] `BE` Configure multi-file upload for scanned deed paper and ID cards
- [ ] `FE` Build file upload dropzone in `NaturalPersonModal`

---

## 🗂 Complete Cross-Project File Reference

### 1. Frontend Admin (`property-declaration-admin`)

| Screen / Feature | Page File | Component Form / Viewer | Print Document Component | Types File |
|---|---|---|---|---|
| **Login** | [`app/login/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/login/page.tsx) | `components/ui/shine-border.tsx` | — | `lib/types.ts` |
| **Dashboard** | [`app/dashboard/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/dashboard/page.tsx) | `components/chart-area-interactive.tsx`<br>`components/section-cards.tsx` | — | — |
| **Declarations** | [`app/declarations/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/declarations/page.tsx) | `components/declarations-view.tsx`<br>`components/natural-person-modal.tsx` | `components/official-declaration-document.tsx`<br>`components/official-cadastral-certificate.tsx` | `lib/types.ts` |
| **Final Sale Deed** | [`app/final-sale-deed/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/final-sale-deed/page.tsx) | `components/final-sale-deed-form.tsx` | `components/final-sale-deed-print.tsx` | `lib/final-sale-deed-types.ts` |
| **Inheritance** | [`app/inheritance/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/inheritance/page.tsx) | `components/inheritance-request-form.tsx` | `components/inheritance-request-print.tsx` | `lib/inheritance-request-types.ts` |
| **Transfers** | [`app/transfer-application/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/transfer-application/page.tsx) | `components/transfer-application-form.tsx` | `components/transfer-application-print.tsx`<br>`components/official-transfer-application.tsx` | `lib/transfer-application-types.ts` |
| **Parcels Bulk** | [`app/parcels/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/parcels/page.tsx) | `components/data-table.tsx` | — | — |
| **Team Management** | [`app/team/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/team/page.tsx) | `components/nav-user.tsx` | — | `lib/redux/api/usersApi.ts` |
| **CIS Ledger** | [`app/cis/page.tsx`](file:///d:/David/New-System/property-declaration-admin/app/cis/page.tsx) | `components/cis-ledger-table.tsx`<br>`components/cis-date-fill.tsx` | — | — |
| **Calendar Picker** | — | `components/khmer-calendar-input-card.tsx`<br>`components/ui/khmer-date-input.tsx` | — | `lib/khmer-lunar-calendar.ts` |

### 2. Backend API (`property-declaration-api`)

| Module | Controller | Service | Types / DTOs | Database Model |
|---|---|---|---|---|
| **Auth** | [`src/auth/auth.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/auth/auth.controller.ts) | [`src/auth/auth.service.ts`](file:///d:/David/New-System/property-declaration-api/src/auth/auth.service.ts) | [`src/auth/auth.types.ts`](file:///d:/David/New-System/property-declaration-api/src/auth/auth.types.ts)<br>[`src/auth/auth.dto.ts`](file:///d:/David/New-System/property-declaration-api/src/auth/auth.dto.ts) | `refresh_tokens`<br>`users_roles`<br>`roles_permissions` |
| **Users** | [`src/users/users.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/users/users.controller.ts) | [`src/users/users.service.ts`](file:///d:/David/New-System/property-declaration-api/src/users/users.service.ts) | [`src/users/users.dto.ts`](file:///d:/David/New-System/property-declaration-api/src/users/users.dto.ts) | `users`<br>`roles`<br>`permissions` |
| **Declarations** | [`src/declarations/declarations.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/declarations/declarations.controller.ts) | [`src/declarations/declarations.service.ts`](file:///d:/David/New-System/property-declaration-api/src/declarations/declarations.service.ts) | [`src/declarations/declarations.types.ts`](file:///d:/David/New-System/property-declaration-api/src/declarations/declarations.types.ts)<br>[`src/declarations/declarations.dto.ts`](file:///d:/David/New-System/property-declaration-api/src/declarations/declarations.dto.ts) | `declarations` |
| **Inheritance** | [`src/inheritance-requests/inheritance-requests.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/inheritance-requests/inheritance-requests.controller.ts) | [`src/inheritance-requests/inheritance-requests.service.ts`](file:///d:/David/New-System/property-declaration-api/src/inheritance-requests/inheritance-requests.service.ts) | [`src/inheritance-requests/inheritance-requests.types.ts`](file:///d:/David/New-System/property-declaration-api/src/inheritance-requests/inheritance-requests.types.ts)<br>[`src/inheritance-requests/inheritance-requests.dto.ts`](file:///d:/David/New-System/property-declaration-api/src/inheritance-requests/inheritance-requests.dto.ts) | `inheritance_requests` |
| **Transfers** | [`src/transfer-applications/transfer-applications.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/transfer-applications/transfer-applications.controller.ts) | [`src/transfer-applications/transfer-applications.service.ts`](file:///d:/David/New-System/property-declaration-api/src/transfer-applications/transfer-applications.service.ts) | [`src/transfer-applications/transfer-applications.types.ts`](file:///d:/David/New-System/property-declaration-api/src/transfer-applications/transfer-applications.types.ts)<br>[`src/transfer-applications/transfer-applications.dto.ts`](file:///d:/David/New-System/property-declaration-api/src/transfer-applications/transfer-applications.dto.ts) | `transfer_applications` |
| **Parcels** | [`src/parcels/parcels.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/parcels/parcels.controller.ts) | [`src/parcels/parcels.service.ts`](file:///d:/David/New-System/property-declaration-api/src/parcels/parcels.service.ts) | [`src/parcels/parcels.types.ts`](file:///d:/David/New-System/property-declaration-api/src/parcels/parcels.types.ts)<br>[`src/parcels/parcels.dto.ts`](file:///d:/David/New-System/property-declaration-api/src/parcels/parcels.dto.ts) | `parcels` |
| **Database** | — | [`src/prisma/prisma.service.ts`](file:///d:/David/New-System/property-declaration-api/src/prisma/prisma.service.ts) | [`prisma/schema.prisma`](file:///d:/David/New-System/property-declaration-api/prisma/schema.prisma)<br>[`prisma/seed.ts`](file:///d:/David/New-System/property-declaration-api/prisma/seed.ts) | PostgreSQL (Neon) |
| **Common** | [`src/app.controller.ts`](file:///d:/David/New-System/property-declaration-api/src/app.controller.ts) | [`src/app.service.ts`](file:///d:/David/New-System/property-declaration-api/src/app.service.ts) | [`src/common/pagination.dto.ts`](file:///d:/David/New-System/property-declaration-api/src/common/pagination.dto.ts) | — |
