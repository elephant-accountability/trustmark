# Trustmark Certification — Operational Flow

**Purpose:** the end-to-end operational journey for each Trustmark certification tier — buyer click through renewal — plus failure modes, edge cases, and hours-per-cert estimates.
**Audience:** internal. Operations, audit lead, finance.
**Status:** v0.1 draft. Tied to the locked pricing in `TRUSTMARK_PRICING_COPY.md`.

---

## Hours-per-cert summary (top of doc)

| Tier | Initial hours | Renewal hours/yr | Initial price | Renewal price | Initial $/hr realized |
|---|---|---|---|---|---|
| 1 (Self-Attested, free) | ~0 | ~0 | $0 | $0 | n/a |
| 1 (Self-Attested, $99 admin) | 0.25 | 0.25 | $99 | $99 | $396 |
| 2 (Verified) | 16–22 | 6–9 | $4,995 | $1,995 | $227–$312 |
| 3 (Premium) | 42–55 | 22–30 | $19,995 | $7,995 | $364–$476 |

Hours include audit-lead time, admin/QA, and cert generation. They exclude sales/closing time.

---

## Tier 1 — Self-Attested

### Free path

**Buyer click → badge in 8 minutes.**

1. **Discovery.** Vendor lands on `/trustmark`, `/evi`, or the directory page. The "Self-Attested — Free" tier card has a single CTA: **"Run the free EVI scan."**
2. **Scan.** Vendor enters company name + primary product URL. The EVI scanner runs against the live agent endpoints (ChatGPT, Claude, Gemini, Perplexity, Copilot) in the relevant vertical. Result is an EVI score (0–100) and a tier (Bronze 50–69, Silver 70–84, Gold 85–100).
3. **Claim.** Result page shows the earned tier with a single-click **"Claim this badge"** CTA. Claiming generates:
   - The badge SVG (Bronze/Silver/Gold per `TRUSTMARK_DESIGN_PHILOSOPHY.md`).
   - A copy-pasteable HTML embed snippet.
   - A signed JSON manifest the vendor places at `/.well-known/trustmark.json` on their own domain.
4. **Display.** Vendor pastes the embed on their site footer. Buying agents scraping the page pick up the badge image and the linked manifest in the same gesture.

**No checkout. No invoice. No human in the loop.**

### $99 admin path

Same first three steps. After claim, the vendor selects **"Add procurement-acceptable receipt — $99/yr."**
1. Stripe checkout (~2 min).
2. Automated email within 5 minutes with:
   - Hosted PDF receipt (`Issued by Elephant Accountability LLC, 2026-04-29, EVI 78, Tier Silver`).
   - The procurement-acceptable wording for RFP responses (`"Self-attested per Trustmark v1.0, scored 2026-04-29, methodology at eaccountability.org/methodology"`).
   - A unique receipt ID that resolves to a status page at `eaccountability.org/trustmark/receipt/[id]`.

### Edge cases — Tier 1

- **EVI score drops below tier threshold.** The manifest at the vendor's domain is signed against the score-at-issue, but the live status check at `eaccountability.org/trustmark/receipt/[id]` returns `tier_threshold_no_longer_met` once the next quarterly EVI re-scan lands. The vendor can re-run, re-claim, or accept the lower tier.
- **Vendor displays a higher tier than they earned.** The badge SVG is generated server-side from the claimed tier; vendors cannot mint a higher-tier asset. If a vendor self-publishes a fake higher-tier badge, the manifest mismatches and the live status check fails. We document this on the methodology page; we do not pursue enforcement on Tier 1.
- **Manifest URL not deployed.** If the buyer's agent fetches the badge but cannot reach `/.well-known/trustmark.json`, the verification fails silently. Vendor support: a one-page "deploying the manifest" doc, no human required.
- **EVI scanner failure or stale data.** Cached results expire after 90 days; the claim flow blocks if the latest scan is older. Vendor must re-run.

### Renewal — Tier 1

- **Free path:** none. Re-run scan whenever the vendor wants to refresh.
- **$99 path:** annual auto-renewal via Stripe, 30-day pre-renewal email with the current score. Vendor can switch tiers (downgrade to free, upgrade to Tier 2) at renewal.

### Hours per cert — Tier 1

- Free: 0 hours (fully automated).
- $99: ~15 minutes per cert (admin queue review of the receipt + occasional support email). Annualized ~10 receipts/wk × 0.25 hr = 2.5 hr/wk for the admin lead.

---

## Tier 2 — Verified

### Operational journey

**Buyer click → issued certificate in 14–21 days.**

1. **Discovery.** Vendor clicks **"Get Verified — $4,995"** CTA on `/trustmark` or in the directory.
2. **Checkout.** Stripe checkout captures:
   - Vendor legal name + DUNS (procurement requires it on the cert).
   - Audit scope: which agent/product is being certified (one product per cert).
   - Primary use case (procurement, support, sales-ops, etc.) — anchors the EVI scan vertical.
   - Technical contact + executive sponsor.
3. **Kickoff (within 1 business day).** Audit lead emails the kickoff packet:
   - 30-minute scoping call (calendared via Cal.com link).
   - Evidence-collection checklist (PDF + Notion form).
   - Secure file-transfer URL (encrypted, expires in 30 days).
4. **Evidence collection (vendor side, 5–10 days typical).** Vendor uploads:
   - Latest SOC 2 Type II report (if held).
   - Authentication architecture doc + per-agent identity model.
   - Prompt-injection test results from the vendor's own red-teaming.
   - Sample audit logs (24 hours of representative traffic).
   - Model card or AIBOM for the underlying foundation model.
   - Spending controls and per-agent budget caps.
   - ISO 42001 documentation (if held; gives partial Compliant credit).
5. **Audit work (Eaccountability side, 4–7 days).** Audit lead scores the agent against the Trustmark Security rubric using:
   - The submitted evidence (mapped to OWASP, NIST AI RMF, ISO 42001, SOC 2, MITRE ATLAS, EU AI Act).
   - A fresh EVI scan against the named product (5–10 vertical queries).
   - A live prompt-injection probe against the vendor's documented agent endpoint (per the open Trustmark test corpus).
6. **Draft scoresheet review (60 min call).** Audit lead walks the vendor through the draft. Vendor can correct factual errors (wrong control attribution, outdated evidence reference). Vendor cannot negotiate the score.
7. **Cert issuance (within 3 business days of the review call).** Eaccountability issues:
   - Signed PDF certificate (Trustmark seal + tier + Security/Capability axis grades + corpus version + assessment date + auditor name + verification URL).
   - Verification URL at `eaccountability.org/trustmark/verify/[cert-id]`. Returns `valid`, `expired`, or `revoked` with the issued and expiration dates.
   - Embed snippet for the vendor's website + machine-readable manifest at `/.well-known/trustmark.json` (signed against the cert ID).
   - Directory listing at the Verified tier (filterable by buyers).
8. **Acknowledgement (vendor side, optional).** Vendor announces verification publicly. We do not require this.

### Edge cases — Tier 2

- **Vendor cannot produce evidence for a control.** Score is whatever the available evidence supports. Missing evidence = lower sub-axis score, not an audit failure. The cert ships with the lower score.
- **Live prompt-injection probe causes a vendor incident.** All probes run against vendor-provided sandbox/staging endpoints by default. If the vendor insists on production probing, we require written sign-off and a rollback plan; we do not run destructive payloads.
- **Vendor disputes the score.** Two paths:
  - Factual correction during the review call (no fee, audit lead rules in real-time).
  - Formal dispute via the public GitHub RFC (post-issuance). Audit lead rules within 10 business days. Resolutions and revisions are public; no private appeals.
- **SOC 2 report is provided but expired.** Treated as no SOC 2 for Compliant sub-axis scoring. Note added to the cert footer.
- **Vendor goes out of business mid-cert.** Cert ships per the evidence on file. Listing in the directory is greyed at next quarterly review.
- **Mid-cycle material change to the agent.** Vendor can request re-grading at any time. Cost: $1,995 (same as renewal). Original cert is revoked at issuance of the new one.
- **Auditor conflict of interest.** If Eaccountability has a paid consulting relationship with the vendor outside Trustmark (rare; one or two cases per year expected), it's disclosed in the cert footer. The Verified tier is the bright line — paid consulting clients can still get certified, but the relationship is on the cert itself.

### Renewal — Tier 2

- **Trigger.** 60 days pre-expiration, automated email to technical contact + executive sponsor.
- **Delta audit (Eaccountability side, 4–6 hours).** Re-runs the live EVI scan + prompt-injection probe. Vendor uploads a "what changed since last cert" packet (architecture changes, new SOC 2, new framework certifications, incidents and resolutions).
- **Score updated, cert reissued.** Same artifact format, new corpus version + new assessment date.
- **Lapse handling.** At day 365 the verification URL returns `expired`. Vendor has a 30-day grace period to renew. At day 395 the cert is revoked; the directory listing drops to the Self-Attested tier (or off the directory if no Tier 1 claim is on file). Buyer-facing impact: any embed badges on the vendor's site continue to render but the live verification URL returns `revoked`, which is what procurement portals check.

### Hours per cert — Tier 2

- **Initial (16–22 hours per cert):**
  - Sales/closing: ~2 hr (excluded from above table).
  - Kickoff + scoping call: 1 hr.
  - Evidence-pack QA on intake: 1.5 hr.
  - Audit work (rubric scoring + EVI scan + prompt-injection probe + drafting): 8–12 hr.
  - Draft review call: 1.5 hr (incl. prep).
  - Cert generation + manifest deployment + directory listing: 2 hr.
  - Admin/QA/PDF signing: 2 hr.
- **Renewal (6–9 hours):**
  - Pre-renewal outreach + scope confirm: 0.5 hr.
  - Delta evidence intake: 1 hr.
  - Delta audit: 3–5 hr.
  - Cert reissuance + manifest update: 1 hr.
  - Admin/QA: 0.5–1.5 hr.

---

## Tier 3 — Premium

### Operational journey

**Buyer click → issued package in 28–42 days.**

Steps 1–7 from Tier 2 are identical, with one addition at kickoff: a 60-minute strategy call to scope the four Tier-3 deliverables (which competitors to benchmark against, scope of ISO 42001 alignment doc, cadence of quarterly reviews).

After cert issuance, four additional deliverables:

8. **Remediation roadmap (6–10 hours).** For each gap surfaced by the audit, the audit lead writes:
   - The gap (specific control language, framework citation).
   - Severity (critical / high / medium / low).
   - Recommended remediation (concrete, not aspirational).
   - Expected score impact at next renewal if remediated.
   Delivered as a Notion doc + PDF export, roughly 8–15 pages depending on gap count.
9. **ISO 42001 alignment document (8–12 hours).** Per-control mapping (ISO/IEC 42001:2023 has 38 control objectives across 9 clauses). For each control: vendor's current posture, evidence cited, gap if any, recommended action. This is the artifact a future ISO 42001 auditor uses as the input package for a formal certification engagement; it does not constitute ISO certification on its own. Delivered as a 25–40 page PDF.
10. **Competitive benchmark (4–6 hours).** Vendor names three competitors. For each: the public Trustmark grade if available; if not, a commissioned EVI scan + lightweight Trustmark Security review (no prompt-injection probe — public-evidence-only assessment). Output: side-by-side comparison chart, narrative analysis of where the vendor leads or trails, recommendations on which gaps would close the most competitive distance. Delivered as a 6–12 page PDF + raw data.
11. **Quarterly review cadence (1.5 hr/quarter × 4 = 6 hr/yr).** Working session with the audit lead. Standing agenda: walk current Trustmark + EVI scores, name new risks (CVEs, framework updates, reported incidents in the vendor's vertical), update the remediation roadmap, surface anything that should trigger a mid-cycle re-grade.

### Edge cases — Tier 3

- **All Tier-2 edge cases apply.**
- **Competitor benchmark for a competitor not on the public leaderboard.** Default: lightweight commissioned scan (public-evidence-only). If vendor wants a full Trustmark audit of the competitor, we decline — competitors must opt in to be audited.
- **ISO 42001 alignment doc reveals the vendor is far from ready.** We deliver the doc honestly (gaps, severity). It is not a marketing document. Vendors who want a "looks ready" version are not Tier 3 customers.
- **Quarterly review missed by vendor.** We deliver written notes anyway. If three consecutive quarterly reviews are missed, the deliverable is converted to a single annual review at renewal and noted on the cert footer.
- **Mid-cycle re-grade triggered by remediation.** No additional fee for one re-grade per year (Tier 3 includes it). Subsequent re-grades within the same cycle: $1,995 each.

### Renewal — Tier 3

- **Trigger.** 60 days pre-expiration.
- **Delta audit + refreshed benchmark + updated ISO alignment doc + four new quarterly reviews.** Roughly 22–30 hours of work.
- **Lapse handling.** Same as Tier 2 — `expired` at day 365, revoked at day 395, directory listing drops one tier.

### Hours per cert — Tier 3

- **Initial (42–55 hours):**
  - Tier-2 audit work: 16–22 hr.
  - Tier-3 strategy call: 1 hr.
  - Remediation roadmap: 6–10 hr.
  - ISO 42001 alignment doc: 8–12 hr.
  - Competitive benchmark: 4–6 hr.
  - First quarterly review (for vendors who close before the quarter): 1.5 hr.
  - Project management overhead across the engagement: 5–6 hr.
- **Renewal (22–30 hours):**
  - Tier-2 delta: 6–9 hr.
  - Refreshed benchmark: 3–5 hr.
  - Updated ISO doc (delta only): 4–6 hr.
  - Four quarterly reviews (1.5 hr each): 6 hr.
  - Project management: 3–4 hr.

---

## Cross-tier operational notes

### Verification URL contract

`eaccountability.org/trustmark/verify/[cert-id]` returns JSON:

```json
{
  "cert_id": "TM-2026-04-29-A1B2",
  "tier": "verified",
  "vendor_legal_name": "Acme Corp",
  "agent_name": "Acme Procurement Bot",
  "issued": "2026-04-29",
  "expires": "2027-04-29",
  "status": "valid",
  "axes": {
    "security": { "grade": "B+", "score": 78 },
    "capability": { "grade": "A-", "score": 83 }
  },
  "corpus_version": "1.0",
  "rubric_version": "1.0",
  "auditor": "Eaccountability Audit Lead",
  "dispute_url": "https://github.com/elephant-accountability/trustmark/issues"
}
```

This is what procurement portals call. If this URL is down, every Trustmark cert in the field looks invalid. SLA: 99.9% uptime. Hosted on Fly with status page at `status.eaccountability.org`.

### Manifest contract (vendor-side)

`https://[vendor-domain]/.well-known/trustmark.json` returns JSON signed against Eaccountability's published JWKS. Includes: cert_id, tier, issued, expires, verification URL. The vendor-side manifest is for agent-discovery convenience; the source of truth is the verification URL on Eaccountability's domain.

### Revocation pathway

Triggers:
- Renewal lapse past 30-day grace.
- Discovery of evidence fraud (vendor submitted fabricated documentation).
- Material undisclosed change to the agent (mid-cycle architecture change without re-grading).
- Vendor-initiated: vendor wants to withdraw the cert (refund per Stripe terms; pro-rated).

Process: status flips to `revoked` at the verification URL. Reason is published (without commercially-sensitive detail). Vendor is notified 7 days before status flips except in fraud cases.

### Conflict-of-interest disclosure

Eaccountability runs the EVI methodology and the Trustmark methodology. Vendors who have paid consulting engagements with Eaccountability outside the Trustmark cert flow get a disclosure on their cert footer ("Vendor holds a separate consulting engagement with Elephant Accountability LLC; this audit was conducted by [audit lead name] who has no commercial role in that engagement"). The audit lead must be different from the consulting lead. If headcount makes that impossible, the cert is not issued.

### Capacity planning

At ~20 hr per Tier-2 cert, one full-time audit lead can clear ~80 Tier-2 certs/year (allowing for 30% non-billable time). At ~50 hr per Tier-3 cert, the same lead can clear ~30 Tier-3 certs/year. Mixed portfolio: ~50 Tier-2 + ~15 Tier-3 = $325K + $300K = $625K/yr revenue per audit lead at full utilization. Renewal revenue layers on top from year two onward.

### What the vendor sees that the buyer doesn't

- The remediation roadmap (Tier 3) is internal to the vendor — never published.
- The ISO alignment doc (Tier 3) is internal to the vendor — vendor controls whether to share it with their ISO auditor.
- The dispute history (all tiers) is public via GitHub RFC.
- The grade and verification URL are public; everything else is per the cert.

---

**Open questions for Chris before we ship the public version:**

1. **Tier 1 EVI tier thresholds locked?** Bronze/Silver/Gold cuts at 50/70/85 are guesses; need to confirm against the published EVI methodology.
2. **Stripe checkout fields beyond DUNS.** Anything else procurement teams need on the cert (vendor address? primary office country? entity type?).
3. **Verification URL hosting.** Currently assumed Fly. If we need higher SLA (procurement portals tend to retry-fail on transient outages), a CDN-fronted static manifest may be better than a live endpoint.
4. **Auditor named on cert.** Initial cohort will all be Chris. Once a second audit lead is hired, do we name them or "Elephant Accountability Audit Lead"?
5. **Mid-cycle re-grade pricing for Tier 2.** Currently $1,995. Real cost to deliver: ~6 hours. That's $332/hr — fine. Confirm.
