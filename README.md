# Kilo landing page

One static page: `index.html`, `assets/`, `robots.txt`, `sitemap.xml`. No build step, no scripts, no cookies, no analytics, no third-party requests (the font is self-hosted). Traffic and installs are measured in Play Console through the tagged Play links (see `docs/launch/seo-and-traffic.md`).

## Address

The files assume `https://vlad-copot.github.io/kilo-site/`. If you buy a domain, do it **before launch** (links you collect later point at whatever address is live) and replace that URL everywhere it appears:

- `index.html`: `canonical`, `og:url`, `og:image`, and `url` / `image` in the JSON-LD block
- `robots.txt`, `sitemap.xml`

## Publish on GitHub Pages

1. On github.com create a **public** repository named `kilo-site` (the app's code stays private; this repo holds only these files).
2. Upload everything in this folder to the repository root (drag and drop on github.com works; the video is 11 MB, well under GitHub's limits).
3. Repository **Settings > Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save. The site is live at `https://vlad-copot.github.io/kilo-site/` within a few minutes.
4. Custom domain (optional): in the same Pages screen enter it, add the DNS records GitHub shows at your registrar, tick **Enforce HTTPS**.

**Quiet until production.** Until Kilo is public, the Play links open "item not found" for anyone who isn't a tester. Putting the page up early to check it is fine (nobody finds an unlinked page), but leave Search Console, the Play Console Website field and any sharing until the app is live.

## After it's live

1. Google Search Console: add the property, verify (HTML file upload is easiest on GitHub Pages: drop Google's file in the repository), submit `sitemap.xml`, then URL Inspection > Request indexing.
2. Play Console > Store presence > Store settings: put the address in **Website**.
3. Paste the address into a Reddit or Discord message to check the preview card (`assets/og-image.png`).

## Updating

- Screenshots: `assets/*.webp` are 540×1200 crops of the raw captures in `C:\Work\Kilo-promo\public\store\`. Re-record them there, then convert (Pillow: resize to 540×1200, save as WebP quality 82).
- Text that describes the progression rules must match `wiki/progression-engine.md`; update the "Progressive overload" list and the FAQ when a rule changes.
- Tester quotes: add a section above the FAQ once the survey answers allow it (only quotes marked "yes" in question 11).
- Bump `lastmod` in `sitemap.xml` when the page changes.
