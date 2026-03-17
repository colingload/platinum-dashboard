# Platinum Concrete Coatings — Sales Dashboard

An interactive HTML sales performance dashboard for Platinum Concrete Coatings.

## Features

- **Rep Tab** — Individual rep year-over-year performance (2025 vs 2026), editable inputs, charts vs team avg
- **Team Tab** — Side-by-side rep scorecard with year selector, team summary KPIs, comparison charts
- **Company Tab** — Company-wide rollup with product revenue mix, GM% sliders, pricing reference
- **Local Storage** — All edits auto-save in the browser; reset to defaults anytime
- **GM% Sliders** — Per-product gross margin % (Floor Coating, Wall Painting, Garage Shelving), range 30–80%
- **Pricing Reference** — Collapsible pricing guide based on Platinum's actual published rates

## Usage

### Option 1 — Open Locally
Just open `index.html` in any modern browser. No server needed.

### Option 2 — GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your dashboard will be live at `https://yourusername.github.io/repo-name`

### Option 3 — Any Static Host
Drop `index.html` onto Netlify, Vercel, or any static host — it's a single self-contained file.

## Data

All rep data is hardcoded as defaults in the JavaScript. Users can override any value directly in the dashboard — changes save automatically to their browser's localStorage.

To update the default data, edit the `repData` object near the top of the `<script>` block in `index.html`.

## Tech Stack

- Vanilla HTML/CSS/JavaScript (zero build step, zero dependencies to install)
- [Chart.js 4.4.1](https://www.chartjs.org/) via CDN
- [Google Fonts](https://fonts.google.com/) — Montserrat + Open Sans

## File Structure

```
platinum-dashboard/
└── index.html    ← entire app (self-contained)
└── README.md     ← this file
```

## Customization

| What | Where in index.html |
|------|---------------------|
| Rep names & default data | `const repData = { ... }` |
| Years | `const years = [...]` and `repData` keys |
| GM% defaults | `const gmPct = { floor, wall, shelv }` |
| Pricing reference | HTML in `#pricing-bar` div |
| Brand colors | CSS `:root { ... }` variables |
