# Trustmark

Open specification for the Elephant Accountability Trustmark — an independent agent-readiness certification mark for B2B websites.

## What it is

A Trustmark is a third-party-issued certification that a website meets a defined set of agent-discoverability surfaces and machine-commerce-readiness signals. Three tiers (Bronze, Silver, Gold), each with explicit gate criteria. Issued under the Elephant Accountability methodology — see [`elephant-accountability/evi`](https://github.com/elephant-accountability/evi) for the underlying scoring spec.

## Status

- v1 issuance in production at [eaccountability.org/trustmark](https://eaccountability.org/trustmark)
- v2 spec ships alongside EVI v2 in Q2 2026

## What's in this repo

- `spec/trustmark-v1.md` — v1 issuance criteria (current)
- `spec/trustmark-v2.md` — v2 draft (Bronze ≥50, Silver ≥70, Gold ≥85, with axis-minimum gates and auto-fail conditions)
- `spec/badge-embed.md` — how a certified business embeds the Trustmark badge
- `spec/verification.md` — how a third party verifies a displayed Trustmark
- `spec/iso-42001-alignment.md` — ISO 42001 Annex A controls supported as evidence
- `assets/badges/` — official SVG badge artwork for each tier

## Important — what Trustmark is and is not

- **It is** an independent agent-readiness audit certification issued by Elephant Accountability under the published EVI methodology.
- **It is not** ISO/IEC 42001 certification. ISO 42001 is issued only by accredited certification bodies. See `spec/iso-42001-alignment.md` for the controls Trustmark supports as evidence.
- **It is not** SOC 2, ISO 27001, or any government-recognized accreditation.

## License

MIT (spec) / CC-BY-4.0 (badge artwork — attribution required, no false representation of certification status).

---

Maintained by [Elephant Accountability](https://eaccountability.org). Issuance inquiries: chris@eaccountability.org.
