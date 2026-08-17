# Domain + Badge Log — "Plant Your Flag"

**Live URL:** https://pashaakrilian.github.io/
**Date:** 17 Aug 2026
**Repo (site):** [`pashaakrilian.github.io`](https://github.com/PashaAkrilian/pashaakrilian.github.io)
**Files touched (site repo):** `index.html`, `ecosentra.html`, `siaga.html`, `nemotron.html`,
`styles.css`, `README.md`, `assets/*` (new)

## Domain

**Before:** GitHub Pages served the site as a project page at
`https://pashaakrilian.github.io/Ship-the-Ugly-One/` — a free subdomain, but with an extra
`/repo-name/` path segment instead of a clean root.

**Change:** Renamed the GitHub repo from `Ship-the-Ugly-One` to `pashaakrilian.github.io`. GitHub
Pages automatically re-provisions user-page repos to serve from the domain root, so no DNS or
`CNAME` file was needed — this is the clean free-subdomain fallback described in the task brief
(confirmed acceptable per the public Q&A: *"there are no strict requirements here, so any free
subdomain qualifies"*).

**Verified:**
```
$ curl -sSI https://pashaakrilian.github.io/
HTTP/2 200
strict-transport-security: max-age=31556952
```
`gh api repos/PashaAkrilian/pashaakrilian.github.io/pages` → `"https_enforced": true`, build
`status: "built"`.

## Analytics

Added Google Analytics 4:
- Property: **"Dimas Pasha Portfolio"** (separate from other project properties on the same
  Google account)
- Measurement ID: **`G-FHNJXX34TW`**
- `gtag.js` snippet added to `<head>` of all four pages (`index.html`, `ecosentra.html`,
  `siaga.html`, `nemotron.html`)
- Data-sharing settings: left "technical support access" on, turned off the optional
  marketing/benchmarking data-sharing toggles (more private default; none of these affect whether
  traffic is measured).

**Verified:** GA4 Realtime report showed **7 active users in the last 30 minutes / 3 in the last
5 minutes** after visiting the live site — see
[`screenshots/analytics-realtime.jpg`](./screenshots/analytics-realtime.jpg).

## Launch hygiene

| Item | Before | After |
| --- | --- | --- |
| Favicon | None (browser default icon) | Brand-matched "DP" monogram, `favicon-16.png` / `favicon-32.png` / `apple-touch-icon.png` (180×180), served from `/assets/` |
| Titles | Already present and distinct per page | Verified unchanged and correct on the live address (`<title>` confirmed via `curl` on all 4 pages) |
| Share preview | No Open Graph / Twitter Card tags at all | Full `og:*` + `twitter:*` tags on every page, pointing at a generated 1200×630 share image (`/assets/og-image.png`); canonical URL added per page |

**Verified on the live address:**
```
$ curl -sS https://pashaakrilian.github.io/ | grep -oE '<title>.*</title>|og:[a-z_:]+" content="[^"]*"'
<title>Dimas Pasha — ML Engineer → Robotics Software Engineer</title>
og:type" content="website"
og:site_name" content="Dimas Pasha"
og:url" content="https://pashaakrilian.github.io/"
og:title" content="Dimas Pasha — ML Engineer → Robotics Software Engineer"
og:description" content="..."
og:image" content="https://pashaakrilian.github.io/assets/og-image.png"
```
Rendered share-card proof (Facebook/X card, generated live from the deployed address via
opengraph.xyz): [`screenshots/share-preview-opengraph.jpg`](./screenshots/share-preview-opengraph.jpg).
Favicon confirmed reachable: `curl -sSI https://pashaakrilian.github.io/assets/favicon-32.png` →
`200`, `content-type: image/png`.

## FlyRank graduate badge

**Status: pending, not something that can be completed right now.**

FlyRank's Aug 15, 2026 internship-wide email ("Big Internship Update: Jobs, Prizes, Certificates,
and What's Coming") states certificates are issued in **early September 2026**, after an audit of
every intern's submitted work — this hasn't happened yet as of this submission. This matches what
other interns were told on the public Q&A for this exact task (badge/certificate tied to
completing 5 assignments + capstone, available "around week 6").

Rather than fake a badge image or a dead link, the footer on every page now has a real, visible,
on-brand **"FlyRank Graduate — pending"** pill (dashed border, matches the site's accent color) —
see [`screenshots/footer-badge-pending.png`](./screenshots/footer-badge-pending.png). Right next
to it in the HTML source is the exact markup to swap in once the real badge exists:

```html
<a class="grad-badge" href="YOUR_VERIFICATION_URL" target="_blank" rel="noopener" aria-label="FlyRank Graduate — verify">
  <img src="assets/flyrank-badge.png" alt="FlyRank Graduate Badge">
</a>
```

`.grad-badge` styling already exists in `styles.css`, so this is a one-line swap, not a redesign,
once FlyRank issues the badge image and verification URL.

## Verification summary

- Live, custom-clean-subdomain URL, HTTPS enforced: ✅
- Analytics installed and confirmed receiving traffic: ✅
- Favicon, titles, share preview confirmed on the real address: ✅
- Badge visible in footer, honestly labeled pending (verification link blocked on FlyRank's own
  certificate timeline, not on anything left undone here): ⏳
