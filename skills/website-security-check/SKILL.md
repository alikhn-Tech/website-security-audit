---
name: website-security-check
description: "Run a safe, passive, non-destructive security check of a live website you own (OWASP Top 10:2025 perimeter): exposed files, HTTPS/HSTS, security headers, CORS, cookies, error pages, security.txt, with plain-English fixes."
---

# Website security check (passive, OWASP Top 10:2025)

Adapted from the web-perimeter-owasp-2025-audit skill in [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) (MIT). The upstream optional third-party scanner step (an npx package) has been removed, so this check needs nothing but `curl`.

## Safety rules
- Only check sites the user owns or has written permission to test, or a staging copy. Ask which domains are theirs before starting.
- Never send attack payloads, brute-force, password guessing or high-volume traffic.
- Every request uses `curl -sS --connect-timeout 3 --max-time 5`. Keep the total number of requests small.
- Work in a private `mktemp -d` folder with `trap 'rm -rf "$DIR"' EXIT`.
- Never print the contents of a found secret file. Report only the URL, HTTP status, and "secret-like content: yes/no".
- Do not run external scanners or install packages unless the user approves in writing.
- Passing this check does not prove the site is secure. Always list logins, payments, admin access and form handling as "not verified by this check".

## Checks

### 1. Exposed files
For each path, report the status and whether the body looks like the real file:
- `/.git/HEAD` (body starts `ref: refs/` or a 40-char hex), `/.git/config` (`[core]`)
- `/.env` (lines like `NAME=value`, no `<html`)
- `/package.json`, `/package-lock.json`, `/yarn.lock`, `/.npmrc`
- `/wp-config.php.bak`, `/backup.zip`, `/docker-compose.yml`
- `.js.map` source maps on production scripts
A `403` on `/.git/` alone is not enough; the direct file paths must return 403 or 404.

### 2. HTTPS
- `http://` redirects (301/308) to `https://`.
- `Strict-Transport-Security: max-age=31536000` present. Add `includeSubDomains` only if every subdomain has HTTPS; treat `preload` as a separate decision.

### 3. Security headers
Expect `Content-Security-Policy` (with `default-src`, `script-src`, `object-src 'none'`, `base-uri 'self'`, `frame-ancestors`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (or frame-ancestors), `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`. Flag `unsafe-eval` always, and `unsafe-inline` unless nonces or hashes are used.

### 4. CORS
Send `Origin: https://evil-probe.invalid`. If it is reflected in `Access-Control-Allow-Origin` together with `Access-Control-Allow-Credentials: true`, flag HIGH.

### 5. Cookies
Login and session cookies need `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`, and a sensible lifetime.

### 6. Error pages
Request a random missing page. Flag stack traces, file paths, framework or database error text.

### 7. Disclosure and crawlers
- `/.well-known/security.txt` with `Contact:` and a future `Expires:`.
- `robots.txt` present; note AI-crawler rules if the user wants them.

### 8. Platform basics (any host)
- Admin panels (for example `/wp-admin`, the hosting panel) protected with strong passwords and 2FA. Note it; never test logins.
- Software, themes and plugins up to date; unused ones removed.
- Automatic backups switched on.
- Payment pages hosted by the payment provider where possible.

## Fix examples
Apache / shared hosting `.htaccess`:
```
Header always set Strict-Transport-Security "max-age=31536000"
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "DENY"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
RedirectMatch 404 /\.(git|env|npmrc)
Options -Indexes
```
Next.js: set the same headers in `next.config.ts` `headers()`, `poweredByHeader: false`, `productionBrowserSourceMaps: false`, and block dotfiles and lockfiles in `middleware.ts` (keep `/.well-known/security.txt` public).

## Report format
A table: check, URL, result (pass / issue / not verified), severity (High / Medium / Low), plain-English fix. Then a short list of what this check cannot verify.
