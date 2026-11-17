# Contributing to Sanctum Scan

## Before starting work

1. Read the [project overview](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Project-Overview) and [architecture](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/wiki/Architecture).
2. Inspect the current `main` branch, relevant service, route, model, migration and tests.
3. Read the applicable API guide, ADR and risk-register entry.
4. State the change as one reviewable capability with an explicit non-goal and definition of done.

## Engineering conventions

- Keep Sanctum Scan domain rules inside `app/Services/SanctumScan/` where practical.
- Keep controllers focused on request validation, actor resolution, access scoping and response mapping.
- Use explicit actor guards and participant ownership checks.
- Enforce state transitions in one authoritative service/state machine, not in UI code or arbitrary status updates.
- Record important events and governance decisions append-only.
- Keep evidence private and verify its digest at controlled access points.
- Avoid direct coupling to legacy wallet/transaction tables. Any future financial integration needs a separate ADR and control review.
- Preserve existing QRPay behaviour unless the approved change explicitly alters it.

## Required verification

Run:

```bash
composer check
```

Also run targeted tests for the changed domain, and confirm any relevant MySQL migration or concurrency gate. Review Pint output for changed PHP files. Do not disable middleware in a test that is intended to prove production authorisation behaviour.

## Documentation expectations

For a stateful or security-relevant change, update the relevant:

- API guide under `docs/api/`;
- decision record (ADR);
- engineering milestone note;
- `FEATURE_MAP.md` and roadmap/status record where applicable;
- tests and risk register.

Use the project status vocabulary consistently: Planned, In progress, Implemented, Verified and Retired. Report local checks separately from GitHub Actions checks.

## Pull request checklist

- [ ] Scope and non-goals are explicit.
- [ ] Existing behaviour and compatibility impact are described.
- [ ] Actor authorization and participant scoping are tested.
- [ ] State transitions and append-only events are covered.
- [ ] Migration `up`/`down` and MySQL differences are considered.
- [ ] Private data and evidence are not exposed in public projections or logs.
- [ ] `composer check` and relevant targeted tests have executed.
- [ ] Pint passes for changed PHP files.
- [ ] API guide, ADR and milestone status match the code.
- [ ] Verification claims cite the exact command, tests, environment and commit.

## Source documents

- [Engineering standards](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/ENGINEERING_STANDARDS.md)
- [Testing strategy](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/TESTING_STRATEGY.md)
- [Current engineering records](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/tree/main/docs/engineering)
