# Cookie notice

> **DRAFT FOR LEGAL REVIEW. NOT LEGAL ADVICE.** Check this list against the live site before publishing (open DevTools →
> Application → Cookies on sightline.ng, signed in and signed out).

*Effective {{EFFECTIVE_DATE}}*

We sell a tool that checks other websites' cookies, so we keep ours to the minimum. **sightline.ng uses only strictly
necessary cookies. We don't use analytics or advertising cookies,** so we don't show a consent banner.

| Cookie | Set by | Purpose | Lasts |
|---|---|---|---|
| `__Secure-ndpa.csrf` | Sightline | Protects forms against cross-site request forgery. HttpOnly, Secure, SameSite=Lax | Session {{CONFIRM}} |
| `ndpa.session_token` (and related `ndpa.*` cookies) | Sightline (Better Auth) | Keeps you signed in | Until you sign out or it expires {{CONFIRM_DURATION}} |
| Cloudflare cookies (for example `__cf_bm`, `cf_clearance`) | Cloudflare | Bot protection and security, on `/check` and sign-up (Turnstile) | Up to 30 minutes–1 year, per Cloudflare |

If we ever add analytics, we'll use a cookieless tool or ask for your consent first, and update this notice.

You can block or delete cookies in your browser settings, but you won't be able to sign in without the session and CSRF cookies.

Questions: {{PRIVACY_EMAIL}}.
