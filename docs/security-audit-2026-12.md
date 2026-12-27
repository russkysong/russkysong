# russkysong.com — External security audit (handoff report)

- **Date:** 27–28 Dec 2026 (KST) · **Auditor:** Hermes Agent · **Status:** read-only external review; no authenticated dashboard access, nothing changed
- **Estate:** `russkysong.com` + 5 subdomains, live `*.pages.dev` twins, DNS/TLS/email auth, 6 public GitHub repos
- **Hosting:** static Cloudflare Pages behind a Cloudflare zone (`Server: cloudflare`). No origin IP, no server auth, no database, no cookies set. All findings are header/DNS/host-config; one live unauthenticated compute endpoint was found on `twocolumn` (F-07).
- **Verdict:** solid baseline; no critical issues, no exposed files, no leaked secrets. 7 medium + 6 low + 1 info items, all fixable in the Cloudflare dashboard, `_headers` files, or DNS. One repo (blackbar) is the clear deep-audit candidate (section 8).

---

## 1. Asset inventory

| Host | What it is | Stack | Sitemap URLs | `pages.dev` twin | HSTS | CSP | Permissions-Policy |
|---|---|---|---:|---|---|---|---|
| `russkysong.com` | apex → 301 to `https://www.russkysong.com/` | CF | — | `russkysong.pages.dev` → 301 to www | yes (preload) | (www's, nonce-based) | yes |
| `www.russkysong.com` | portfolio hub, links all subdomains | static HTML | 10 | — | yes (preload) | **nonce-based** | yes |
| `twocolumn.russkysong.com` | bilingual docx tool (hosted app `/app/` calls `/api/translate`) | Svelte + Pages Function | 7 | `twocolumn.pages.dev` (200) | yes (preload) | `script-src 'self'` | yes |
| `readoutkorea.russkysong.com` | 572-pattern Korea law tracker | Next.js 15 static export (`output: 'export'`) | 585 | not live (NXDOMAIN) | yes (preload) | `script-src 'unsafe-inline'` | yes |
| `readoutrussia.russkysong.com` | 777 English digests of Russian statements | static HTML + 48 KB inline JS | 1437 | `readoutrussia.pages.dev` (200) | yes (preload) | `script-src 'unsafe-inline'`, `connect-src https:` | yes |
| `blackbar.russkysong.com` | local document redaction tool | static HTML + walkthrough.js | 3 | `blackbar.pages.dev` (200) | yes (preload) | `script-src 'unsafe-inline'`, `connect-src https:` | yes |
| `kotodana.russkysong.com` | Japanese reader (single-file 750 KB pages) | static HTML, inline JS/CSS | 53 | `kotodana.pages.dev` (200) | yes (preload) | **none** | **none** |
| `legaldoomscrolling.pages.dev` | side project linked from www (not in the zone) | static HTML | — | — | yes (no preload) | `script-src 'unsafe-inline'`, `connect-src https:` | yes |

Third parties referenced: `js.prosopo.io` (www), `www.youtube.com`, `static.cloudflareinsights.com`, `fonts.googleapis.com`/`fonts.gstatic.com`, `us.i.posthog.com` (readoutrussia, readoutkorea), `huggingface.co` / `*.hf.co` (readoutkorea connect-src), `github.com`.

---

## 2. Verified good (evidence)

| Check | Result |
|---|---|
| TLS | TLS 1.3 `TLS_AES_256_GCM_SHA384` and TLS 1.2 `ECDHE-ECDSA-CHACHA20-POLY1305` both work. TLS 1.0/1.1 not offered by this client (`-tls1`/`-tls1_1` → "no protocols available"); dashboard min-TLS not inspected |
| Certificates | Every host valid, Google Trust Services `WE1`; `www` SAN `www.russkysong.com` exp 2027-02-26; apex SAN `russkysong.com, *.russkysong.com`; subdomains named, exp 2027-02-18 / 2027-02-24 |
| HTTPS only | `http://www` → 301 `https://www`; `https://russkysong.com` → 301 `https://www.russkysong.com` |
| HSTS | `max-age=31536000; includeSubDomains; preload` on all 6 custom hosts + apex |
| DNSSEC | DS present: `2371 13 2 42f1e3a857cd1cd5955551c63185de66df7d95c2e3e73bc8f2b81fb350e43302` |
| Email auth | SPF + DKIM `cf2024-1._domainkey` + DMARC `p=reject` present (Cloudflare Email Routing; MX `route1/2/3.mx.cloudflare.net`, priorities 23/3/70) |
| Methods | `OPTIONS/POST/PUT/PATCH/DELETE/TRACE` → 405 on static hosts |
| Exposed files | `/.git/HEAD` 403, `/.git/config` 403, `/.env`, `/.env.production`, `/.env.local` 403; `backup.zip`, `db.sql`, `package.json`, `server.js`, `vercel.json`, `netlify.toml`, `.DS_Store`, `.svn/entries`, `admin/`, `login`, `api/`, `/assets/` all 404 |
| Open redirect | `//evil.example` → 404, `%2F%2Fevil.example` → 404, `?url=…` → 200 no redirect, `/index.html?next=//evil.example` → 308 to same-origin `/?next=…` |
| Cookies | none set on any host (no session/CSRF surface) |
| `security.txt` | present on all 6 custom hosts (contents differ, see F-13) |
| DNS hygiene | no wildcard DNS (`zzz-random-test` NXDOMAIN), no CNAMEs on the 6 hosts (no dangling-CNAME takeover), 13 common subdomain probes all NXDOMAIN, crt.sh shows only `russkysong.com`, `*.russkysong.com`, `www` |
| Repos | no secrets: regex hits were test-fixture strings (`AstraReviewSecret8472`, `ZypherFootnote99`, …) and prose false positives; `npm audit --package-lock-only --omit=dev` = **0 vulnerabilities** on readoutkorea and twocolumn; readoutkorea publish workflow pins actions by SHA with `permissions: contents: read` |

---

## 3. Findings

| # | Sev | Where | Issue | Fix |
|---|---|---|---|---|
| F-01 | Med | `kotodana.russkysong.com`, `kotodana.pages.dev` | Only host with **no CSP and no Permissions-Policy**; it also serves the biggest inline-JS pages (~750 KB single-file readers). `kotodana.pages.dev` additionally sends **no HSTS** | Add the `_headers` block in §5.2 (HSTS + PP + CSP); fix `kotodana/site/_headers` so the twin inherits HSTS |
| F-02 | Med | readoutkorea, readoutrussia, blackbar, legaldoomscrolling.pages.dev | `script-src 'unsafe-inline'` makes the CSP useless against injected script. readoutrussia ships 48 KB of inline JS; blackbar ~2.6 KB; readoutkorea has Next.js RSC inline scripts | Move inline JS to external files or hash it: `script-src 'self' 'sha256-…'` (see §5.3) |
| F-03 | Med | readoutrussia, blackbar, legaldoomscrolling.pages.dev | `connect-src 'self' https:` — any HTTPS host is a valid exfiltration sink if script is injected | Narrow to real endpoints (§5.3): readoutrussia → `'self' https://us.i.posthog.com https://cloudflareinsights.com`; blackbar → `'self' https://cloudflareinsights.com` |
| F-04 | Med | DNS | **No CAA record** — any CA may issue for `russkysong.com` / `*.russkysong.com` | Add CAA (§5.1) covering the CAs actually used: `pki.goog`, `letsencrypt.org`, plus `iodef` |
| F-05 | Med | DNS | SPF ends `~all` (softfail); DMARC `v=DMARC1; p=reject;` has **no `rua=`** → spoofing attempts and failures are invisible | SPF → `-all`; DMARC → `v=DMARC1; p=reject; sp=reject; rua=mailto:admin@russkysong.com; fo=1` |
| F-06 | Med | DNS | **No MTA-STS and no TLS-RPT** (`_smtp._tls` and `_mta-sts` empty) → inbound mail can be downgraded to plaintext by an on-path attacker | Add `_smtp._tls` TXT + `_mta-sts` TXT and host the policy file (§5.1); start `mode: testing`, then `enforce` |
| F-07 | Med | `twocolumn.russkysong.com` `/api/translate` | Public **unauthenticated** Pages Function calling Workers AI. `OPTIONS` → 204, `POST` with `{"texts":["hello"],"source":"en","target":"kr"}` → 200 with a translation (`engine: workers-ai`, models `gemma-4-26b`, `mistral-small-3.1`). Response has **no rate-limit headers**, `Access-Control-Allow-Origin: *`, allows request header `X-DD-Unlock` (selects DeepL when a valid token is sent). Handler source `functions/api/translate.ts` is **not in the public repo** (only `functions/lib/*`) → unreviewable | Cloudflare Rate Limiting rule on path `/api/translate` (e.g. 20 req/min/IP or 6 req/min + Turnstile), daily cap per IP keyed in KV, alert on Workers AI usage; publish `functions/api/translate.ts`; keep unlock tokens private |
| F-08 | Low | alternate entry points | Live `*.pages.dev` twins bypass zone-level WAF/rate-limit/custom rules: `blackbar`, `twocolumn`, `kotodana`, `readoutrussia`, `legaldoomscrolling` return 200 (only `russkysong.pages.dev` 301s to www). `kotodana.pages.dev` has no HSTS. Duplicate-indexable SEO too | Keep twins on identical `_headers`; if a twin must not be public, add a Pages redirect rule or Access policy; treat them as known mirrors in WAF design |
| F-09 | Low | `www` HSTS | Sends `preload` but `russkysong.com` is **absent from Chromium's preload list** (grep count 0 in `transport_security_state_static.json`) | Submit at hstspreload.org after F-01/F-04 land, or drop the `preload` token |
| F-10 | Low | readoutrussia (+ readoutkorea) | PostHog project key `phc_qJTMbMsKLQBoMrjTXwJY6MoiZTtXSZ4LXXKzKBNVPoSD` is in public HTML (`usage-counts.js` posts to `https://us.i.posthog.com/i/v0/e/`). By design public, but anyone can inject fake events → polluted counts / quota burn | PostHog ingestion rate limit + project quota; no rotation needed |
| F-11 | Low | all hosts | Dead config: `meta name="agent:endpoint"` + `agent:instructions` advertise `/.well-known/search?q=` on kotodana, readoutkorea, readoutrussia, twocolumn, blackbar — every host returns **404** "Search for Agents is turned on for this zone, but no AI Search instance is configured to serve this hostname." www `robots.txt` `Disallow: /ccna/` and `/api/` both 404; its own comment says the CF managed robots.txt toggle should be off | Remove the meta tags (or configure an AI Search instance and rate-limit it first — it would be a public unauthenticated endpoint with AI cost); delete stale Disallow lines; confirm zone managed-robots toggle |
| F-12 | Low | all hosts | CSPs lack `frame-ancestors` (rely on legacy `X-Frame-Options: SAMEORIGIN`); no COOP/CORP; `Access-Control-Allow-Origin: *` on all HTML/JSON (harmless now, risky if auth is ever added) | Add `frame-ancestors 'self'` to every CSP; add `Cross-Origin-Opener-Policy: same-origin`; drop wildcard ACAO unless needed |
| F-13 | Low | kotodana `security.txt` | Missing `Expires` (required by RFC 9116) and `Canonical`; only Contact + Preferred-Languages. No host has `Policy:`/`Encryption:` | Copy the www file (or per-host Canonical) and add optional fields if available |
| F-14 | Info | readoutkorea | Hashed assets under `/_next/static/*` served `max-age=14400, must-revalidate` instead of `max-age=31536000, immutable` (perf). No `integrity=` on any external script (CF-injected scripts can't have SRI; prosopo/youtube optional) | Add cache header block; add SRI where the source is stable (skip CF-injected) |
| F-15 | Info | static hosting | HTML is `Cache-Control: public, max-age=0, must-revalidate` (www HTML `private, no-store`) — fine | — |

---

## 4. Remediation order

1. **DNS in one pass** (F-04, F-05, F-06, F-09 later): CAA + SPF `-all` + DMARC `rua` + TLS-RPT + MTA-STS records. Low risk, immediate spoofing/cert hardening.
2. **`kotodana/site/_headers`** (F-01): add HSTS + Permissions-Policy + CSP with hashes (or externalized JS). Test, then submit HSTS preload (F-09).
3. **Tighten CSP on the three static apps** (F-02, F-03) and add `frame-ancestors 'self'` everywhere (F12). Test with `Content-Security-Policy-Report-Only` first.
4. **Rate-limit `/api/translate`** (F-07) and commit `functions/api/translate.ts` to the repo.
5. **Cleanups** (F-08 twins headers, F-11 dead meta/robots, F-13 security.txt, F-10 PostHog quota, F-14 cache/SRI).
6. **Dashboard checklist** (section 6) — items not testable from outside.

---

## 5. Exact values to paste

### 5.1 DNS (Cloudflare → DNS → Records)

| Type | Name | Value | TTL |
|---|---|---|---|
| CAA | `@` | `0 issue "pki.goog"` | auto |
| CAA | `@` | `0 issue "letsencrypt.org"` | auto |
| CAA | `@` | `0 iodef "mailto:admin@russkysong.com"` | auto |
| TXT | `@` (edit existing SPF) | `v=spf1 include:_spf.mx.cloudflare.net -all` | auto |
| TXT | `_dmarc` (edit) | `v=DMARC1; p=reject; sp=reject; rua=mailto:admin@russkysong.com; fo=1` | auto |
| TXT | `_smtp._tls` | `v=TLSRPTv1; rua=mailto:admin@russkysong.com` | auto |
| TXT | `_mta-sts` | `v=STSv1; id=2026122801` (bump `id` on every policy change) | auto |
| CNAME/A | `mta-sts` | point to the Pages project that hosts the policy file (must resolve + serve HTTPS) | auto |

MTA-STS policy file at `https://mta-sts.russkysong.com/.well-known/mta-sts.txt` (start with `mode: testing` for a week, then `enforce`):

```
version: STSv1
mode: enforce
mx: route1.mx.cloudflare.net
mx: route2.mx.cloudflare.net
mx: route3.mx.cloudflare.net
max_age: 604800
```

Keep the existing `google-site-verification` TXT. No wildcard DNS exists today — keep it that way.

### 5.2 `kotodana/site/_headers` (replace the current 3-header file; fixes F-01)

```
/*
  Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  X-Frame-Options: SAMEORIGIN
  Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
  Content-Security-Policy: default-src 'self'; base-uri 'self'; form-action 'self'; frame-ancestors 'self'; object-src 'none'; script-src 'self' 'sha256-<HASH1>' 'sha256-<HASH2>'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; media-src 'self'; connect-src 'self'; worker-src 'self'; frame-src 'none'
```

Hashes: for each inline `<script>` block, compute `openssl dgst -sha256 -binary block.js | openssl base64 -A` and prefix `sha256-`. Note Cloudflare injects an inline bot-detection script into these pages — either include its hash too, or turn off the zone script injection, or ship `Content-Security-Policy-Report-Only` until the console/report shows the exact hashes. Best long-term: move the reader JS out of the HTML into `/assets/*.js` and use `script-src 'self'`.
Keep the existing `Cache-Control` blocks for `/audio/*` and `/covers/*`.

### 5.3 CSP tightenings (F-02, F-03, F-12)

Replace `'unsafe-inline'` with hashes or external files:

- **blackbar**: the inline blocks are ~2.6 KB (plus CF's). Externalize → `script-src 'self' 'wasm-unsafe-eval' https://static.cloudflareinsights.com`; connect-src → `'self' https://cloudflareinsights.com`.
- **readoutrussia**: move the 48 KB inline `<script>` to `/static/js/app.js` (it already loads `/static/js/usage-counts.js`). Then `script-src 'self' https://static.cloudflareinsights.com`; connect-src → `'self' https://us.i.posthog.com https://cloudflareinsights.com`.
- **readoutkorea**: Next.js static export emits per-page inline RSC scripts, so hashes are impractical per page. Options, in order: (a) serve a nonce from a tiny Pages Function (breaks pure-static hosting but keeps export), (b) leave `'unsafe-inline'` and compensate with F-12 + F-03 tightening, (c) test `script-src` hashes via Report-Only on 3 representative routes. Its connect-src is already tight (`'self'`, cloudflareinsights, `us.i.posthog.com`, huggingface/hf.co).
- **legaldoomscrolling.pages.dev** (outside the zone): same treatment as blackbar.
- Add `frame-ancestors 'self'` to every CSP (including www's nonce CSP, which currently has none).

Every host should end with the same baseline (www already matches the nonce pattern):

```
/*  (baseline)
  Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  X-Frame-Options: SAMEORIGIN
  Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
  Content-Security-Policy: … (per host, with frame-ancestors 'self')
```

HSTS preload eligibility is satisfied once every subdomain serves HTTPS + HSTS (all 6 already do; skip `kotodana.pages.dev` for the preload check since preload only applies to the `russkysong.com` subtree). Submit at https://hstspreload.org once stable.

---

## 6. Only visible in the Cloudflare dashboard (not tested)

- SSL/TLS mode **Full (strict)**; Minimum TLS **1.2**; HSTS on (max-age 31536000, includeSubDomains, preload) at zone level; Always Use HTTPS; Automatic HTTPS Rewrites.
- WAF: managed ruleset enabled, Bot Fight Mode, Security Level, any custom rules; add the `/api/translate` rate-limit rule (F-07).
- For each Pages project: confirm the latest deploy includes the `_headers` file (kotodana twin missing HSTS proves that project is not deploying its `_headers`, or the file lacks it).
- Zone `Search for Agents` / AI Search toggle (F-11), managed `robots.txt` toggle, Email Routing SPF/DKIM settings (re-check TXT after editing so the CF-managed records stay consistent).
- Registrar: registrar lock, 2FA, DNSSEC enabled (DS exists), Cloudflare API token scope (Pages:Edit only) and 2FA on GitHub.

---

## 7. Deep-audit repo recommendation (for the security plugin)

Run `hermes-security:security-audit` in **deep** mode (explicit budget, 3 passes) on, in order:

1. **`russkysong/blackbar` — do this one first.**
   56 k LOC Python + 6.5 k TSX/TS, the largest and highest-risk codebase. It parses untrusted documents in 9+ formats (PDF, PNG/JPEG/TIFF/BMP/GIF/WebP, DOCX, PPTX, XLSX, legacy DOC, HWP/HWPX, HTML, MD), runs OCR, shells out to LibreOffice, keeps temp files, and exposes a **local Flask API on 127.0.0.1** (CSRF / DNS-rebinding surface). Its entire promise is confidentiality ("secrets stay local"), so any parser/temp-file/logging bug leaks exactly what users came to hide. `tests/` already contains adversarial fixtures (`test_proof_content_attacks.py`, `test_pdf_incremental_safety.py`, `test_export_privacy.py`).
   Look for: ZIP/XML handling in docx/pptx/xlsx/hwpx (zip bombs, path traversal, XXE/DTD), PDF parser edge cases, subprocess argv injection into LibreOffice, temp-file permissions + cleanup, 127.0.0.1 server auth/Origin checks, detection-regex DoS, redaction residue in metadata/notes/hidden sheets/formulas.
2. **`russkysong/readoutrussia` — second.**
   13.6 k LOC Python: `requests` + BeautifulSoup + `yt-dlp` ingest **untrusted remote content**, `markdown` + `bleach` render it into HTML that is published on `readoutrussia.russkysong.com`, where today CSP is `'unsafe-inline'` + `connect-src https:` — a sanitizer gap becomes stored XSS on your own domain. Also a Flask app (`app.py`, port 5100) and a local model pipeline.
   Look for: bleach allowlist vs. markdown pipeline ordering, attribute/URL sanitization, ingestion URL handling (SSRF, redirects, file://), yt-dlp argument injection, template output escaping in `topic_pages.py`/`templates/`, Flask routes if ever exposed.
3. **`russkysong/twocolumn` — after committing `functions/api/translate.ts`.**
   The public endpoint's handler is not in the repo today (`functions/lib/*` only), so a repo audit can't cover the live server code. Audit `src/engine.ts`, upload/document parsing (`document-extract.ts`, `bilingual*.ts`) and `functions/lib/*` for the boundary, then re-run on the full server function: request size/char caps, prompt/glossary injection into Workers AI, unlock-token comparison timing, error-message leakage, budget/key handling.
4. **`russkysong/kotodana`** (10 k LOC Python, offline build kit that turns a user-supplied Japanese HTML chapter into reader pages) — check HTML/tag injection and path handling in the build step; local tool, lower reach.
5. **`russkysong/readoutkorea`** (37 k LOC TS, static export, no runtime input besides the URL) — standard scan is enough; low runtime reach. **`russkysong/russkysong`** is static HTML/CSS, no code. Skip `kotodana-ace-attorney` and `susato-desktop-companion` (no deployed homepage).

Suggested first command for the main worker: standard/deep scan on `blackbar`, budget for 3 deep passes, with the F-02/F-03/F-07 findings above as context for the config side.

---

## 8. Re-verification commands

```bash
# headers per host
curl -sSIL --max-time 30 https://kotodana.russkysong.com/ | grep -iE '^HTTP|^strict-transport|^content-security-policy:|^permissions-policy|^x-frame|^referrer|^access-control'
# the live translate endpoint (expect 200 + engine workers-ai, and rate-limit headers once F-07 is fixed)
curl -sS -X POST -H 'content-type: application/json' -d '{"texts":["hello"],"source":"en","target":"kr"}' https://twocolumn.russkysong.com/api/translate
# DNS after fixes (expect CAA, -all SPF, DMARC rua, _smtp._tls, _mta-sts)
for t in CAA TXT; do curl -sS -H 'accept: application/dns-json' "https://cloudflare-dns.com/dns-query?name=russkysong.com&type=$t"; done
curl -sS -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=_dmarc.russkysong.com&type=TXT'
curl -sS -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=_smtp._tls.russkysong.com&type=TXT'
# HSTS preload membership (must be from Chromium's list, not the header)
curl -sS https://raw.githubusercontent.com/chromium/chromium/main/net/http/transport_security_state_static.json | grep -c '"name": "russkysong.com"'
```

---

## Appendix A — Current header baseline (captured 2026-12-27, UTC)

- `www.russkysong.com`: HSTS preload; `Content-Security-Policy: default-src 'self'; base-uri 'self'; form-action 'self'; object-src 'none'; script-src 'self' 'nonce-<random>' 'wasm-unsafe-eval' blob: https://js.prosopo.io https://www.youtube.com https://static.cloudflareinsights.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' data: https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https://prosopo.io https://*.prosopo.io https://cloudflareinsights.com; worker-src 'self' blob:; frame-src https://www.youtube.com https://www.youtube-nocookie.com https://prosopo.io https://*.prosopo.io`; Permissions-Policy camera/mic/geo/payment; Referrer-Policy strict-origin-when-cross-origin; nosniff; XFO SAMEORIGIN; ACAO `*`; HTML `Cache-Control: private, no-store`.
- `twocolumn.russkysong.com`: CSP `script-src 'self' 'wasm-unsafe-eval' https://static.cloudflareinsights.com; style-src 'self' 'unsafe-inline'; font-src 'self' data:; img-src 'self' data: blob:; connect-src 'self' https://cloudflareinsights.com https://*.cloudflareinsights.com; worker-src 'self' blob:; frame-src 'none'` + PP + HSTS preload.
- `readoutkorea.russkysong.com`: CSP `script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval' https://static.cloudflareinsights.com; style-src 'self' 'unsafe-inline'; font-src 'self' data:; img-src 'self' data: blob: https:; connect-src 'self' https://cloudflareinsights.com https://*.cloudflareinsights.com https://us.i.posthog.com https://huggingface.co https://*.hf.co; worker-src 'self' blob:; frame-src 'none'` + PP + HSTS preload.
- `readoutrussia.russkysong.com`: CSP `script-src 'self' 'unsafe-inline' https://static.cloudflareinsights.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com data:; img-src 'self' data: blob: https:; connect-src 'self' https:; worker-src 'self' blob:; frame-src 'none'` + PP + HSTS preload.
- `blackbar.russkysong.com`: CSP `script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval' https://static.cloudflareinsights.com; style-src 'self' 'unsafe-inline'; font-src 'self' data:; img-src 'self' data: blob: https:; connect-src 'self' https:; worker-src 'self' blob:; frame-src 'none'` + PP + HSTS preload.
- `kotodana.russkysong.com`: only HSTS preload + XFO + Referrer-Policy + nosniff + ACAO `*`. **No CSP, no Permissions-Policy.**
- `kotodana.pages.dev`: XFO + Referrer-Policy + nosniff + ACAO `*`. **No HSTS, no CSP, no PP.**
- `blackbar.pages.dev`, `twocolumn.pages.dev`, `readoutrussia.pages.dev`, `legaldoomscrolling.pages.dev`: same CSP/PP as their custom domains; HSTS `max-age=31536000; includeSubDomains` (no `preload`).

## Appendix B — DNS / TLS evidence

- NS `huxley.ns.cloudflare.com`, `collins.ns.cloudflare.com`; A `104.21.9.188`, `172.67.131.4`; AAAA `2606:4700:3037::6815:9bc`, `2606:4700:3034::ac43:8304` (Cloudflare anycast, no origin to bypass)
- TXT `v=spf1 include:_spf.mx.cloudflare.net ~all`; `google-site-verification=c11NQ1oSsJJPTiU6ijkWvjuoOlxB4EG1jNboPEq2xhg`
- `_dmarc` `"v=DMARC1; p=reject;"`; `cf2024-1._domainkey` TXT present (`v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkq…`); `_smtp._tls` none; `_mta-sts` none; CAA none; DS present (DNSSEC on)
- SPF include expands to `v=spf1 ip4:104.30.0.0/19 ip6:2405:8100:c000::/38 ~all`
- Certificates: issuer `C=US, O=Google Trust Services, CN=WE1`; www exp 2027-02-26; twocolumn/blackbar/kotodana exp 2027-02-18; readoutkorea/readoutrussia exp 2027-02-24
- `security.txt`: www — Contact `mailto:admin@russkysong.com`, Preferred-Languages `en`, Canonical `https://www.russkysong.com/.well-known/security.txt`, Expires `2027-06-14`; readoutkorea/twocolumn Expires `2027-06-14`; readoutrussia/blackbar Expires `2027-09-09`; kotodana — Contact + Preferred-Languages `en, ko` only (no Expires, no Canonical)
- robots.txt: www has `Content-Signal: search=yes,ai-train=no,use=reference`, `Disallow: /ccna/`, `Disallow: /api/`, named AI groups (OAI-SearchBot, ChatGPT-User, PerplexityBot, Perplexity-User); twocolumn disallows GPTBot, CCBot, Google-Extended, ClaudeBot; readoutkorea has an empty `Disallow:`; others allow all
