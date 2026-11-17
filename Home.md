# Sanctum Scan

### The open protocol for verified economic exchange

**Scan. Identify. Exchange. Verify. Coordinate. Flourish.**

Sanctum Scan is an Atlas Sanctum initiative exploring interoperable infrastructure for economic exchange. A QR code is the entry point—not the product. The system is intended to connect people, merchants, farmers, cooperatives, institutions, assets and communities through a common interface for resolving economic references, agreeing exchange terms, recording declarations, reviewing evidence and preserving accountable histories.

> **Documentation rule:** distinguish what is in the repository from what has been tested, deployed or proven in the real world. Merged code is not automatically production-ready; a recorded declaration is not independent proof; an internal settlement status is not a movement of funds.

## Start here

- [Project overview](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Project-Overview)
- [System architecture](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Architecture)
- [Exchange lifecycle and settlement](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Exchange-Lifecycle)
- [Trust, verification and provenance](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Trust-and-Provenance)
- [API reference](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/API-Reference)
- [Engineering roadmap](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Engineering-Roadmap)
- [Quality gates and testing](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Quality-Gates)
- [Security and privacy](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Security-and-Privacy)
- [Decision records](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Decision-Records)
- [Contributing](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Contributing)

## Repository

- **Source:** [qrpay-web-new-file-v5.7.0](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0)
- **Default branch:** `main`
- **Application:** Laravel 12 / PHP 8.2+
- **Current architecture:** a Laravel modular monolith. Sanctum Scan is a bounded domain module within an existing QRPay application, not a separately deployed microservice.
- **Project site:** [sanctum-scan-website.vercel.app](https://sanctum-scan-website.vercel.app/)
- **Parent initiative:** [Atlas Sanctum](https://atlassanctum.me)

## Implementation snapshot — 17 November 2026

The following is a repository snapshot, not a production-readiness certification.

| Area | Current evidence |
|---|---|
| Protocol foundations and economic exchange | M002–M011 capabilities are represented in the codebase and source documentation |
| Provenance export and offline consistency verifier | M012–M014 merged to `main` by [PR #20](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/pull/20) on 17 Nov 2026 |
| Manual buyer identity review | M015 merged by [PR #16](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/pull/16) |
| Settlement state machine | M016 merged by [PR #19](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/pull/19); records settlement state but does not move money |
| Deterministic verification gates | M017 implemented; workflow wired, first GitHub runner result still pending |
| Admin operator-surface hardening | M018 implemented; production middleware paths have focused tests |
| Payment-evidence versioning | M019 implemented; a buyer can submit a new evidence version after rejection without rewriting the old record |

Latest mainline snapshot recorded for this Wiki: [`e9cdf766`](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/commit/e9cdf766fc2ac43d8b1fab96b881b2b198099ed6), merged via PR #24.

### Verification evidence recorded in the repository

- `composer check`: **96 tests, 1,049 assertions, 1 skipped** (the MySQL-only concurrency test), green on SQLite in the recorded local run.
- G1, G2, G7 and G8 are recorded green; Pint passed on 32 changed PHP files.
- The MySQL 9.4 job sequence—migrations, route introspection, backfill down/up and settlement concurrency test—was recorded green locally.
- **Not yet established:** a green first GitHub Actions run of the full workflow, branch protection, or a production deployment. PHPStan/Larastan is deferred.

See [Quality gates](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Quality-Gates) for the evidence boundary.

## Non-negotiable boundaries

1. Sanctum Scan's current settlement slice does **not** debit or credit wallets, create financial ledger entries, call payment gateways or confirm external provider settlement.
2. `settled` is an authenticated administrator's recorded state after the required evidence and buyer-receipt conditions. It is not proof that funds moved.
3. Buyer/merchant statements, platform-admin reviews, independent institutional attestations and offline manifest checks are different evidence classes. Do not collapse them into a universal trust score.
4. Dispute evidence is private. Public scan surfaces must not expose private files, participant-only records or unnecessary personal data.
5. The inherited QRPay application still has legacy security risks. Sanctum Scan hardening does not imply that every legacy payment, webhook, admin or operational route is safe for production.

## Canonical source documents

The repository remains the authoritative home for code-level contracts and detailed engineering records:

- [README](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/README.md)
- [Architecture baseline](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/ARCHITECTURE.md)
- [Testing strategy](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/TESTING_STRATEGY.md)
- [Engineering status](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/ROADMAP-STATUS.md)
- [Engineering standards](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/ENGINEERING_STANDARDS.md)
- [API guides](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/tree/main/docs/api)
- [Decision records](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/tree/main/docs/decisions)
- [Risk register](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/RISK_REGISTER.md)

_Last reconciled against repository state on 17 November 2026. Recheck the main branch before using this snapshot for a release or institutional review._
