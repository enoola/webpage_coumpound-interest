# Compound Interest — Interactive Landing Page

A clean, single-file interactive explainer on compound interest. Built as a static HTML page with no dependencies beyond a CDN-loaded Chart.js — drop it anywhere and it works.

**[Live demo →](https://YOUR-USERNAME.github.io/compound-interest/)**

---

## Features

- **Interactive calculator** — sliders for principal, annual rate, time period, and monthly contributions with live chart updates
- **Bilingual** — full EN / FR toggle, every string on the page switches instantly including chart labels and units
- **Fully static** — one `index.html` file, no build step, no framework, no backend
- **Responsive** — works on mobile, tablet, and desktop
- **Scroll animations** — sections reveal as you scroll down

## Project structure

```
index.html   ← the entire app (HTML + CSS + JS in one file)
README.md
```

## Running locally

Just open the file in your browser:

```bash
open index.html
```

No server, no install, no build step required.

## Deploying to GitHub Pages

1. Push this repo to GitHub (must be **public**)
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Save — your site will be live at `https://YOUR-USERNAME.github.io/REPO-NAME/` within a minute or two

## How the calculator works

The formula used is standard annual compound interest with optional monthly contributions:

```
For each year i:
  balance = balance × (1 + r) + monthly_contribution × 12
```

Where `r` is the annual rate expressed as a decimal. All values are rounded to the nearest euro before display.

## Tech stack

| Thing | What |
|---|---|
| Chart.js 4.4.1 | Line chart (loaded from cdnjs) |
| DM Serif Display | Heading font (Google Fonts) |
| Inter | Body font (Google Fonts) |
| Vanilla JS | Everything else |

## License

MIT — do whatever you want with it.
