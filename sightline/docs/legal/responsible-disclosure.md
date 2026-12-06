# Responsible disclosure policy

> **DRAFT FOR LEGAL REVIEW. NOT LEGAL ADVICE.** Also publish `/.well-known/security.txt` (below).

We welcome reports from security researchers. If you think you've found a vulnerability in Sightline, please tell us.

**Report to:** {{SECURITY_EMAIL}} (PGP key: {{OPTIONAL}}).
Include what you found, the steps to reproduce it, and the impact you think it has.

## Our promise

- We'll acknowledge your report within **3 working days** and give you an update within **10 working days**.
- We'll keep you informed while we fix it and credit you (if you want) once it's fixed.
- If you act in good faith under this policy, we won't take legal action against you or ask authorities to.

## In scope

`sightline.ng`, `app.sightline.ng`, `api.sightline.ng` {{CONFIRM_HOSTS}}, and the Sightline scanner.

## Please don't

- access, change or delete other customers' data (use test accounts you create; stop and report once you can show impact);
- run denial-of-service tests, high-volume automated scans, or social engineering against staff or customers;
- test physical security or third-party services we use (report those to the provider);
- publish details before we've fixed the issue, or before 90 days have passed, whichever is sooner, unless we agree.

## Out of scope

Missing security headers with no demonstrated impact, self-XSS, clickjacking on pages with no sensitive actions, rate
limiting on non-sensitive endpoints, and reports from automated tools with no proof of impact.

We don't run a paid bug bounty at the moment.

## security.txt

```
Contact: mailto:{{SECURITY_EMAIL}}
Expires: {{EXPIRY, e.g. 2027-12-31T23:59:00.000Z}}
Preferred-Languages: en
Canonical: https://sightline.ng/.well-known/security.txt
Policy: https://sightline.ng/security
```
