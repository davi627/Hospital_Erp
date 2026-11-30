# Kenya Hospital & Pharmacy ERP — Backend

ASP.NET Core modular monolith aligned with **FRD v2.1** (Clean Architecture, SQL Server, MediatR, Kafka-ready transactional outbox).

The Angular front end is maintained separately. This repository exposes versioned REST APIs documented with **Swagger**.

## Solution layout

```text
src/
  HospitalERP.Api/              HTTP host, Swagger, controllers (composition root)
  BuildingBlocks/
    HospitalERP.BuildingBlocks.Domain/
    HospitalERP.BuildingBlocks.Application/   MediatR, validation, module contracts
    HospitalERP.BuildingBlocks.Infrastructure/ EF Core, tenancy middleware, outbox entity
  Modules/                      One class library per bounded context (FRD Appendix A)
tests/
  HospitalERP.ArchitectureTests/
```

## Run locally

```powershell
dotnet restore HospitalERP.slnx
sqllocaldb start MSSQLLocalDB
dotnet ef database update --project src/BuildingBlocks/HospitalERP.BuildingBlocks.Infrastructure --startup-project src/HospitalERP.Api
dotnet run --project src/HospitalERP.Api
```

In **Development**, the API also runs pending EF migrations on startup. If LocalDB is stopped, start it with `sqllocaldb start MSSQLLocalDB` before `dotnet run`.

Open Swagger: `https://localhost:7xxx/swagger` (see console for the port).

### Authentication (email OTP + JWT)

1. Apply migrations, then run the API. On first run, bootstrap creates `admin@hospital.local` when `Bootstrap.Enabled` is true (see `appsettings.json`; change password before any shared environment).
2. `POST /api/v1/auth/login` with email + password → check logs for **OTP email** (development uses console logging).
3. `POST /api/v1/auth/otp/verify` with `challengeId` + 6-digit code → receive **access** and **refresh** tokens.
4. In Swagger, **Authorize** with `Bearer {accessToken}`.
5. **Admin invite:** `POST /api/v1/auth/invites` (requires `invite:write`) → user accepts via `POST /api/v1/auth/accept-invite`.

Permissions use `{resource}:read` and `{resource}:write` (e.g. `facility:read`, `patient:write`, `scheduling:write`). After the API adds new permission codes, **log in again** so the JWT includes them (`platform_admin` receives new codes on restart via the permission catalog seeder).

Authenticated requests resolve the tenant from the JWT `tenant_id` claim (middleware runs after authentication). Unauthenticated Swagger calls in Development may use the `X-Tenant-Id` header.

### Lookups (reference data)

Any authenticated user can call:

- `GET /api/v1/lookups/categories` — category keys (e.g. `patient.identifier-types`, `scheduling.triage-categories`).
- `GET /api/v1/lookups` — all coded dropdown values; `GET /api/v1/lookups?category={key}` — one group.

Tenant entity pickers still use list APIs: `GET /api/v1/facilities`, `GET /api/v1/roles`, `GET /api/v1/medication/products`, etc.

### Phase 1 (platform) — Swagger checklist

1. Log in as bootstrap admin (above).
2. `GET /api/v1/tenants` — demo tenant from bootstrap.
3. `GET /api/v1/roles`, `GET /api/v1/users` — RBAC admin surfaces.
4. `POST /api/v1/organizations` then `POST /api/v1/facilities` — legal entity + site under the tenant.

### Phase 2 (patient + scheduling) — Swagger checklist

1. Bearer token with `patient:write` / `scheduling:write` (bootstrap `platform_admin` after restart).
2. `POST /api/v1/patients` — register (optional identifiers/contacts; `unknownEmergency` for unidentified emergencies).
3. `GET /api/v1/patients?term=` and `GET /api/v1/patients/duplicate-candidates` — search and dedupe hints.
4. `GET /api/v1/patients/{id}` — full record with identifiers and contacts; `PATCH /api/v1/patients/{id}` — demographics update.
5. `POST /api/v1/patients/merge` — merge duplicate into survivor; `POST .../identifiers`, `.../contacts`, `.../consents`; `GET .../consents`.
6. `POST /api/v1/scheduling/appointments` or `POST /api/v1/scheduling/walk-ins` (requires a facility id; walk-in validates patient exists).
7. `GET /api/v1/scheduling/appointments` and `GET /api/v1/scheduling/queues` — day list and live queue board (`facilityId`, `status=Waiting`).
8. `POST /api/v1/scheduling/appointments/{id}/check-in` — optional auto queue ticket; `POST .../cancel` — cancel scheduled visit.
9. `POST /api/v1/scheduling/triage` — triage category, vitals, chief complaint.
10. `POST /api/v1/scheduling/queues/call-next` — highest-priority waiting ticket for a facility queue.

Writes emit rows in `audit.AuditEvents`.

### Phase 5 (billing) — Swagger checklist

1. Re-login for `billing:*` permissions.
2. `POST /api/v1/billing/tariffs` — e.g. `OPD_CONSULTATION` (consultation fee), `PHARMACY_GENERIC` fallback, or per-`medicineProductId` pharmacy prices.
3. Complete an OPD encounter or pharmacy dispense — draft bills may auto-create when tariffs exist.
4. `GET /api/v1/billing/bills?patientId=&status=Posted` — cashier worklist.
5. `POST /api/v1/billing/bills/{id}/post` then `POST .../payments` (Cash / Mpesa / Card).
6. Optional: manual `POST /api/v1/billing/bills` + `.../lines` for ad-hoc charges.

### Phase 4 (medication, inventory, pharmacy) — Swagger checklist

1. Re-login for `medication:*`, `inventory:*`, `pharmacy:*` permissions.
2. `POST /api/v1/medication/products` — add formulary items (code, form, strength).
3. `POST /api/v1/inventory/stock/receive` — receive stock at a facility; `POST .../adjust`, `.../transfer`; `GET /api/v1/inventory/movements`.
4. Complete Phase 3 through **issued** prescription (`GET /api/v1/clinical/prescriptions/{id}`).
5. `GET /api/v1/pharmacy/worklist` — issued Rx awaiting dispense.
6. `POST /api/v1/pharmacy/dispenses` — open dispense for prescription + facility.
7. `POST /api/v1/pharmacy/dispenses/{id}/lines` — map catalogue product, quantity (decrements stock).
8. `POST /api/v1/pharmacy/dispenses/{id}/complete` — close dispensing.
9. `GET /api/v1/inventory/stock?facilityId=` — verify on-hand balances.

### Phase 3 (OPD clinical) — Swagger checklist

1. Re-login after restart for `clinical:*` and `prescription:*` permissions.
2. Complete Phase 2 through triage; note `queueTicketId` from `GET /api/v1/scheduling/queues`.
3. `POST /api/v1/clinical/encounters` — start OPD encounter (`queueTicketId` moves ticket to `InConsultation`).
4. `POST /api/v1/clinical/patients/{patientId}/allergies` — record allergies; `GET` for active list before prescribing.
5. `POST /api/v1/clinical/encounters/{id}/notes` — SOAP note.
6. `POST /api/v1/clinical/encounters/{id}/diagnoses` — ICD-10 (one primary).
7. `POST /api/v1/clinical/encounters/{id}/orders` — lab/radiology/referral/procedure order stub.
8. `POST /api/v1/clinical/encounters/{id}/prescriptions` (optional `medicineProductId` per line) → `POST .../prescriptions/{id}/issue` (allergy check) → optional `POST .../cancel` or `.../amend` on drafts.
9. `POST /api/v1/clinical/encounters/{id}/complete` — completes encounter and linked queue ticket.
10. `GET /api/v1/clinical/encounters/{id}` — full chart snapshot for the visit.

### Password policy

Minimum 12 characters, maximum 128, with uppercase, lowercase, digit, and special character.

## Add a migration

```powershell
dotnet ef migrations add <Name> `
  --project src/BuildingBlocks/HospitalERP.BuildingBlocks.Infrastructure `
  --startup-project src/HospitalERP.Api `
  --output-dir Persistence/Migrations
```

## Module development pattern

1. Add domain entities under `Modules/<Name>/Domain`.
2. Add `IEntityTypeConfiguration<>` under `Infrastructure/Persistence`.
3. Add `DbSet<T>` extension methods on `HospitalErpDbContext` in the module (partials cannot span assemblies).
4. Register configurations in `<Name>Module.ConfigurePersistence`.
5. Add MediatR handlers in `Application` and thin controllers in `HospitalERP.Api`.

Do not reference another module’s `DbContext` or entities directly — use contracts or domain events (Kafka/outbox per FRD).

## Next implementation phases (FRD)

- **Phase 1 (done):** tenancy, identity (OTP/JWT/RBAC/invites), audit, organization hierarchy APIs, admin list endpoints.
- **Phase 2 (done):** patient registration, detail/update, search/dedupe; scheduling (appointments, check-in, queues, walk-in, triage).
- **Phase 3 (done):** OPD encounters, SOAP notes, diagnoses, allergies, orders, draft/issue prescriptions.
- **Phase 4 (done):** medicine catalogue, facility stock/receive, pharmacy worklist and dispense with stock decrement.
- **Module hardening (done):** identity role/facility membership APIs, patient merge/consent/identifiers, scheduling vitals + call-next, Rx catalogue link + cancel/amend + allergy guard, inventory adjust/transfer/movements, dispense↔Rx line validation, audit query API, integration outbox on key lifecycle events (`PatientRegistered`, `PatientMerged`, `PrescriptionIssued`, `PharmacyDispenseCompleted`).
- **Phase 5 (done):** tariffs, patient bills, post/pay, auto-charge from completed encounter (OPD tariff) and dispense.
- **MVP remainder:** diagnostics/lab (Phase 6), then claims/finance per FRD defer list.

## API versioning

All routes use `api/v1/...`. Breaking changes require a new API version and OpenAPI document.# Hospital_Erp
