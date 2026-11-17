# Exchange Lifecycle and Settlement

## A useful distinction

An exchange is the economic agreement and its performance history. Payment is one part of that relationship. Settlement status is a record maintained by the application; it is not, by itself, evidence that an external payment rail transferred funds.

## Current exchange lifecycle

```mermaid
flowchart TD
    A[Merchant creates resource or offer] --> B[Offer addressed to buyer]
    B --> C{Buyer decision}
    C -->|Accept| D[Accepted exchange]
    C -->|Decline| X[Declined]
    D --> E[Merchant dispatch declaration]
    E --> F[Buyer receipt declaration]
    F --> G[Buyer submits payment reference]
    G --> H[Evidence awaiting review]
    H --> I{Admin review}
    I -->|Verify| J[Payment verified]
    I -->|Reject| K[Payment rejected]
    K -->|Buyer submits a new version| G
    J --> L{Buyer receipt recorded?}
    L -->|Yes; administrator records settlement| M[Settled state]
```

The diagram is a simplified explanation. Actual preconditions, actor guards, expiry and cancellation rules are enforced in code and documented in the decision records.

## Lifecycle stages

1. **Resolve:** public scan reference resolution returns the applicable public representation. References are opaque; QR payloads must not carry credentials or sensitive personal data.
2. **Identify the resource:** the resource registry provides the record associated with a merchant, product or other supported economic object.
3. **Issue an offer:** an eligible merchant creates an offer for an addressed buyer. The exchange snapshots negotiated terms so later resource edits do not silently rewrite the agreement.
4. **Accept or decline:** only the addressed buyer can make the buyer decision. The optional M015 buyer-identity acceptance gate is disabled by default and must be enabled by an authorised administrator.
5. **Dispatch:** the merchant can record dispatch only after acceptance.
6. **Confirm receipt:** the buyer can record receipt after dispatch. This is a participant declaration, not independent physical-delivery proof.
7. **Submit payment evidence:** the buyer submits a payment reference with the declared rail, amount and currency. At the initial submission stage, the record is unverified.
8. **Review:** an authenticated administrator can verify or reject evidence under the settlement state machine.
9. **Record settlement:** the administrator can record `settled` only after the required payment-verification and buyer-receipt conditions.
10. **Preserve history:** exchange, dispute, evidence, review and settlement actions are retained as actor-attributed events.

## Settlement statuses

| Status | Meaning in the current application |
|---|---|
| `awaiting_payment` | No payment evidence has been submitted for the current settlement attempt |
| `payment_evidence_submitted` | Evidence has been submitted and awaits review |
| `payment_verified` | An authenticated administrator accepted the submitted evidence under the platform's review process |
| `payment_rejected` | The latest submitted evidence was rejected; the buyer may submit a new version |
| `settled` | An authenticated administrator recorded settlement after the required conditions; this does not move funds |
| `cancelled` | The settlement was cancelled through an allowed cancellation path before verified payment |

The state machine and actor-specific transition matrix are defined in the service and ADRs. A caller cannot request arbitrary status strings.

## Versioned payment evidence (M019 / ADR 0018)

Evidence is append-only. A replacement does not edit the rejected record:

- each evidence row has a monotonically increasing `version` for the exchange;
- `supersedes_id` links a new version to the previous evidence row;
- the buyer can resubmit after `payment_rejected`;
- administrators can inspect the latest version and the full evidence history;
- the original rejection and its event remain in the record.

The unique `(exchange_id, version)` database constraint protects version numbering against duplicate submissions.

## Disputes

Either participant can open a dispute after an exchange is accepted. The dispute captures a category, opening statement, participant messages and proposed resolutions. Participants can attach private evidence. A mutually accepted resolution is a record of agreement between the parties; it does not silently rewrite payment, wallet or settlement state.

## Explicitly outside this lifecycle

- wallet debit or credit;
- ledger posting or transfer execution;
- M-Pesa, card, bank or other provider settlement;
- automatic reconciliation against provider statements;
- independent proof that goods were physically delivered or were of a particular quality.

## Canonical source documents

- [Exchange API guide](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-exchanges.md)
- [Dispute API guide](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-disputes.md)
- [Evidence API guide](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-evidence.md)
- [ADR 0016 — Deterministic verification gates](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/decisions/0016-deterministic-verification-gates.md)
- [ADR 0017 — Settlement slice and evidence-based milestones](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/decisions/0017-settlement-slice-and-evidence-based-milestones.md)
- [ADR 0018 — Payment evidence versioning](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/decisions/0018-payment-evidence-versioning.md)
