# System Architecture

## Current architectural shape

Sanctum Scan is implemented as a bounded domain module inside a Laravel modular monolith. The repository also contains a substantial pre-existing QRPay commerce application. The two areas share the host runtime and database, but Sanctum Scan has its own service layer, models, migrations, routes and feature tests.

```mermaid
flowchart TB
    ACTORS[Buyers / Merchants / Administrators / Verifiers]
    ROUTES[Laravel web and API routes]
    CTRL[Sanctum Scan controllers]
    SVC[Sanctum Scan domain services]
    DB[(sanctum_scan_* tables)]
    SHARED[(Shared users, merchants and admins)]
    PRIVATE[Private evidence storage]
    LEGACY[Legacy QRPay wallets, transactions and gateways]

    ACTORS --> ROUTES --> CTRL --> SVC
    SVC --> DB
    SVC --> SHARED
    SVC --> PRIVATE
    LEGACY -. separate financial boundary .- DB
```

The dashed relationship is a deliberate boundary: Sanctum Scan's current M002–M019 scope does not move funds or write legacy wallet/transaction records.

## Technology currently identified

| Layer | Current repository evidence |
|---|---|
| Language | PHP `^8.2` |
| Framework | Laravel `12.72.0` in the recorded lockfile |
| API authentication | Laravel Passport (`api`, `merchant_api` and `agent_api` guards) |
| Database | MySQL is the production-template target; tests also use SQLite |
| Tests | PHPUnit 11 |
| Style | Laravel Pint |
| Frontend | Vite 3, Bootstrap 5, Sass and Axios in the host application |

Do not confuse installed packages with active architecture. The architecture baseline records Laravel Sanctum as installed but not used to protect the current routes; Passport is the active API guard mechanism.

## Domain boundaries

### Controllers

Controllers should validate the transport request, identify the authenticated actor, enforce participant scoping and delegate domain operations. Avoid putting state-machine rules or multi-step transaction logic into controllers.

### Services

`app/Services/SanctumScan/` owns domain transitions, transaction boundaries, row locking, append-only event recording and evidence-integrity rules. New business invariants should be enforced here rather than relying only on UI behaviour.

### Models and database

Sanctum Scan persistence is grouped under `SanctumScan` models and `sanctum_scan_*` tables. Migrations establish relationships to selected host identities. Important event, review, attestation and evidence history should remain append-only.

### Routes and actor surfaces

Routes are split across public web, buyer API, merchant API and administrator surfaces. Public scan resolution is read-only. Buyer, merchant, administrator and verifier actions have distinct authentication and authorisation expectations.

## Key request entry points

| Surface | Entry point |
|---|---|
| Public web scan | `GET /scan/{reference}` |
| Public scan API | `GET /api/sanctum/v1/scan/{reference}` |
| Buyer API | `/api/user/sanctum/...` |
| Merchant API | `/merchant-api/merchant/sanctum/...` |
| Admin operations | Configured admin route prefix; see `routes/admin.php` and API guides |

Use the route registry and current API guides rather than assuming every route from an older document still exists.

## Data-flow overview

1. A client scans or receives an opaque reference.
2. The public resolver identifies the referenced object without exposing the underlying secret token.
3. An authenticated participant performs an allowed action on an exchange or evidence record.
4. A domain service checks actor, state, expiry, participant ownership and current prerequisites.
5. The database transaction writes the new record and its append-only event atomically.
6. Read projections expose only the data permitted to that actor.
7. Administrative or independent review is represented separately from the original participant declaration.

## Important non-goals

- No Sanctum Scan microservice deployment is established by this repository.
- No PostgreSQL, Redis, Kubernetes, React Native or distributed-ledger architecture should be claimed as the current runtime merely because it appears in the product vision.
- No Sanctum Scan settlement operation currently moves money.

## Canonical technical reference

- [ARCHITECTURE.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/ARCHITECTURE.md)
- [Testing strategy](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/TESTING_STRATEGY.md)
- [Engineering standards](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/ENGINEERING_STANDARDS.md)
- [Sanctum Scan services](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/tree/main/app/Services/SanctumScan)
- [Sanctum Scan API routes](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/routes/api/api.php)
