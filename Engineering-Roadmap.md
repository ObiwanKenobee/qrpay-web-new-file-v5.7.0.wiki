# Engineering Roadmap and Status

**Snapshot date: 17 November 2026**

## Status vocabulary

| Status | Meaning |
|---|---|
| **Planned** | Agreed scope; implementation has not started |
| **In progress** | Work exists on a branch but is not yet integrated |
| **Implemented** | Code path is integrated; this label alone makes no test or deployment claim |
| **Verified** | Named automated tests or commands have executed successfully, with evidence and a commit context |
| **Retired** | Intentionally removed; a superseding decision is linked |

A green local run and a green GitHub Actions run are different claims. A successful merge is not proof of a production deployment or real-world pilot.

## Integrated capability history

| Milestone | Capability | Integration evidence |
|---|---|---|
| M002–M007 | Scan references, resource registry, exchange lifecycle, disputes and private evidence foundations | In the repository's mainline history and API/architecture documentation |
| M008–M011 | Verifier institutions, mandates, attestations, governance, revisions and reassessment | Mainline source and decision records |
| M012–M014 | Participant provenance export, offline verifier and consistency hardening | Merged by [PR #20](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/pull/20) on 17 Nov 2026; validation/deployment claims must still follow named test evidence |
| M015 | Manual buyer identity review and optional acceptance gate | Merged by [PR #16](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/pull/16) |
| M016 | Separate settlement state machine, no movement of funds | Merged by [PR #19](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/pull/19) |
| M017 | Deterministic verification gates | Implemented in mainline; workflow wired; first GitHub run pending |
| M018 | Admin operator-surface hardening | Implemented; production middleware paths covered by focused feature tests |
| M019 | Versioned payment evidence and rejection resubmission | Implemented; evidence history is append-only |

The M017–M019 engineering-hardening records were integrated with [PR #24](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/pull/24).

## Current verification snapshot

The current engineering records report:

- `composer check`: 96 tests, 1,049 assertions, 1 skipped (MySQL-only concurrency), green on SQLite in the recorded local run;
- conflict-marker and PHP-syntax checks green;
- Composer validation/dependency-audit gate recorded green under its reviewed advisory allowlist;
- Pint passed on the 32 changed PHP files;
- MySQL 9.4 migration, route-introspection, backfill down/up and concurrency sequence green locally;
- first GitHub Actions execution of the updated workflow and branch protection remain outstanding;
- PHPStan/Larastan is deferred.

See the [M017 record](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/M017-verification-gates.md), [M018 record](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/M018-operator-surface-hardening.md), [M019 record](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/M019-evidence-versioning.md) and [QODOR-002 plan](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/QODOR-002-plan.md).

## Next engineering priorities

1. **Close the CI evidence gap:** execute the updated workflow on GitHub, inspect every job, fix runner-only failures, then enable branch protection with required checks.
2. **Reconcile documentation:** update legacy README and architecture-roadmap status references that still describe M012–M014 as pending; ensure the M017–M019 engineering sequence is not confused with older product-roadmap proposals using the same numbers.
3. **Address inherited P1 security risks before a live financial pilot:** prioritise webhook authenticity, public operational endpoints, identity-bound push-token issuance and default-deny admin authorisation. Track each fix and regression test.
4. **Only then select a narrow pilot workflow:** validate participant demand and the end-to-end merchant/buyer process without adding money movement until separate financial controls and provider authorisation are reviewed.

## Roadmap-numbering warning

Older material in `README.md` and `docs/architecture/roadmap.md` assigns M017–M019 to future wallet integration, agricultural traceability and cooperative exchange. The newer QODOR engineering records use M017–M019 for deterministic gates, operator hardening and evidence versioning. These are two different numbering tracks that require a documented renumbering/reconciliation. Until then, use the dated `docs/engineering/M017-*`, `M018-*` and `M019-*` records for the recent engineering work, and do not treat older future-scope entries as implemented.

## Long-term product directions (not implemented by the current slice)

- provider-backed wallet settlement and reconciliation;
- agricultural batch traceability events;
- cooperative/group exchange and authority model;
- offline-aware, replay-resistant transaction intent;
- privacy-preserving economic intelligence aggregates;
- versioned developer SDK and open protocol package;
- independent outcome verification and regenerative impact measurement.

These need separate scope, ADRs, tests, legal/security review and evidence. They are not implied by the QR scan, resource registry or current exchange module.

## Canonical source

[Engineering roadmap status](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/ROADMAP-STATUS.md)
