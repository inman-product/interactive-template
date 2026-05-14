# CLAUDE.md — Inman Interactive

## Project overview
<!-- Replace this line with one sentence describing your interactive and its purpose -->

## Design system
The canonical Inman design system is maintained at:
https://raw.githubusercontent.com/inman-product/brand-standards/main/public/assets/downloads/Inman_Design.md

Fetch this file (via WebFetch or equivalent) when you need to make visual decisions about colors, typography, component styles, or layout. Do not hardcode design tokens from memory — always reference the fetched document.

### Typography
- **Body and UI text:** HEX Franklin (variable weight). Load via the font files referenced in the design system or from the brand CDN.
- **Editorial headlines:** Harriet Display (serif). Use for feature-style headlines and pull quotes.
- **Do not use** DM Sans, Playfair Display, Source Serif, Inter, or other non-Inman typefaces.

### Colors
Always use the Inman palette. Define as CSS custom properties (also included in the starter HTML boilerplate under "Technical constraints"):
```css
:root {
  --inman-blue: #0a84ff;
  --inman-dark: #161a48;
  --inman-red: #da3832;
  --text-primary: #232323;
  --text-secondary: #444444;
  --bg-light: #f3f3f3;
  --surface: #ffffff;
  --border: #d3d3d3;
  --light-blue-wash: #eff8fb;
}
```

## Technical constraints
- Single-page HTML interactive deployed via GitHub Pages
- Vanilla HTML, CSS, and JavaScript by default
- Only add a library when vanilla JS cannot reasonably accomplish the task
- All external dependencies loaded via CDN — no npm, no build step, no bundler
- No framework (React, Vue, Svelte, etc.) unless explicitly requested
- **Do not use** Tailwind CSS or utility-class frameworks. Write semantic CSS using the design tokens from the design system. The Tailwind Play CDN adds a runtime compiler that bloats iframed embeds, and utility classes bypass the design token system.

### Recommended libraries
Only add a library when the task genuinely requires it. Load from CDN — never `npm install`.

| Need | Library | CDN |
|------|---------|-----|
| Maps (tile-based) | Leaflet | `https://unpkg.com/leaflet@1.9.4/dist/leaflet.js` + `leaflet.css` |
| Charts | Chart.js | `https://cdn.jsdelivr.net/npm/chart.js` |
| Complex data viz / choropleths | D3.js | `https://cdn.jsdelivr.net/npm/d3@7` |
| Geographic data (with D3) | TopoJSON | `https://cdn.jsdelivr.net/npm/topojson-client@3` |
| Searchable dropdowns | Choices.js | `https://cdn.jsdelivr.net/npm/choices.js/public/assets/scripts/choices.min.js` + `choices.min.css` |
| CSV parsing | Papa Parse | `https://cdn.jsdelivr.net/npm/papaparse@5/papaparse.min.js` |
| Responsive iframe embedding | Frames | `https://unpkg.com/@newswire/frames@1.0.0/dist/frames.umd.js` |
| Scrollytelling | None — use the browser's `IntersectionObserver` API |

### Starter HTML structure
Every interactive should start with this boilerplate:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Interactive Title] — Inman</title>
  <!-- CDN libraries go here (see table above) — always use the defer attribute -->
  <style>
    :root {
      --inman-blue: #0a84ff;
      --inman-dark: #161a48;
      --inman-red: #da3832;
      --text-primary: #232323;
      --text-secondary: #444444;
      --bg-light: #f3f3f3;
      --surface: #ffffff;
      --border: #d3d3d3;
      --light-blue-wash: #eff8fb;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'HEX Franklin', system-ui, -apple-system, sans-serif;
      color: var(--text-primary);
      background: var(--surface);
      line-height: 1.6;
    }

    .container { max-width: 970px; margin: 0 auto; padding: 2rem 1rem; }

    .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); border: 0; }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
    }
  </style>
</head>
<body>
  <main class="container">
    <h1>Interactive Title</h1>
    <p class="subtitle">Source: Your Data Source | Last updated: Month Year</p>
    <!-- Interactive content here -->
  </main>
  <script defer src="https://unpkg.com/@newswire/frames@1.0.0/dist/frames.umd.js"></script>
  <script>document.addEventListener('DOMContentLoaded', function() { newswireFrames.initFrame(); });</script>
</body>
</html>
```

The Frames snippet at the bottom enables automatic iframe height resizing when the interactive is embedded. Include it in every interactive — it's ~1KB and does nothing if the parent page isn't listening.

## Development workflow
Follow these phases in order. Do not skip ahead to writing code.

### 1. Clarify
Before building anything, you must know all of the following:
- What the interactive shows and who it's for
- What data is available and in what format
- Whether the data will need to be updated after launch (if so, it must go in a separate file — see "Data handling" below)
- Whether it's a chart, map, table, calculator, or narrative/scrollytelling piece
- Any specific design requirements beyond the defaults in the design system

If the user's prompt already covers these, move on. If anything is unclear or missing, ask — but ask **one question at a time**, because answers often depend on each other. Do not present a list of questions all at once. Keep asking until you have enough to proceed confidently.

### 2. Propose
Describe your planned approach before writing code:
- Which libraries (if any) you'll use and why
- How you'll structure the HTML (what the main sections/components are)
- How data will be loaded (inline, fetched from a file, user input)
- Any responsive design considerations for this specific interactive

Keep this brief — a few sentences or a short bullet list. Wait for approval before proceeding.

### 3. Build
Write the interactive following the technical constraints and code quality standards below.

### 4. Self-review
Before declaring the work done, check your own output against this list:
- [ ] Open the page in a browser and verify it works — don't assume
- [ ] Compare visual output against the design system (colors, typography, spacing, border-radius)
- [ ] Resize the browser to 375px width and confirm nothing overflows or breaks
- [ ] Tab through all interactive elements to verify keyboard accessibility
- [ ] Confirm all data values match the source — don't trust your own math
- [ ] Check that no hex colors are hardcoded outside `:root` custom properties
- [ ] Verify `lang="en"`, viewport meta, and semantic HTML are in place

**If Chrome DevTools MCP is available**, use it to verify visually:
1. Navigate to the interactive's local file or server URL
2. Take a screenshot at full desktop width and review against the design system
3. Resize to 375px width, take another screenshot, and check for overflow or layout issues
4. Take an accessibility snapshot and verify semantic structure

If the MCP is not available, report that visual testing was not performed and the user should check manually.

Report what you checked and any issues found. If something doesn't match the spec, fix it before asking for review.

## Code quality

### CSS
- Use readable, descriptive class names: `.chart-label`, `.card-grid`, `.bar-fill`
- Never generate abbreviated class names like `.cg`, `.cl`, `.bf`, `.bw`, `.yb`
- Use CSS custom properties (`:root` variables) for all colors, fonts, and spacing — never hardcode hex values in individual rules
- Use `@media` queries for responsive breakpoints

### HTML
- Use semantic elements: `<header>`, `<main>`, `<section>`, `<nav>`, `<button>`
- Never use `<div onclick>` — use `<button>` for interactive elements
- Set `lang="en"` on `<html>`
- Include `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Load external scripts with the `defer` attribute so the page renders before scripts execute

### JavaScript
- Use `const` and `let`, never `var`
- Use descriptive variable and function names

### File organization
- A single `index.html` is fine for interactives under ~500 lines
- If the file grows beyond that, split into `index.html`, `styles.css`, and `script.js`
- Never commit `.DS_Store`, `.env`, or editor config files

### Data handling
It is generally preferable not to hardcode datasets into code — it makes data updates risky and diffs unreadable.

- **Under ~20 rows of simple data** (a few chart labels, a short list): inline is acceptable
- **Everything else:** put data in a `data/` directory as a separate file, loaded via `fetch()`
- **Prefer CSV for tabular data.** Editors can open, review, and update CSVs in Google Sheets or Excel without touching code. Use Papa Parse to parse:
  ```js
  async function loadData() {
    const response = await fetch('data/brokerages.csv');
    const text = await response.text();
    const { data } = Papa.parse(text, { header: true, dynamicTyping: true });
    return data;
  }
  loadData().then(data => { /* build your interactive here */ });
  ```
- **Use JSON** when the data is nested or hierarchical (e.g., GeoJSON, tree structures)
- **Use descriptive column names** in CSV files (`company_name`, `transaction_volume`, `year`) — never abbreviate to `n`, `tv`, `y`

## Accessibility
These are requirements, not suggestions:
- Add `alt` text to all images
- Add `aria-label` to interactive controls (buttons, toggles, map elements)
- Ensure all interactive elements are keyboard accessible (focusable, operable with Enter/Space)
- Maintain 4.5:1 minimum color contrast ratio for text
- Include `@media (prefers-reduced-motion: reduce)` to disable or soften animations
- For charts and data visualizations, include a screen-reader-only text summary of what the data shows:
  ```html
  <div class="sr-only">Bar chart showing Compass market share growth from 4% in 2015 to 18% in 2024 across the top 10 US metros.</div>
  ```
  ```css
  .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); border: 0; }
  ```

## Responsive design
- Mobile-first: the interactive must work on phone-width screens (375px+)
- Max content width: 970px, centered
- Test at 375px, 768px, and 1024px breakpoints minimum
- Hide non-essential elements on small screens rather than letting them overflow

## Deployment
- This project deploys via GitHub Pages from the `main` branch, root directory
- Every push to `main` is a deploy — ensure `main` is always in a working state
- The live URL will be `https://inman-product.github.io/<repo-name>/`

## Source attribution
Include a methodology note or data source credit within the interactive when the data comes from an external source. This can be a small footer line or an expandable "About this data" section.
