# Trustmark ↔ ISO/IEC 42001 alignment

How Trustmark certification aligns with ISO/IEC 42001:2023 (AI management systems). Trustmark is **not** ISO 42001 certification — that requires an accredited certification body. This document describes which Annex A controls a Trustmark cert provides evidence for.

For the deeper per-control mapping at the EVI surface level, see [`evi/spec/iso-42001-crosswalk.md`](https://github.com/elephant-accountability/evi/blob/main/spec/iso-42001-crosswalk.md).

---

## What Trustmark is, in ISO terms

Trustmark Verified and Premium tiers conduct an external-observability audit covering:

- Identity and authority surfaces.
- Agent-readiness surfaces (`llms.txt`, `agent-card.json`, MCP, etc.).
- Commercial readability and commerce plumbing.
- Conformance signals (third-party attestations, signed manifests, DNSSEC).

A subset of Annex A controls have an external-observability dimension. Trustmark evidences that subset. The remainder of Annex A is organizational, process, and lifecycle in nature, and is out of scope for any external audit.

## Annex A controls Trustmark partially evidences

| Annex A control | What Trustmark covers | What ISO 42001 still requires |
|---|---|---|
| **A.2.2** Policy for the development or use of AI | `llms.txt`-disclosed AI-use policy + Tier 3 ISO alignment doc | Documented organizational policy, governance committee, review cadence |
| **A.4.4** Tooling for AI systems | External capability declaration via `agent-card.json` and MCP Server Card | Internal tooling inventory, usage policy, lifecycle controls |
| **A.6.2.1** AI system requirements analysis | RFC 9727 api-catalog + Tier 3 ISO alignment doc on requirements posture | Documented requirements analysis process |
| **A.6.2.6** AI system deployment | Signed `.well-known/` manifests + verification URL liveness | Deployment process documentation, change-management records |
| **A.8.2** Information for users | `llms.txt`, `robots.txt` AI directives, terms of service | Per-stakeholder communication beyond agents (end-users, regulators, auditors) |
| **A.8.3** Reporting concerns | Public dispute process via GitHub RFC + verification URL `dispute_url` | AI-system-specific recourse channels for end-users |
| **A.9.3** Objectives for responsible use of AI | `robots.txt` AI directives + Tier 3 ISO alignment doc | Organizational responsible-use policy and review cadence |
| **A.10.3** Suppliers | Visible third-party attestations | Supplier-management process documentation |
| **A.10.4** Customers | Pricing exposure, tax/region disclosure, terms | Customer-facing-AI relationship documentation |

## Tier-3 ISO alignment doc

Trustmark Premium customers receive a **per-control ISO 42001 alignment document** as one of the four Premium deliverables. This document:

- Maps the vendor's current posture to each of the 38 Annex A control objectives.
- Identifies gaps, severity, and recommended remediation.
- Cites the evidence used for each control.
- Is approximately 25–40 pages.

The alignment doc is **not** ISO 42001 certification. It is the artifact a future ISO 42001 auditor uses as the input package when the vendor pursues formal certification through an accredited body.

## What Trustmark CANNOT substitute for

- **Internal-organization controls** (A.3): roles, reporting structure, governance committees.
- **AI impact assessment** (A.5): organizational AIA process, risk assessments.
- **Lifecycle process documentation** (A.6.2.2–A.6.2.5, A.6.2.7–A.6.2.8): development, validation, verification, deployment, operation, monitoring, recovery process docs.
- **Data lifecycle controls** (A.7.2, A.7.3, A.7.5, A.7.6): training data acquisition, processing, preparation, provenance.
- **Operational responsible-use process** (A.9.2): internal process documentation, training records.

These require an accredited audit. A vendor with Trustmark Gold + Premium tier can be Trustmark-certified and still not pass an ISO 42001 audit.

## Honest framing

When Trustmark customers describe their cert in procurement RFP responses, the recommended language is:

> "This site holds a Trustmark Verified [or Premium] certification at the Gold tier from Elephant Accountability LLC, scored against the published EVI methodology (eaccountability.org/methodology). Trustmark certification provides evidence for ISO/IEC 42001:2023 Annex A controls A.2.2, A.4.4, A.6.2.1, A.6.2.6, A.8.2, A.8.3, A.9.3, A.10.3, and A.10.4 as documented in the per-control alignment record (Premium tier only). Trustmark certification does not constitute ISO 42001 certification, which is issued only by accredited certification bodies."

That language is procurement-acceptable and is not overclaiming.

## Versioning

This alignment document version: **1.0** (matches Trustmark v2.0-draft + ISO/IEC 42001:2023).

When a new ISO 42001 amendment is published, this document is updated within 90 days. Changes do not bump the Trustmark issuance methodology version unless they reveal a measurement gap requiring a v2.x or v3 spec change.
