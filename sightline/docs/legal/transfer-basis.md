# Cross-border transfer record (internal)

> **DRAFT FOR LEGAL REVIEW. NOT LEGAL ADVICE.** An internal record, not a public page. Keep it current and show it to NDPC
> or a customer on request.

**Organisation:** {{ENTITY_NAME}} (Sightline) · **Prepared:** 6 Dec 2026 (draft) · **Owner:** {{DPO_NAME}} · **Review:** every
6 months and whenever a sub-processor changes.

## Law

NDPA 2023 Part VIII (ss.41–43): personal data may be transferred out of Nigeria only where the recipient is subject to a
law, binding corporate rules, contractual clauses, a code of conduct or a certification mechanism giving an adequate level
of protection, or where one of the s.43 conditions applies (for example consent after being told the risks, or the transfer
being necessary to perform a contract with the data subject). The NDPC can issue adequacy decisions and guidance; GAID 2025
adds documentation requirements. {{LAWYER: confirm the current NDPC adequacy list and whether any standard clauses are prescribed.}}

## Transfers

| # | Recipient | Country | Data | Why | Basis (draft) | Safeguards | Risk |
|---|---|---|---|---|---|---|---|
| 1 | Hostinger (VPS, database) | {{VPS_LOCATION}} | All service data | Main hosting | s.42 adequacy if the country has comparable law (e.g. an EU member state under GDPR) {{CONFIRM}}; otherwise contractual clauses | Provider DPA; encryption at rest; access control | Medium |
| 2 | Cloudflare (R2, Turnstile, network) | {{R2_LOCATION}}; global edge | Evidence packs; traffic metadata | Storage and security | Contractual clauses (Cloudflare DPA, including SCCs); s.42 | Encryption; R2 jurisdiction restriction set to {{EU}} | Medium |
| 3 | Resend | US | Recipient emails, message content | Email | Contractual clauses (provider DPA) | Minimal content in emails | Low |
| 4 | Sentry | {{EU/US}} | Technical data | Error tracking | Contractual clauses | PII scrubbing enabled {{CONFIRM}} | Low |
| 5 | Better Stack | {{CONFIRM}} | Technical data | Uptime and logs | Contractual clauses | Log redaction | Low |
| 6 | OpenRouter and model provider | US | Text of scanned public pages | AI assist | Contractual clauses; data is public page text | No account data sent; zero-retention / no-training setting {{CONFIRM}} | Low–medium |
| 7 | Paystack | Nigeria | Billing data | Payments | Not a transfer | n/a | n/a |

## Actions before publishing

1. Find and record the Hostinger data-centre location in the VPS panel, and the R2 bucket's jurisdiction setting.
2. Download and keep each provider's DPA (with the date) in a private folder.
3. Turn on Sentry PII scrubbing and confirm the OpenRouter routing settings (no data retention or training).
4. Decide with the lawyer whether to move the database to a Nigerian or EU location before the 2027 season if the current
   location has no adequacy basis.
5. Reflect the outcome in the privacy notice and DPA Annex 1.
