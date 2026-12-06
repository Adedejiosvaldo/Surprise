# The Sightline scanner (`/scanner`)

> **DRAFT FOR LEGAL REVIEW. NOT LEGAL ADVICE.** This page is the URL in the scanner's user agent. Check the wording against
> `packages/scan-engine` before publishing.

## Did Sightline visit your website?

If you saw this in your logs:

```
Sightline evidence scanner (+https://sightline.ng/scanner)
```

then a **licensed data protection professional (DPCO) or your own organisation** used Sightline to check how your website
handles personal data, usually as part of a data protection audit under the Nigeria Data Protection Act 2023.
Before every scan, the person running it must confirm they're engaged by the website owner (or are the owner).

## What the scanner does

- Visits your **public pages** in a normal browser, as an anonymous visitor would, usually 3 times: before answering your
  cookie banner, after accepting, and after rejecting.
- Records what a visitor's browser sees: cookies, network requests to third parties, screenshots, your privacy notice and
  consent banner.
- Visits a limited number of pages per scan, at a low rate {{CONFIRM_LIMITS}}.

## What it never does

- Log in, create accounts, or submit forms (including contact or newsletter forms).
- Try to find vulnerabilities, guess URLs, or get around access controls.
- Access private networks or non-public pages.
- Buy anything or send messages.

## robots.txt

{{CONFIRM_BEHAVIOUR: The scanner is an audit tool acting for the website owner, so it doesn't obey robots.txt rules meant for
search engine crawlers. / The scanner respects `User-agent: Sightline` rules in robots.txt.}} ⚖️ *Decide this with the
lawyer: honouring robots.txt is friendlier, but a site under audit could then block the evidence.*

## Stop or ask about a scan

If you own the website and didn't expect this, email **{{SCANNER_EMAIL}}** with your domain and the approximate time of the
visit. We'll:

- tell you whether a scan happened and confirm it was run by a licensed DPCO or your own organisation;
- tell the customer who ran it, and pause scans of your domain until they confirm they're engaged by you;
- block the domain permanently if no valid engagement is confirmed.

We reply within 3 working days. We can't share our customers' identities without their agreement, but we'll ask them to
contact you.

## Network details

Scans come from {{SCANNER_IP_RANGE or "our servers hosted by Hostinger in {{VPS_LOCATION}}"}}. The browser presents itself as
a recent desktop Chrome (so your site behaves as it does for real visitors) and adds the identifier above.

**Questions about data protection:** see our [privacy notice](/privacy).
