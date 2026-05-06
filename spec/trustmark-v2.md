# Trustmark v2 — draft specification

**Version:** 2.0-draft
**Status:** draft. Target ship Q2 2026 alongside EVI v2.
**Supersedes:** `trustmark-v1.md` upon publication.

---

## What's new in v2 versus v1

1. **Axis-minimum gates.** Tiers can no longer be reached on overall EVI score alone — each tier requires a minimum on specific EVI axes (see `evi/spec/thresholds.md`).
2. **Auto-fail conditions.** Bright-line disqualifiers regardless of score.
3. **Per-axis grade reporting.** Verification URL returns A/B/C grades per EVI axis, not just overall score.
4. **Tighter dispute SLA.** v1 was "rules within 10 business days." v2 is "rules within 5 business days for v2-spec disputes; 10 business days for prior-version disputes."
5. **Continuous re-scoring for Verified+.** v1 was quarterly. v2 Verified+ is event-triggered with weekly fallback.

## Tier eligibility (v2)

Sites are eligible for a tier when **all three** are true:

1. EVI v2 overall score meets the tier minimum (Bronze ≥50, Silver ≥70, Gold ≥85).
2. EVI v2 axis minimums all pass for that tier (see `evi/spec/thresholds.md`).
3. No EVI v2 auto-fail conditions are present.

If any one fails, the site is eligible for at most the next-lower tier.

## Auto-fail conditions (v2)

(Mirrors EVI v2's auto-fail list.) Any one revokes tier eligibility:

1. Expired or invalid SSL on canonical hostname.
2. No machine-readable contact.
3. `robots.txt` blocks all major AI agents while site claims agent-readiness.
4. Disposable-domain registry hit.
5. Cloaking detected (HTML diff > 30% between agent-UA and browser-UA).

## Issuance levels

Three issuance levels remain (Self-Attested / Verified / Premium). v2 changes the cert artifact and the verification URL contract; the operational flow is identical to v1 (see internal `cert-flow.md`).

## Verification URL contract (v2)

```json
{
  "cert_id": "TM-2026-09-15-C3D4",
  "tier": "gold",
  "issuance_level": "verified",
  "vendor_legal_name": "Acme Corp",
  "agent_name": "Acme Procurement Bot",
  "issued": "2026-09-15",
  "expires": "2027-09-15",
  "status": "valid",
  "evi_overall": 88,
  "evi_axes": {
    "discoverability": { "score": 14, "max": 15, "grade": "A" },
    "identity": { "score": 13, "max": 15, "grade": "A-" },
    "authority": { "score": 13, "max": 15, "grade": "A-" },
    "commercial_readability": { "score": 18, "max": 20, "grade": "A" },
    "commerce_plumbing": { "score": 12, "max": 15, "grade": "B+" },
    "agent_protocol_surface": { "score": 18, "max": 20, "grade": "A" }
  },
  "axis_minimum_check": "passed",
  "auto_fail_check": "none",
  "corpus_version": "2.0",
  "rubric_version": "2.0",
  "issuance_methodology": "trustmark-v2.0",
  "auditor": "Elephant Accountability Audit Lead",
  "dispute_url": "https://github.com/elephant-accountability/trustmark/issues"
}
```

## Dispute process (v2)

1. File at https://github.com/elephant-accountability/trustmark/issues with cert ID, contested aspect (tier, specific axis, specific surface), and evidence.
2. Maintainer triages within 2 business days.
3. Resolution within 5 business days for v2-issued certs; 10 business days for v1-issued certs still in their validity window.
4. Resolutions are public. Revisions are versioned (e.g., a cert revised in dispute gets a `revisions: [...]` field on its verification URL).

## Tier badge artwork

Bronze / Silver / Gold SVG artwork in `assets/badges/`. Logo and seal also available. Artwork is CC-BY-4.0 with one specific restriction: derivative artwork may not be used to represent that a site holds a certification it does not hold. See `LICENSE-badge-artwork`.

## Backward compatibility

- v1 certs remain verifiable through their full 12-month validity even after v2 ships.
- At v1 cert renewal post-v2-ship, the cert is re-issued under v2 (with the v2 axis-minimum check applied).
- Sites that pass v1 but fail v2 axis minimums on renewal are notified 60 days pre-renewal so they can remediate or accept a tier downgrade.

## Conflict-of-interest disclosure

When Elephant Accountability has a paid consulting relationship with the vendor outside the Trustmark cert flow, this is disclosed in the cert footer ("Vendor holds a separate consulting engagement with Elephant Accountability LLC; this audit was conducted by [audit lead name] who has no commercial role in that engagement"). The audit lead must be different from the consulting lead. If headcount makes that impossible, the cert is not issued.

## Open decisions (`v2-draft` issues)

- Continuous re-scoring trigger sensitivity for Verified+ — what surface change triggers a re-score, and what change-magnitude triggers immediate vs. weekly?
- Per-axis grade boundaries (currently A ≥90% of axis max, B ≥80%, etc.) — calibrate against F100 + F200 distribution.
- Premium-tier deliverable scope changes (remediation roadmap, ISO alignment doc, competitive benchmark, quarterly reviews) — open question whether to add a fifth deliverable for vertical-specific competitor benchmarking.
