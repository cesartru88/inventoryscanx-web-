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

### 3. Point DNS at GitHub

DNS is managed at **GoDaddy** (nameservers `ns23/ns24.domaincontrol.com`). The apex currently
points at the GoDaddy Website Builder — replace those two A records with GitHub's four:

```
A      @      185.199.108.153
A      @      185.199.109.153
A      @      185.199.110.153
A      @      185.199.111.153
CNAME  www    cesartru88.github.io
```

**This does not affect email.** The apex has no MX or TXT records; the Resend setup for
transactional mail lives entirely under `send.mail.inventoryscanx.com`,
`resend._domainkey.mail.inventoryscanx.com`, and `_dmarc.inventoryscanx.com`, none of which
are touched. The only thing lost is the unedited GoDaddy Website Builder placeholder page —
cancel that plan if it's being paid for.

### 4. Verify

```sh
curl -sI https://inventoryscanx.com/privacy    | head -1   # expect 200
curl -sI https://inventoryscanx.com/support    | head -1   # expect 200
curl -s   https://inventoryscanx.com/app-ads.txt           # expect the pub- line, as text/plain
```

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
