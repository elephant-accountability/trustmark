# Trustmark badge embed

How a certified business displays the Trustmark badge on their website.

## The simplest embed

Drop this into your site footer:

```html
<a href="https://eaccountability.org/trustmark/verify/TM-YYYY-MM-DD-XXXX"
   target="_blank" rel="noopener">
  <img src="https://eaccountability.org/trustmark/badge/TM-YYYY-MM-DD-XXXX.svg"
       alt="Trustmark Certified — Silver tier — issued 2026-04-29"
       width="120" height="60">
</a>
```

Replace `TM-YYYY-MM-DD-XXXX` with your cert ID (it's on the issuance email and in the verification URL response).

## Required: the manifest

Place a signed manifest at `https://[your-domain]/.well-known/trustmark.json`:

```json
{
  "cert_id": "TM-2026-04-29-A1B2",
  "tier": "silver",
  "issued": "2026-04-29",
  "expires": "2027-04-29",
  "verification_url": "https://eaccountability.org/trustmark/verify/TM-2026-04-29-A1B2",
  "issuer": "https://eaccountability.org",
  "signature": "<JWS signature against Elephant Accountability's published JWKS>"
}
```

The manifest is delivered with the issuance email. Just copy the file to `/.well-known/trustmark.json` on your domain.

## What buyers / agents check

A procurement-grade buyer (or agent acting on their behalf) does three checks:

1. **Hits the verification URL** on Elephant Accountability's domain. Returns `valid`, `expired`, or `revoked`.
2. **Hits the manifest URL** on your domain. Confirms the signed manifest matches what's on the verification URL.
3. **Renders the badge image** for a final visual confirmation.

If any check fails, the cert is treated as invalid by procurement-grade verifiers. The badge image alone is not sufficient — the manifest + verification URL combination is the source of truth.

## Common embed mistakes

| Mistake | Effect |
|---|---|
| Putting the manifest at `/trustmark.json` instead of `/.well-known/trustmark.json` | Verifiers can't find it; cert reads as invalid |
| Linking the badge image without the verification URL | Visual signal only; sophisticated verifiers can't confirm |
| Hot-linking the badge from a cached CDN copy | If you renew or change tiers, displayed badge goes stale |
| Hosting your own copy of the badge SVG | Same staleness risk; also breaks the directory cross-link |
| Displaying the Gold badge after a renewal that dropped you to Silver | Manifest mismatch; verifiers reject the cert |

## Multiple certs / multiple agents

If you have multiple certified agents (different products, different brands), embed each badge with its own cert ID. Don't try to consolidate.

If your cert is for one specific agent (Tier 2/3), the badge represents that agent only — it doesn't certify your whole company. Don't display it on a marketing page that talks about products that aren't certified.

## Removing the badge

If you decide to drop your cert (don't renew, voluntarily revoke), remove:

1. The badge embed from your website.
2. The manifest at `/.well-known/trustmark.json`.

(If the manifest stays up after the cert is revoked, the verification URL still returns `revoked` — your buyers will see the revoked status. Better to remove the manifest cleanly.)

## Email signature, proposals, sales decks

The badge is also licensed for use in:

- Email signatures (link to verification URL).
- Sales proposal templates (link to verification URL).
- Vendor profiles in procurement portals (with the cert ID and verification URL).

In all cases, the verification URL must accompany the badge. The badge alone is not the cert.
