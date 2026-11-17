# Architecture and Decision Records

Decision records preserve why a constraint or design choice exists. Before changing a state machine, evidence contract, authorization boundary or data model, find and amend the relevant decision rather than silently contradicting it in code.

## Current QODOR and engineering decisions

| Record | Subject | Link |
|---|---|---|
| ADR 0016 | Deterministic verification gates and state-transition enforcement | [0016-deterministic-verification-gates.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/decisions/0016-deterministic-verification-gates.md) |
| ADR 0017 | Settlement-slice boundaries and evidence-based milestone status | [0017-settlement-slice-and-evidence-based-milestones.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/decisions/0017-settlement-slice-and-evidence-based-milestones.md) |
| ADR 0018 | Append-only, versioned payment evidence and rejection resubmission | [0018-payment-evidence-versioning.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/decisions/0018-payment-evidence-versioning.md) |

## Earlier Sanctum Scan architecture decisions

The earlier architecture log is stored separately under [`docs/architecture/decisions/`](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/tree/main/docs/architecture/decisions). It includes the earlier scan-reference, resource, exchange, dispute, evidence, verifier governance, provenance, buyer-identity and settlement design records.

Relevant examples include:

- [Buyer identity prerequisite (ADR 0012)](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/architecture/decisions/0012-buyer-identity-verification-prerequisite.md)
- [Independent attestation reassessment (ADR 0011)](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/architecture/decisions/0011-independent-attestation-reassessment.md)
- [Offline provenance verification (ADR 0013)](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/architecture/decisions/0013-offline-provenance-verification.md)
- [Provenance verifier consistency hardening (ADR 0014)](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/architecture/decisions/0014-provenance-verifier-consistency-hardening.md)

## How to add a decision

A decision record should normally include:

1. **Context:** the observed problem, constraints and existing behaviour.
2. **Decision:** one explicit choice, including rejected alternatives where useful.
3. **Consequences:** security, operational, data, migration and compatibility effects.
4. **Trust boundaries:** who may act, what evidence supports the action and what the decision does not prove.
5. **Verification:** named tests, commands and environments that establish the implementation.
6. **Status:** proposed, accepted, superseded or retired, with links to its successor where applicable.

Do not label a proposal as accepted merely because it has been written. Do not label an implementation as verified without execution evidence.

## Documentation debt to reconcile

The repository currently has two decision-record locations and legacy README/roadmap material that predates the 17 November merges. Keep the links here current and avoid duplicating a new ADR under a third path. A documentation-maintenance task should establish one clearly indexed location and reconcile the M012–M014 and M017–M019 status text.
