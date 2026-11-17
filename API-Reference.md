# API Reference

This Wiki is an entry point, not a replacement for endpoint-level API contracts. The guides in `docs/api/` are the canonical references for request fields, response shapes, guards, errors and lifecycle details. Always compare them with the current route definitions before integrating.

## Public scan resolution

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/scan/{reference}` | Public web scan page |
| `GET` | `/api/sanctum/v1/scan/{reference}` | Public scan resolution API |

Public resolution is intended to be read-only. A reference is not an authorisation token for buyer, merchant or administrative operations.

## Buyer exchange surface

The buyer exchange surface is under `/api/user/sanctum/`. Confirm the current middleware and route registration before calling state-changing endpoints.

Representative operations documented by the repository include:

```http
GET  /api/user/sanctum/exchanges
POST /api/user/sanctum/exchanges/{exchangeId}/accept
POST /api/user/sanctum/exchanges/{exchangeId}/decline
POST /api/user/sanctum/exchanges/{exchangeId}/receipt
POST /api/user/sanctum/exchanges/{exchangeId}/payment-reference
```

Dispute, message, resolution and private evidence operations are nested under the buyer exchange/dispute routes. The buyer payment-reference route records evidence; it does not itself transfer funds.

## Merchant exchange surface

The merchant surface is under `/merchant-api/merchant/sanctum/`.

Representative exchange operations:

```http
GET  /merchant-api/merchant/sanctum/exchanges
POST /merchant-api/merchant/sanctum/exchanges
POST /merchant-api/merchant/sanctum/exchanges/{exchangeId}/dispatch
POST /merchant-api/merchant/sanctum/exchanges/{exchangeId}/cancel
```

The merchant may create and dispatch eligible offers. The buyer controls acceptance, decline and receipt declarations for their own exchange.

## Admin and verifier surfaces

Administrative endpoints cover settlement review, evidence review, identity review, institution registry management and mandate governance. Independent verifiers use membership- and mandate-scoped routes. Do not infer exact route names or permissions from these summaries; use the linked guide and route registry.

## API guides in the repository

| Domain | Canonical guide |
|---|---|
| Resource registry | [sanctum-scan-resources.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-resources.md) |
| Economic exchanges | [sanctum-scan-exchanges.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-exchanges.md) |
| Disputes | [sanctum-scan-disputes.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-disputes.md) |
| Private dispute evidence | [sanctum-scan-evidence.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-evidence.md) |
| Independent verification | [sanctum-scan-independent-verification.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-independent-verification.md) |
| Verifier governance | [sanctum-scan-verifier-governance.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-verifier-governance.md) |
| Attestation revisions | [sanctum-scan-attestation-revisions.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-attestation-revisions.md) |
| Attestation reassessments | [sanctum-scan-attestation-reassessments.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-attestation-reassessments.md) |
| Provenance export | [sanctum-scan-provenance-export.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-provenance-export.md) |
| Offline provenance verifier | [sanctum-scan-offline-provenance-verifier.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-offline-provenance-verifier.md) |
| Buyer identity review | [sanctum-scan-buyer-identity-review.md](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-buyer-identity-review.md) |

## Integration rules

- Authenticate as the correct actor; do not reuse buyer credentials for merchant or admin routes.
- Enforce participant scoping on every exchange, dispute and evidence operation.
- Treat `403`, `404`, `409`, `422` and validation responses according to the endpoint contract; do not assume one universal error meaning.
- Treat payment references as unverified until reviewed.
- Do not equate the application's `settled` state with external provider settlement.
- Avoid logging access tokens, raw private evidence or unnecessary personal data.
