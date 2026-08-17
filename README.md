# Plant Your Flag: Domain + Badge

FlyRank AI internship task: point a clean domain at the portfolio, add free analytics, confirm
launch hygiene (share preview, favicon, titles) on the real address, and install the FlyRank
graduate badge in the footer, linking to the verification page.

## Deliverables

| Deliverable | Link |
| --- | --- |
| **Live custom-domain URL** | https://pashaakrilian.github.io/ |
| **Analytics installed** (screenshot) | [`screenshots/analytics-realtime.jpg`](./screenshots/analytics-realtime.jpg) |
| **Share preview confirmed** (rendered from the live address) | [`screenshots/share-preview-opengraph.jpg`](./screenshots/share-preview-opengraph.jpg) |
| **Favicon + titles confirmed** | see [`domain-badge-log.md`](./domain-badge-log.md#launch-hygiene) |
| **Live homepage** (screenshot) | [`screenshots/homepage-live.jpg`](./screenshots/homepage-live.jpg) |
| **Badge visible in footer** (screenshot) | [`screenshots/footer-badge-pending.png`](./screenshots/footer-badge-pending.png) |
| **Full write-up** (what changed, why, and proof) | [`domain-badge-log.md`](./domain-badge-log.md) |
| **Fixed source** (deployed version) | [`portfolio/`](./portfolio) |

## Summary

- **Domain:** moved GitHub Pages off the project-pages path (`pashaakrilian.github.io/Ship-the-Ugly-One/`)
  onto the clean root subdomain `pashaakrilian.github.io` by renaming the underlying repo. HTTPS
  is enforced (confirmed via response headers).
- **Analytics:** Google Analytics 4 (`G-FHNJXX34TW`, property "Dimas Pasha Portfolio"), `gtag.js`
  on every page, verified receiving real traffic in the Realtime report.
- **Launch hygiene:** favicon + apple-touch-icon, Open Graph + Twitter Card tags with a generated
  1200×630 share image, and per-page titles — all verified on the live address, not just locally.
- **FlyRank graduate badge:** genuinely not issued yet. FlyRank's Aug 15, 2026 program update says
  certificates/badges go out **early September 2026** — confirmed against their internship
  mailing list and the public Q&A on this task. The footer has a real, honest "pending" badge slot
  now (visible, on-brand, not a fake link) with the exact markup to swap in once the real badge
  image and verification URL exist. Details in the log.

See [`domain-badge-log.md`](./domain-badge-log.md) for the full before/after and verification steps.
