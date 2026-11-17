# Trust, Verification and Provenance

## Trust is a chain of accountable claims—not one score

Sanctum Scan distinguishes the source and authority of each statement. A merchant declaration, buyer confirmation, administrator review, independent institutional attestation and offline integrity check are not interchangeable.

| Evidence class | Who creates it | What it establishes | What it does not automatically establish |
|---|---|---|---|
| Participant declaration | Buyer or merchant | What that participant stated or confirmed | Independent truth, physical delivery or product quality |
| Platform review | Authenticated platform administrator | The administrator's recorded assessment under the platform process | Independent certification or legal adjudication |
| Independent attestation | An eligible verifier under an active mandate | An institution member's scoped assessment of a specific evidence object | Legal accreditation, universal truth, payment settlement or facts outside the declared scope |
| Offline provenance verification | Local verifier command | Structural and digest consistency of an exported manifest | Authorship, trusted time, source authenticity or truth of the underlying claim |

A record should identify the actor, method, scope, source evidence and time of the action. Uncertainty should remain visible.

## Private evidence and integrity

The dispute-evidence workflow supports PDF, JPEG and PNG uploads with a 10 MiB limit. Files are stored on the private local filesystem disk under application-generated names. The application records a SHA-256 digest and checks file integrity before authorised review or download.

Evidence is accessible only through participant-scoped or authorised verifier/admin paths. A digest match establishes that the bytes match the recorded digest; it does not establish who created the file or whether its contents are true.

## Independent verifier governance

The verifier workflow includes:

- an administrator-curated institution registry;
- invited memberships that must be accepted;
- time-limited mandates tied to one evidence item and a declared scope;
- institution and individual verifier credential reviews;
- a conflict-of-interest declaration before evidence access or attestation;
- immutable attestations, appeals and process decisions;
- versioned corrections/withdrawals and independent reassessment.

Institutional status, membership status, credential review and mandate eligibility are separate controls. A verifier must not review evidence where the required authority or conflict checks fail.

## Provenance export and offline verification

M012–M014 add a participant-scoped JSON provenance manifest and an offline Artisan verifier.

The manifest combines permitted exchange/dispute snapshots, messages, evidence metadata and digests, review and attestation history, revision/reassessment/appeal history and a filtered event timeline. It excludes private storage keys, raw file bytes, raw event payloads, actor database IDs and dedicated payment-reference fields. However, participant-authored terms, messages, captions and original filenames may themselves contain sensitive information. Treat exports as private dispute records and review them before sharing.

The offline command is:

```bash
php artisan sanctum-scan:verify-provenance path/to/export.json
```

The verifier checks schema, SHA-256 consistency over the exported `data` object, evidence/review/attestation digest bindings and revision/reassessment relationships. The generation timestamp sits outside the hashed data object. A successful check is an internal-consistency result—not a digital signature, identity proof, trusted timestamp or factual-truth guarantee.

## Privacy principles

1. Do not place passwords, access tokens, payment credentials or raw identity documents in QR payloads.
2. Do not publish private evidence through public storage URLs.
3. Keep buyer, merchant, verifier and administrator access scoped to their role and relationship to the exchange.
4. Do not expose identity-review status to merchants as a side effect of offer creation or listing.
5. Do not treat a provenance export as public simply because it is machine-readable JSON.
6. Do not create or publish aggregated economic intelligence without privacy thresholds and appropriate review.

## Canonical source documents

- [Independent verification API](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-independent-verification.md)
- [Verifier governance API](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-verifier-governance.md)
- [Attestation revisions API](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-attestation-revisions.md)
- [Attestation reassessments API](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-attestation-reassessments.md)
- [Provenance export API](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-provenance-export.md)
- [Offline provenance verifier](https://github.com/ObiwanKenobee/qrpay-web-new-file-v5.7.0/blob/main/docs/api/sanctum-scan-offline-provenance-verifier.md)
