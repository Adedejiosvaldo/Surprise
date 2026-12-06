# Step 37 legal drafts: read this first

> **DRAFT FOR LEGAL REVIEW. NOT LEGAL ADVICE.** Written by an AI assistant from the PRD and the code in `ndpa-lens` as at
> 6 Dec 2026. A Nigerian lawyer must review every document before anything is published. Step 37 stays 👤 until their
> sign-off is recorded in `docs/stage1/tracker.md`.

## Files

| File | Becomes | Notes |
|---|---|---|
| `privacy-notice.md` | `/privacy` | Sightline as **controller** (accounts, leads, payments, public `/check`) |
| `cookie-notice.md` | `/cookies` | Matches the cookies the code sets today |
| `terms-of-service.md` | `/terms` | DPCO customer terms, credits, liability |
| `dpa.md` | `/dpa` (and a signable PDF) | Sightline as **processor** for DPCOs' client data |
| `acceptable-use-policy.md` | `/aup` | Scan only clients you're engaged by |
| `responsible-disclosure.md` | `/security` and `/.well-known/security.txt` | |
| `scanner-page.md` | `/scanner` (the URL in the scanner's user agent) | Identification and opt-out |
| `transfer-basis.md` | Internal record (not published) | NDPA Part VIII basis for hosting outside Nigeria |

## Blanks only you can fill (search for `{{`)

- `{{ENTITY_NAME}}`, `{{RC_NUMBER}}`, `{{REGISTERED_ADDRESS}}`: Sightline needs an incorporated entity before it signs DPAs.
- `{{DPO_NAME}}`, `{{PRIVACY_EMAIL}}` (suggest privacy@sightline.ng), `{{SECURITY_EMAIL}}` (security@sightline.ng),
  `{{SCANNER_EMAIL}}` (scanner@sightline.ng).
- `{{NDPC_REGISTRATION}}`: Sightline's own NDPC registration status/tier.
- `{{VPS_LOCATION}}`: the Hostinger data-centre country. `{{R2_LOCATION}}`: the R2 jurisdiction/location hint.
- `{{EFFECTIVE_DATE}}`, and the confirmed prices.

## Questions for the lawyer

1. **Roles.** Is Sightline a processor for DPCOs when scanning their clients' public websites, with the DPCO the controller
   (or itself a processor for the client)? The drafts assume Sightline is a processor (or sub-processor) for scan data.
2. **Lawful basis for scanning.** The scanner sees public pages only, but may capture incidental personal data
   (names or emails printed on pages, IP addresses of third-party endpoints). Is the DPCO's engagement plus legitimate interest enough?
3. **Liability cap** in the terms (drafted as fees paid in the previous 12 months) and the "not a legal opinion" disclaimer.
4. **Cross-border transfers** (`transfer-basis.md`): is the record adequate under NDPA ss.41–43 and GAID 2025?
5. **Public `/check` leads.** Routing a lead to a DPCO is sharing personal data with a third party. The draft relies on
   consent at the point of collection. Check the wording.
6. **Check catalogue sign-off.** Step 37 also asks for review of the C-01..C-20 findings' legal references. That's separate
   from these documents; send the catalogue with them.
7. **Sightline's own obligations.** NDPC registration tier, whether a DPO must be designated, CAR filing, RoPA, and the 72-hour
   breach process.

## Facts the drafts rely on (check they're still true before publishing)

- Cookies: `__Secure-ndpa.csrf` (CSRF, HttpOnly, Secure, SameSite=Lax) and Better Auth session cookies with prefix `ndpa`.
  No analytics or advertising cookies. Cloudflare Turnstile on `/check` and sign-up may set its own cookies.
- Scanner identifies as `Sightline evidence scanner (+https://sightline.ng/scanner)`.
- Retention follows PRD §9: accounts for life + 2 years; client contacts until deletion/contract end + 30 days; evidence
  3 years by default; public scan emails and IP hashes 180 days; payment records 6 years.
- Subprocessors: Hostinger, Cloudflare (DNS, Turnstile, R2), Resend, Sentry, Better Stack, Paystack, OpenRouter (and the
  model provider behind it), GitHub (code and container images, no customer data).

If any of these change in code, update the documents in the same PR.
