# Data Processing Agreement

> **DRAFT FOR LEGAL REVIEW. NOT LEGAL ADVICE.** Based on NDPA s.29 (processor obligations) and GAID 2025. Have the lawyer
> confirm whether this needs standard clauses for international transfers attached.

This Data Processing Agreement ("DPA") forms part of the Sightline Terms of Service between **{{ENTITY_NAME}}** ("Processor",
"Sightline") and the customer ("Controller"). Where the customer is itself a processor for its client, Sightline is a
sub-processor and the customer passes these commitments on.

## 1. Subject matter and duration

Sightline processes personal data to scan public websites the Controller names, produce evidence packs, store them, and
send messages the Controller asks it to send. It lasts as long as the Terms, plus any period of return or deletion.

## 2. The data

| Category | Data subjects | Examples |
|---|---|---|
| Client contact data | Staff of the Controller's clients | Names, work emails, roles |
| Incidental data in scans | Visitors to, or people named on, the scanned public website | Names or emails printed on public pages, identifiers in cookies or URLs created during the scan |
| User data | The Controller's staff using Sightline | Names, emails, actions in the audit log |

Scans visit public pages as an anonymous visitor. They don't log in, submit forms or attempt to access non-public data.
No special category data is intentionally processed. If it appears incidentally on a public page, it's stored only as part
of the evidence.

## 3. Sightline's obligations

Sightline will:

1. process personal data only on the Controller's documented instructions (these Terms and the Controller's use of the
   product), unless the law requires otherwise, in which case it will tell the Controller first if allowed;
2. make sure staff with access are bound by confidentiality;
3. apply the security measures in Annex 2;
4. use sub-processors only as in section 4;
5. help the Controller respond to data subject requests and meet its obligations on security, breach notification and
   impact assessments, taking into account the nature of the processing;
6. notify the Controller **without undue delay, and within 24 hours** of becoming aware of a personal data breach affecting the
   Controller's data, so the Controller can meet the 72-hour NDPC deadline (NDPA s.40);
7. at the end of the service, delete or return the data at the Controller's choice within 30 days, unless the law requires
   it to be kept;
8. make available the information needed to show compliance, and allow reasonable audits (normally by questionnaire and
   documents, at most once a year, with 30 days' notice, unless there's been a breach).

## 4. Sub-processors

The Controller authorises the sub-processors in Annex 1. Sightline will give at least 30 days' email notice of new
sub-processors. The Controller may object on reasonable data protection grounds; if it can't be resolved, the Controller may
end the affected service and receive a refund of unused credits. Sightline is responsible for its sub-processors meeting
equivalent obligations.

## 5. International transfers

Some sub-processors process data outside Nigeria. Sightline relies on the bases in NDPA Part VIII and keeps a record of
each transfer (available on request).

## 6. Retention

| Data | Default retention |
|---|---|
| Evidence packs and scan data | 3 years from creation (configurable by the Controller) |
| Client contact data | Until deleted by the Controller, or contract end + 30 days |
| Audit log | Life of the account + 2 years |

## Annex 1: sub-processors

| Sub-processor | Purpose | Data | Location |
|---|---|---|---|
| Hostinger | Application servers and database | All service data | {{VPS_LOCATION}} |
| Cloudflare | DNS, network security, bot protection (Turnstile), object storage (R2) for evidence files | Traffic metadata; evidence packs | {{R2_LOCATION}}; global network |
| Resend | Transactional email | Recipient emails, message content | United States {{CONFIRM}} |
| Sentry | Error tracking | Technical data, possibly user IDs | {{CONFIRM: EU / US}} |
| Better Stack | Uptime and logs | Technical data | {{CONFIRM}} |
| Paystack | Payments | Billing contact, payment metadata | Nigeria |
| OpenRouter (and the model provider it routes to) | AI-assisted analysis of public page text | Page text from scanned public websites | United States {{CONFIRM}} |

GitHub stores code and container images only, with no customer data, so it isn't listed.

## Annex 2: security measures

- TLS in transit; encryption at rest for the database and object storage.
- Tenant isolation using Postgres row-level security; separate scan workers with egress controls that block private network
  ranges (SSRF protection).
- Access on a least-privilege basis, with MFA for administrators, and an audit log of admin actions.
- Secrets encrypted (SOPS) and rotated when people leave.
- Evidence packs signed with Ed25519 for integrity.
- Backups encrypted and tested {{CONFIRM_FREQUENCY}}.
- Dependency updates and vulnerability scanning in CI; a responsible disclosure policy.
- A documented breach response plan with a 72-hour timeline.
