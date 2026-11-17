# Security and Privacy

## Security posture

Sanctum Scan introduces stronger controls around exchange ownership, private evidence, append-only records, verifier authority and administrator review. It is nevertheless hosted inside a legacy QRPay application. A review of the Sanctum Scan module must not be mistaken for a security certification of the entire host application.

## Sanctum Scan controls documented in the repository

- Buyer, merchant and administrator routes use distinct guards and role-specific middleware.
- Buyer and merchant access to exchanges and disputes is participant-scoped.
- Domain state changes are expected to pass through services that enforce state, actor and transaction rules.
- Evidence files are private, generated under application-controlled names and checked against a recorded SHA-256 digest before authorised access.
- Verifier authority is constrained by institution status, membership, mandate, scope, credential review and conflict declarations.
- Evidence, attestation, appeal, revision and event records preserve history rather than overwriting prior decisions.
- The offline verifier validates manifest consistency but does not assert factual truth or authorship.

## Inherited QRPay risks remain

The current engineering risk register still records open legacy risks that require their own remediation and evidence. Important examples include:

| Risk | Recorded concern | Why it matters |
|---|---|---|
| R-03 | Unauthenticated provider webhooks can mutate financial state without the required signature verification | Potential false transaction states or balance changes |
| R-04 | Public cache/config/route-clearing endpoints | Operational denial-of-service and configuration-churn risk |
| R-05 | Push-token issuance trusts caller-supplied user identity on a route with authentication middleware removed | Potential cross-account privacy exposure |
| R-06 | Admin RBAC has a fail-open path for unnamed or unlisted routes | Privilege enforcement may be incomplete |

Consult the risk register for exact evidence, scope, status and mitigation; do not rely on this summary as an exploitability assessment.

## Release precautions

Before exposing a live financial pilot:

1. Resolve or explicitly contain the open P1 security items in the risk register.
2. Verify provider webhook signatures, replay controls and transaction binding for every enabled financial provider.
3. Establish a default-deny and complete permission map for admin routes.
4. Run the full workflow on GitHub and enable branch protection.
5. Review privacy notices, lawful basis, retention, access logging, deletion/retention exceptions and incident response for the actual deployment context.
6. Keep payment-provider authorisation, reconciliation, fraud controls and regulatory review separate from the current internal settlement state machine.

## Data handling rules for contributors

- Never commit `.env`, secrets, tokens, private keys, real customer data or unredacted evidence.
- Never add raw national identity numbers, passport numbers, biometric templates or raw identity documents to the manual identity-review record.
- Keep dispute evidence on private storage and preserve participant scoping.
- Do not log sensitive payloads or full payment references unless there is a reviewed operational need and suitable access/retention controls.
- Review provenance exports before sharing; participant-authored text and filenames can still contain sensitive information.
- Avoid public economic statistics that reveal individual or low-volume cohort behaviour.

## Source documents

- [Engineering risk register](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/engineering/RISK_REGISTER.md)
- [Architecture baseline](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/ARCHITECTURE.md)
- [Evidence API guide](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-evidence.md)
- [Verifier governance API guide](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-verifier-governance.md)
