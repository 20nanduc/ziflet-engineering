# Ziflet Engineering

A dependency-free, responsive static website documenting selected product-engineering decisions behind Ziflet.

## Local preview

Open `index.html` in a browser, or run a local static server from this directory:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Structure

- `index.html` — semantic page content and search/social metadata
- `styles.css` — responsive visual system
- `script.js` — accessible mobile navigation only
- `assets/diagrams/` — five editable SVG diagrams
- `assets/screenshots/` — genuine product screenshots with property-identifying text and rent amounts obscured
- `assets/og/` — social preview image

## Publishing

This static site is published separately from the private Ziflet application repository. GitHub Pages should publish from the `main` branch root.

Canonical URL: https://20nanduc.github.io/ziflet-engineering/

The private application source, credentials, local backups and internal publication checklist are not part of this repository.

## Evidence boundaries

- The 104 tests are combined from three separate local test-suite executions.
- No production latency, throughput or cost-saving metrics are claimed.
- Screenshots are genuine product captures; property-identifying text and rent amounts are obscured.
- The page documents selected implementation decisions and does not publish private application source code.
