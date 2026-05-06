# Trustmark v1 — frozen specification

**Version:** 1.0
**Status:** frozen. Active issuance methodology. Superseded by v2 when v2 ships (target Q2 2026); this file remains as a versioned reference.
**Issued:** 2025-Q4

---

## Trustmark v1 issuance criteria

Sites are issued one of three tiers based on EVI v1 overall score:

| Tier | EVI v1 overall score |
|---|---|
| Bronze | 50–69 |
| Silver | 70–84 |
| Gold | 85–100 |

A site below 50 is not certifiable.

## Issuance process

1. Vendor runs the free EVI scan at `eaccountability.org/evi`.
2. If the score qualifies, vendor clicks "Claim this badge" or proceeds to paid Tier 2/3 verification.
3. For Tier 1 (self-attested), the badge SVG is generated server-side from the claimed tier; vendor cannot mint a higher-tier asset.
4. For Tier 2 (Verified, $4,995) and Tier 3 (Premium, $19,995), the audit lead conducts a manual evidence review on top of the EVI scan. See `cert-flow.md` (internal) for the operational journey.

## Cert artifact

Each issued cert produces:

- A signed PDF certificate with cert ID, tier, axis grades, corpus version, assessment date, auditor name, verification URL.
- A verification URL at `eaccountability.org/trustmark/verify/[cert-id]` returning JSON.
- A vendor-side manifest at `/.well-known/trustmark.json` signed against Elephant Accountability's published JWKS.
- An embeddable SVG badge.
- A directory listing on `eaccountability.org/directory` filterable by tier.

## Cert lifecycle

- **Validity:** 12 months from issuance.
- **Lapse handling:** at day 365, verification URL returns `expired`. 30-day grace period to renew. At day 395, status flips to `revoked`; directory listing drops one tier.
- **Revocation triggers:** renewal lapse past grace, evidence fraud, material undisclosed change to the agent, vendor-initiated withdrawal.

## What v1 does NOT cover

- ISO 42001 certification (separate accredited process).
- SOC 2, ISO 27001, or any government-recognized accreditation.
- Continuous re-scoring (v1 is point-in-time at issuance + scheduled re-audits).

## Verification URL contract (v1)

```json
{
  "cert_id": "TM-2026-04-29-A1B2",
  "tier": "verified",
  "vendor_legal_name": "Acme Corp",
  "agent_name": "Acme Procurement Bot",
  "issued": "2026-04-29",
  "expires": "2027-04-29",
  "status": "valid",
  "evi_score": 78,
  "corpus_version": "1.0",
  "rubric_version": "1.0",
  "auditor": "Elephant Accountability Audit Lead",
  "dispute_url": "https://github.com/elephant-accountability/trustmark/issues"
}
```

(v2 adds per-axis grade detail, axis-minimum-check results, and auto-fail-condition results to this response.)
