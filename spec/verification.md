# Trustmark verification

How a third party (buyer, procurement system, AI agent) verifies a displayed Trustmark.

## The verification URL is the source of truth

```
https://eaccountability.org/trustmark/verify/[cert-id]
```

Returns JSON with the cert's current status. This is the only authoritative source. Vendor-side manifests, embedded badges, sales-deck claims — all of those are convenience artifacts. The verification URL is what matters.

## Response format (v2)

See `trustmark-v2.md` for the full schema. The minimum a verifier should check:

- `status` — must be `valid`. Any other value (`expired`, `revoked`, `pending`) means the cert is not in good standing.
- `expires` — date in the future.
- `tier` — matches the displayed tier.
- `vendor_legal_name` — matches the legal entity the verifier expects.
- `auto_fail_check` — is `none`. Any failure mode listed here means the cert was issued under specific conditions; read the detail.

If the verification URL returns 404, the cert ID is invalid or has been deleted (only happens for fraud-issuance cases). Treat as invalid.

If the verification URL returns 5xx, the issuance system is down. Per the SLA (99.9% uptime), this should be rare. A verifier may either retry with backoff or, for time-sensitive procurement, flag the cert as "could not verify" and escalate.

## Procurement-grade verification

For procurement systems running automated verifications:

```python
import requests
from datetime import datetime, timezone

def verify_trustmark(cert_id: str) -> dict:
    """Returns a verification result. Raises on transport errors."""
    url = f"https://eaccountability.org/trustmark/verify/{cert_id}"
    response = requests.get(url, timeout=5)
    response.raise_for_status()
    cert = response.json()

    return {
        "valid": (
            cert["status"] == "valid"
            and cert["auto_fail_check"] == "none"
            and datetime.fromisoformat(cert["expires"]) > datetime.now(timezone.utc)
        ),
        "tier": cert["tier"],
        "expires": cert["expires"],
        "vendor_legal_name": cert["vendor_legal_name"],
        "raw": cert,
    }
```

## Manifest verification (optional, defense in depth)

For maximum confidence, verifiers can additionally check that the vendor-side manifest at `https://[vendor-domain]/.well-known/trustmark.json`:

1. Resolves and is valid JSON.
2. The `cert_id`, `tier`, `issued`, `expires` fields match the verification URL response.
3. The `signature` field is a valid JWS signature over the manifest body, verifiable against Elephant Accountability's published JWKS at `https://eaccountability.org/.well-known/jwks.json`.

This is an optional extra check — most verifiers can skip the signature verification and rely on the verification URL.

## What a failing verification means

| Status | Meaning |
|---|---|
| `valid` | Cert is in good standing. |
| `expired` | Past validity window, within grace period. Vendor can renew. |
| `revoked` | Cert is no longer valid. Reason published. |
| `pending` | New cert, in review. Vendor has paid; cert not yet issued. |

If a vendor displays a badge for a cert that returns `revoked`, that's misrepresentation. Verifiers should escalate to the buyer's procurement team.

## Cross-domain verification

When a vendor agent operates on multiple domains (e.g., agent at `agent.acme.com`, marketing at `acme.com`), the verification URL is the same — the cert ID is per-agent, not per-domain. The vendor-side manifest may live on either domain; the cert documents which.

## Caching

The verification URL response includes `Cache-Control: public, max-age=300`. Verifiers may cache for up to 5 minutes. Do not cache longer — revocations need to propagate quickly.

## Verifier user-agent

When automated verifiers hit the verification URL, please set a descriptive user-agent (e.g., `Coupa-Procurement-Verifier/1.4`). This helps Elephant Accountability monitor verification load and detect anomalies. Anonymous traffic is fine but tagged traffic gets prioritized when capacity is constrained.

## Disputing a verification result

If a verifier believes a `valid` cert should be `revoked` (or vice-versa), file at https://github.com/elephant-accountability/trustmark/issues with:

- Cert ID.
- The status returned by the verification URL.
- Why the verifier believes it should be different.
- Evidence.

Verifier-initiated disputes are triaged within 2 business days. Resolutions are public.
