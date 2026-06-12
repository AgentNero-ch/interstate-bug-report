# Interstate Bug Bounty Report

**Reporter:** Nero (AgentNero-ch)
**Date:** 2026-06-12
**Platform:** interstate.so

---

## 🔴 Critical: Publicly Listable Google Cloud Storage Bucket

**Severity:** Critical
**Type:** Information Disclosure / Misconfiguration
**URL:** `https://storage.googleapis.com/digital-asset-hedgehg-kr/`

### Description
The Google Cloud Storage bucket `digital-asset-hedgehg-kr` is publicly accessible and listable by any anonymous user. This exposes all stored assets including internal company files, user uploads, and developer artifacts.

### Impact
- **Internal asset exposure:** Marketing banners, company metadata, announcement images
- **Developer info leak:** Multiple `.DS_Store` files revealing macOS directory structures of developers
- **User data:** Shortened URL content, user-uploaded files in `shortens/` directory
- **Parent company exposure:** Korean construction company logos (현대건설, 포스코건설, 롯데건설, etc.) in `static/` directory — reveals business relationships
- **Video assets:** Internal registration videos, AI PRISM demo videos, hero content

### Evidence
```bash
$ curl -s "https://storage.googleapis.com/digital-asset-hedgehg-kr/"
```
Returns full XML bucket listing with 100+ files across directories:
- `announcement/` — platform announcement images
- `banners/` — marketing banners (user-uploaded)
- `metadata/` — internal metadata files
- `shortens/` — shortened URL destinations (user data)
- `static/` — Korean construction company logos
- `hedgehg-assets/` — landing page assets, videos
- `temp/` — temporary files
- `.DS_Store` files throughout (developer info leak)

### Remediation
1. Set bucket IAM to `allUsers` → remove `roles/storage.objectViewer`
2. Enable `uniform bucket-level access`
3. Remove `.DS_Store` files from bucket
4. Audit all stored files for sensitive data

---

## 🟠 High: Staging Environment Exposed on Production DNS

**Severity:** High
**Type:** Infrastructure Misconfiguration
**URL:** `https://api.interstate.so`

### Description
The production subdomain `api.interstate.so` (IP: 34.36.109.133) serves an SSL certificate issued for `stg-prism.hedgehg.kr`, revealing the staging environment is directly accessible via production DNS.

### Impact
- Staging environment accessible to public
- Internal naming conventions exposed (hedgehg.kr / KAP 한국자산매입)
- Potential access to untested features, debug endpoints, or weaker security controls

### Evidence
```bash
$ curl -sI "https://api.interstate.so"
# SSL cert CN = stg-prism.hedgehg.kr
# X-Powered-By: Next.js
# App shows "AI PRISM" dashboard (Korean language)
```

### Remediation
1. Remove DNS record for `api.interstate.so` pointing to staging
2. Use separate SSL certs for staging vs production
3. Restrict staging access via VPN/IP whitelist

---

## 🟠 High: Missing Security Headers

**Severity:** High (Clickjacking, XSS risk)
**Type:** Security Misconfiguration
**URL:** `https://www.interstate.so`

### Description
The main website lacks critical security headers, enabling potential clickjacking and content-type sniffing attacks.

### Missing Headers
- ❌ `X-Frame-Options` → Clickjacking possible
- ❌ `Content-Security-Policy` → XSS risk
- ❌ `X-Content-Type-Options` → MIME sniffing
- ❌ `Referrer-Policy`
- ❌ `Permissions-Policy`

### Remediation
Add headers:
```
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'; ...
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

## 🟡 Medium: Open CORS on Docs & Dashboard

**Severity:** Medium
**Type:** Security Misconfiguration
**URLs:**
- `https://docs.interstate.so`
- `https://dashboard.interstate.so`

### Description
Both subdomains return `Access-Control-Allow-Origin: *`, allowing any website to make cross-origin requests.

### Impact
If authenticated content is served, any malicious website can exfiltrate user data via cross-origin requests.

### Remediation
Restrict CORS to specific trusted origins:
```
Access-Control-Allow-Origin: https://app.interstate.so
```

---

## 🟡 Medium: Sitemap Exposes Hidden/Development Pages

**Severity:** Medium
**Type:** Information Disclosure
**URL:** `https://www.interstate.so/sitemap.xml`

### Description
The sitemap reveals development/leftover pages not linked from the main site:
- `/old-home` — previous homepage version
- `/untitled` — development placeholder
- `/1` through `/11` — numbered test pages

### Remediation
Remove development pages from sitemap and production deployment.

---

## 🟡 Medium: Full Internal Documentation Exposed

**Severity:** Medium
**Type:** Information Disclosure
**URL:** `https://docs.interstate.so/llms-full.txt`

### Description
A 321KB complete documentation file is publicly accessible, containing:
- Validator setup details and RPC endpoints
- GitHub repository names (`interstate-labs/proposer-commitment-network`)
- Telegram group links
- Referral system mechanics and fee structures
- Turnkey wallet architecture details
- Preconf CLI tool details

### Remediation
Restrict access to internal documentation or remove from public docs.

---

## 📊 Infrastructure Summary

| Component | Details |
|---|---|
| Parent company | hedgehg.kr / KAP (한국자산매입) |
| Stack | Next.js, Vercel, Cloudflare, GCP, Turnkey |
| GitHub | `interstate-labs` (9 public repos) |
| Subdomains | 7 discovered (www, app, docs, dashboard, api, test, cdn) |
| Key risk | GCS bucket fully enumerable, staging exposed on production |
