# Y'all Too Affiliate Network

Landing page for the Y'all Too affiliate program — a referral network where partners earn **50% commission** on eligible book and GEI learning resource sales.

**Live site:** [jawa-dam.github.io/Referal](https://jawa-dam.github.io/Referal/)

## What this is

A single-page static site hosted on GitHub Pages that serves as the entry point for prospective affiliates. Visitors can learn about the program, see earning potential, and apply to join through the Payhip affiliate registration link.

## Features

- **Premium dark-theme design** with animated gradient backgrounds and glassmorphism cards
- **Scroll-reveal animations** using Intersection Observer (no external dependencies)
- **Interactive FAQ accordion** for common questions
- **Earnings potential calculator** showing income at different referral volumes
- **Fully responsive** — optimized for mobile, tablet, and desktop
- **Accessible** — semantic HTML, ARIA attributes, respects `prefers-reduced-motion`
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript
- **Fast** — single file, no build step, loads instantly

## Tech stack

| Layer | Technology |
|-------|-----------|
| Markup | Semantic HTML5 |
| Styling | CSS custom properties, grid, flexbox, `clamp()` |
| Interactivity | Vanilla JavaScript (Intersection Observer, event delegation) |
| Typography | Inter + JetBrains Mono (Google Fonts) |
| Hosting | GitHub Pages |
| Affiliate platform | [Payhip](https://payhip.com) |

## Local development

No build tools required. Open `index.html` in a browser:

```bash
open index.html
# or
python3 -m http.server 8000
```

## Deployment

Pushes to `main` automatically deploy via GitHub Pages. The site is served from the repository root.

## Program details

- **Commission rate:** 50% on eligible assigned products
- **Cookie window:** 30-day referral cookie (last-touch attribution)
- **Cost to join:** Free
- **Payments:** Y'all Too handles commission payments directly after reviewing Payhip's monthly reports
- **Approval:** Applications are reviewed individually; approval is not automatic

## Contact

Questions about the affiliate program: [Contact@yalltoo.com](mailto:Contact@yalltoo.com)

Main site: [yalltoo.com](https://yalltoo.com)
