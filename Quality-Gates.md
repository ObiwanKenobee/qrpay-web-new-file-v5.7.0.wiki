# Quality Gates and Testing

## Single entry point

Run the repository's standard verification command before proposing a change:

```bash
composer check
```

For fast mechanical checks while iterating:

```bash
SKIP_TESTS=1 composer check
```

Use the exact scripts and workflow in the current branch; do not replace the standard entry point with a hand-picked subset of feature tests.

## CI gates

| Gate | Purpose | Implementation |
|---|---|---|
| G1 | Detect committed merge-conflict markers | `tools/check-conflict-markers.php` |
| G2 | PHP syntax checks on tracked non-Blade PHP files | `tools/check-php-syntax.php` |
| G3 | Full PHPUnit suite | `vendor/bin/phpunit` via `composer check` |
| G4 | MySQL schema/backfill/concurrency validation | MySQL CI job, including migration fresh, route-introspection fixture, backfill down/up and concurrency test |
| G5 | Route registry integrity | Unique route names, resolvable controller actions, middleware checks and `route:list --json` smoke |
| G6 | Static analysis | PHPStan/Larastan deferred; not currently a passing gate |
| G7 | Composer integrity and dependency audit | Strict Composer validation and reviewed advisory allowlist |
| G8 | Changed-file formatting | Laravel Pint `--test` on changed PHP files |

## Evidence recorded as of 17 November 2026

The engineering notes report:

- `composer check`: 96 tests, 1,049 assertions and one skipped MySQL-only concurrency test; green on SQLite;
- G1: 1,950 tracked text files clean in the post-M019 run;
- G2: 966 tracked non-Blade PHP files clean in the post-M019 run;
- G7: Composer validation/audit check recorded green with an advisory allowlist;
- G8: 32 changed PHP files pass Pint;
- a local MySQL 9.4 run passed migrations, route introspection (1,347 routes), backfill down/up and settlement concurrency (one test, six assertions).

**Outstanding:** the first GitHub Actions runner result for the updated workflow and branch protection. Do not describe the workflow as green in GitHub until the actual run is inspected.

## Change-level test expectations

For changes that affect a state transition or privileged endpoint, include tests for:

- allowed and rejected state/actor combinations;
- participant ownership and cross-account access denial;
- authentication and production middleware behaviour;
- append-only event creation and transactional consistency;
- duplicate submission and concurrent update behaviour where relevant;
- migration `up` and `down` behaviour on MySQL when schema semantics differ from SQLite;
- privacy projections and excluded fields;
- integrity verification and tampering cases for files/manifests.

## Reporting a verification result

A trustworthy engineering note should identify:

1. the exact commit or branch tested;
2. the command or named test class/method;
3. test count, assertion count, skips and failures;
4. environment and database engine;
5. whether the result ran locally or on GitHub Actions;
6. any allowlists, deferred gates or known limitations.

Do not convert “wired”, “authored”, “merged” or “passes locally” into “green in CI”.

## Source documents

- [M017 — Deterministic verification gates](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/M017-verification-gates.md)
- [M018 — Operator-surface hardening](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/M018-operator-surface-hardening.md)
- [M019 — Settlement evidence versioning](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/M019-evidence-versioning.md)
- [Testing strategy](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/TESTING_STRATEGY.md)
- [CI workflow](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/.github/workflows/sanctum-scan-php-lint.yml)
