# inventoryscanx.com

Static marketing + legal site for **Inventory Scan X**, served by GitHub Pages.

It exists to satisfy three App Store / AdMob requirements that the app itself can't cover:

| URL | Why it's needed |
|---|---|
| `/privacy` | **Hard blocker.** App Store Connect requires a public Privacy Policy URL. |
| `/support` | **Hard blocker.** App Store Connect requires a public Support URL, reachable without a login. |
| `/app-ads.txt` | AdMob authorization. Without it, buyers can filter your ad inventory. |

## Layout

```
.
├── CNAME              → inventoryscanx.com (GitHub Pages custom domain)
├── .nojekyll          → serve files verbatim, no Jekyll processing
├── app-ads.txt        → AdMob publisher authorization
├── robots.txt         → crawler policy (allow all; keeps app-ads.txt fetchable)
├── index.html         → landing page
├── assets/style.css   → shared styles (light + dark, app palette)
├── privacy/index.html → /privacy
└── support/index.html → /support
```

Pages live in directories (`privacy/index.html`, not `privacy.html`) so that both
`/privacy` and `/privacy/` resolve regardless of how the static server normalizes paths.

## Deploying

### 1. Push to a **public** GitHub repo

GitHub Pages only publishes from public repos on the free plan, and the app repo
(`cesartru88/Inventory-scan-x`) is private — hence this separate repo. No app source
lives here, and the privacy policy is meant to be public anyway.

```sh
git init && git add . && git commit -m "Initial site"
git branch -M main
git remote add origin git@github.com:cesartru88/inventoryscanx-web.git
git push -u origin main
```

### 2. Turn on Pages

Repo → **Settings → Pages** → Source: *Deploy from a branch* → branch `main`, folder `/ (root)`.
Set **Custom domain** to `inventoryscanx.com`. Leave **Enforce HTTPS** unchecked until the
certificate is issued (a few minutes to an hour), then check it.

### 3. Point DNS at GitHub — ✅ DONE (verified 2026-08-13)

DNS is managed at **GoDaddy** (nameservers `ns23/ns24.domaincontrol.com`). The apex's four
A records are live and resolving to GitHub Pages:

```
A      @      185.199.108.153
A      @      185.199.109.153
A      @      185.199.110.153
A      @      185.199.111.153
```

**`www` is already handled — do not add a second record.** It resolves as
`CNAME www → inventoryscanx.com`, which follows the apex A records above; GitHub then 301s
`www` to the apex (verified). GitHub's docs suggest `CNAME www → cesartru88.github.io`
instead, whose only advantage is surviving a change of GitHub's Pages IPs without an edit —
but the apex needs hardcoded A records regardless, so that edit would be needed anyway and
the gain is nil here. A name can hold only one CNAME, so switching would mean *replacing*
the working record, not adding to it. **Leave it alone**: any DNS change restarts GitHub's
domain verification, and with it the HTTPS certificate provisioning below.

**This does not affect email.** The apex has no MX or TXT records; the Resend setup for
transactional mail lives entirely under `send.mail.inventoryscanx.com`,
`resend._domainkey.mail.inventoryscanx.com`, and `_dmarc.inventoryscanx.com`, none of which
are touched. The only thing lost is the unedited GoDaddy Website Builder placeholder page —
cancel that plan if it's being paid for.

### 4. HTTPS — ✅ DONE (verified 2026-08-13)

Let's Encrypt certificate issued for the apex (`subject: CN=inventoryscanx.com`, verify ok)
and **Enforce HTTPS is on** — `http://inventoryscanx.com` 301s to `https://inventoryscanx.com/`.

### 5. Verify — ✅ all passing over HTTPS (2026-08-13)

| URL | Result |
|---|---|
| `https://inventoryscanx.com/privacy` | 301 → `/privacy/` → **200** `text/html` |
| `https://inventoryscanx.com/support` | 301 → `/support/` → **200** `text/html` |
| `https://inventoryscanx.com/app-ads.txt` | **200** `text/plain`, correct `pub-` line |
| `https://inventoryscanx.com/robots.txt` | **200** `text/plain`, allows all crawlers |

The 301s are directory-index normalization (pages live in directories, see *Layout*) and are
expected. Re-run after any content change:

```sh
curl -sIL https://inventoryscanx.com/privacy | grep -E "^HTTP"   # expect a final 200
curl -sIL https://inventoryscanx.com/support | grep -E "^HTTP"   # expect a final 200
curl -s    https://inventoryscanx.com/app-ads.txt                # expect the pub- line, as text/plain
curl -s    https://inventoryscanx.com/robots.txt                 # expect the allow-all policy, as text/plain
```

#### Known gap: `www` is not covered by the certificate

The issued certificate's SAN holds **only** `DNS:inventoryscanx.com`, so
`https://www.inventoryscanx.com` fails hostname verification. Over plain HTTP `www` still
301s to the apex correctly — the gap is TLS only.

**Not an App Store blocker** (the submitted URLs are all apex), but a visitor who types
`www.` gets a browser security warning. The fix is the record change that was deliberately
deferred in step 3 while the certificate was provisioning: at GoDaddy, **replace**
`CNAME www → inventoryscanx.com` with `CNAME www → cesartru88.github.io`. That is the form
GitHub documents, and it lets GitHub validate `www` and re-issue the certificate covering
both names. Doing it now is safe — the apex certificate already exists and the apex records
are untouched. A name can hold only one CNAME, so this is a replacement, never an addition.

## Before submitting to the App Store

Three placeholders in this repo must be resolved:

1. **EU DSA trader details** — `support/index.html` has a commented-out `#trader` section.
   Apple requires publicly available trader contact details (legal name, full postal address,
   phone) for apps distributed in the EU, and the app ships `es`/`fr`/`de`/`pt`. Fill it in and
   uncomment it, matching what you declare in App Store Connect under **Business → Trader Status**.

2. ~~**Supabase hosting region**~~ **RESOLVED 2026-08-12** — the prod project
   (`zarijsukallbvgbnjvhi`) runs in **East US (North Virginia)**, verified with
   `supabase projects list`. §7 now names it explicitly in both this page and the app's
   `privacy.section.storage.body` (all 7 locales), which is what GDPR transparency
   expectations favor and what §14 (International Transfers) leans on.

3. **App Store link** — `index.html` shows a "Coming soon to the App Store" badge. Swap it for
   a real download link once the app is live.

4. ~~**`REVENUECAT_SECRET_KEY` + `REVENUECAT_PROJECT_ID` on the prod Supabase project.**~~
   **RESOLVED 2026-08-12** — both are set on `zarijsukallbvgbnjvhi` (verified with
   `supabase secrets list --project-ref zarijsukallbvgbnjvhi`). This matters because §11
   (Data Retention) promises that when you delete your account, "the associated records held
   by our subscription provider are deleted as well", and the `delete-account` Edge Function
   only honors that when both secrets are present — otherwise it logs
   `skipping RevenueCat customer deletion` and moves on. **Re-verify if the project is ever
   re-created or the secrets rotated**, or the policy will state something the code does not do.

## Keeping this in sync with the app

The privacy policy is duplicated by design: this page is what App Review and the public read,
and `PrivacyPolicyView` renders the same content inside the app. **If the two disagree, that's
a review risk** — App Review compares the policy against the ATT prompt and the
`NSPrivacyTracking=true` manifest.

**The app side has been brought in line** (2026-08-12): `Localizable.xcstrings` was rewritten in
all 7 locales and `PrivacyPolicyView` now renders the same 16 sections in the same order as
this page. Keep them that way — if you edit the wording here, mirror it into these keys:

| Section here | App string key |
|---|---|
| §1 Introduction | `privacy.section.intro.*` |
| §2 Information We Collect | `privacy.section.collect.*` |
| §3 How We Use Your Information | `privacy.section.use.*` |
| §4 Camera and Barcode Scanning | `privacy.section.camera.*` |
| §5 Advertising and Tracking | `privacy.section.advertising.*` |
| §6 Subscriptions and Purchases | `privacy.section.purchases.*` |
| §7 Data Storage and Processing | `privacy.section.storage.*` |
| §8 Third-Party Services | `privacy.section.third_parties.*` |
| §9 How We Share Information | `privacy.section.sharing.*` |
| §10 Your Rights and Choices | `privacy.section.rights.*` |
| §11 Data Retention | `privacy.section.retention.*` |
| §12 Security | `privacy.section.security.*` |
| §13 Children's Privacy | `privacy.section.children.*` |
| §14 International Data Transfers | `privacy.section.transfers.*` |
| §15 Changes to This Policy | `privacy.section.changes.*` |
| §16 Contact Us | `privacy.section.contact.*` |
| "Last updated" line | `privacy.header.last_updated` |

Each in-app section card carries a stable id `privacyPolicy.section.<name>` (derived from the
key's middle component), and `SettingsAccountUITests` asserts the advertising and purchases
disclosures render — so dropping one of them fails CI rather than shipping quietly.

Adding a section means adding its two keys in **all 7 locales** and appending it to the
`sections` array in `PrivacyPolicyView.swift`.
