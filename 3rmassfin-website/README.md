# 3R Massfin Equipments Pvt. Ltd. — Company Website

Single-page static website for **3R Massfin Equipments Pvt. Ltd.**, a
manufacturer of mass-finishing / surface-finishing machinery based in
MIDC Phase 1, Dombivli East, Maharashtra. Current live domain:
[www.3rmassfin.com](http://www.3rmassfin.com)

![Desktop](docs/screenshot-desktop.png#desktop)
![Mobile](docs/screenshot-mobile.png#mobile)

*(Screenshots rendered in Chromium at 1440px and 375px — full-page captures.)*

## Sections

| Section | Contents |
|---------|----------|
| Home | Hero headline, stats strip (60+ media & chemicals, 3 machine families, 12-month warranty, 415V 3-phase) |
| About | Company intro + 4 feature cards (precision, throughput, warranty, made in Dombivli) |
| Products | Three machine families — Magnetic Polishing (3RMF90 → 3RMF180-2), Bowl Vibro Finishing, Centrifugal Disc (3RCD40 / 3RCD80) — each with spec table |
| Contact | Address, two phone numbers, sales & marketing emails, enquiry form |
| Footer | Logo, copyright, quick links |

## Tech

- **One self-contained HTML file** — inline CSS, inline JS, inline SVG
  icons. The only external dependency is Google Fonts (Barlow /
  Barlow Condensed); if it fails to load the site falls back to
  system sans-serif.
- Responsive: single breakpoint at 900px (grids collapse to one
  column, form rows stack, footer stacks).
- Vanilla JS: scroll-reveal animations via `IntersectionObserver` and
  active-nav highlighting on scroll.
- No build step, no framework, no dependencies to install.

## Run locally

Just open `index.html` in a browser, or serve it properly:

```bash
cd 3rmassfin-website
python3 -m http.server 8000
# http://localhost:8000
```

## Editing content

Everything lives in `index.html`, with sections marked by comments
(`<!-- ─── NAV ─── -->`, `PRODUCTS`, `CONTACT`, …):

- **Product specs** — `.product-specs` rows inside each `.product-card`
- **Contact details** — the `.contact-item` blocks in `#contact`
- **Colours / theme** — CSS custom properties in `:root` at the top
  (`--red: #C8281E` is the brand accent)

## Publishing

**GitHub Pages (free hosting):**

1. Push this repo to GitHub.
2. Repo → Settings → Pages → Source: *Deploy from a branch* →
   Branch: `main`, folder `/ (root)`.
3. The site goes live at `https://<username>.github.io/3rmassfin-website/`.

**Custom domain:** to serve this from `www.3rmassfin.com`, add a `CNAME`
file containing the domain, then point the DNS `CNAME` for `www` at
`<username>.github.io` and enable "Enforce HTTPS" in Pages settings.

## Known limitations (checked in Chromium, desktop + mobile)

- **The enquiry form is not wired up yet** — it has no `<form>` element,
  no `action` and no submit handler, so anything a visitor types is lost.
  Easiest fixes: a free Formspree endpoint pointed at
  `sales@3rmassfin.com`, or a `mailto:` fallback. The six fields also
  need `name` attributes before any backend can read them.
- **No mobile navigation** — nav links are simply hidden below 900px
  (no hamburger menu); mobile visitors must scroll to reach sections.
- No meta description (SEO) and no favicon.
- The external website link uses `target="_blank"` without
  `rel="noopener"`.
- Footer copyright is hard-coded to 2025 — consider making it dynamic:
  `new Date().getFullYear()`.
- Form inputs are 0.9rem (< 16px), so iOS Safari auto-zooms the page
  when a field is focused.

Everything else passed: balanced markup, all internal anchors resolve,
tel:/mailto: links valid, no console or page errors, no horizontal
overflow at 375px, reveal animations fire on scroll.

## License

All rights reserved — © 3R Massfin Equipments Pvt. Ltd. See [LICENSE](LICENSE).
