# arbitrary-unit.nl

Source code for the bilingual (NL/EN) cybersecurity portfolio of **arbitrary.UNIt**, hosted on GitHub Pages.

- **Live site:** [https://arbitrary-unit.nl](https://arbitrary-unit.nl)
- **English version:** [https://arbitrary-unit.nl/en/](https://arbitrary-unit.nl/en/)

## Design & Technical Choices

- **Stack:** Plain HTML and CSS (`style.css`)
- **Privacy & Performance:** No JavaScript, no external fonts, no trackers or third-party embeds
- **Structure:**
  - `en/` — English landing page (`en/index.html`)
  - `CNAME` — Custom domain binding for GitHub Pages
  - `index.html` — Dutch landing page (`/`)
  - `style.css` — Centralized dark-mode stylesheet shared across the site and linked project pages

## Deployment

Hosted via GitHub Pages from the `master` branch (`/root`), with DNS managed in Cloudflare (**DNS only** mode) and HTTPS enforced.
