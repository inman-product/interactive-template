# Building Interactives at Inman
**A guide for editors using Claude Code**

---

## 1. Before You Start

### What you need
- A GitHub account added to the `inman-product` organization
- Claude Code installed ([claude.ai/download](https://claude.ai/download))
- Git installed on your computer:
  - **macOS:** Open Terminal and type `git` — macOS will prompt you to install it via Command Line Tools. Or install via [Homebrew](https://brew.sh/): `brew install git`
  - **Windows:** Download the installer from [git-scm.com/downloads/win](https://git-scm.com/downloads/win) and run it with the default settings

You won't need to memorize git commands. Claude Code handles cloning, committing, and pushing for you. But git must be installed on your machine for Claude Code to save and publish your work.

### Recommended: Chrome DevTools MCP

The Chrome DevTools MCP lets Claude Code see and interact with your interactive in a real browser. With it enabled, Claude Code can take screenshots, check responsive layouts at different screen widths, inspect accessibility, and catch visual bugs — all without you needing to open DevTools yourself.

This is optional but strongly recommended. Without it, Claude Code writes code blind and you're responsible for all visual testing.

**Step 1: Install Node.js** (required to run the MCP server)
- **macOS:** Download the installer from [nodejs.org/en/download](https://nodejs.org/en/download), or install via [Homebrew](https://brew.sh/) if you have it: `brew install node`
- **Windows:** Download the installer from [nodejs.org/en/download](https://nodejs.org/en/download) and run it with the default settings
- Verify it's installed: open a terminal and run `node --version` — you should see a version number

**Step 2: Install Google Chrome** (if you don't already have it)
- Download from [google.com/chrome](https://www.google.com/chrome/)

**Step 3: Add the MCP server to Claude Code**

Open a terminal and run:
```bash
claude mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```

That's it. The next time you start a Claude Code session, it will be able to launch Chrome, navigate to your interactive, take screenshots, resize the viewport, and run accessibility checks.

**Troubleshooting:** If Chrome fails to launch or connect, see the [Chrome DevTools MCP troubleshooting guide](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/troubleshooting.md).

### What you'll build
Single-page interactives — maps, charts, calculators, data visualizations — deployed as GitHub Pages sites that get embedded in Inman articles via iframe.

---

## 2. Starting a New Project

There are two ways to start a new interactive, depending on whether you already have a repo set up.

### Option A: Add a folder to your workbench repo (most common)

If you already have a workbench repo (see "Setting up your first repo" below), starting a new interactive is simple: just create a new subdirectory. You can do this in Claude Code — just say "Create a new interactive called mortgage-calculator" and it will create the folder and starter files for you.

Each subdirectory gets its own URL when deployed:
- `inman-product.github.io/taylor-interactives/brokerages-ranked/`
- `inman-product.github.io/taylor-interactives/mortgage-calculator/`

### Option B: Create a standalone repo from the template

For large or complex interactives — big datasets, multiple people editing, or a long lifespan — create a dedicated repo. Go to [inman-product/interactive-template](https://github.com/inman-product/interactive-template) and click **"Use this template" → "Create a new repository."** Name your repo, set it to Public, and you'll get a new repo with `CLAUDE.md`, `DESIGN.md`, and `.gitignore` already in place.

### Setting up your first repo

The first time, you'll use the template to create a **workbench repo** — a single repo that holds all your interactives in subdirectories. Go to [inman-product/interactive-template](https://github.com/inman-product/interactive-template) and click **"Use this template" → "Create a new repository."**

Name it `{your-name}-interactives` (e.g., `taylor-interactives`) and set it to Public. You'll get a repo pre-loaded with:

- `CLAUDE.md` — instructions Claude Code reads automatically to enforce Inman brand standards
- `DESIGN.md` — pointer to the canonical Inman design system (Claude Code fetches the full version automatically)
- `.gitignore` — prevents junk files from entering the repo

After that, every new interactive is just a new folder (Option A above). Here's what a workbench repo looks like after a few projects:

```
taylor-interactives/
├── CLAUDE.md
├── DESIGN.md
├── .gitignore
├── brokerages-ranked/
│   └── index.html
├── mortgage-calculator/
│   └── index.html
└── mls-coming-soons/
    └── index.html
```

### Keep it under `inman-product`
Every repo should live in the `inman-product` GitHub organization, not on your personal account. This ensures continuity if team members change and keeps Inman's work in one place.

### Naming conventions
- **Workbench repos:** `{your-name}-interactives` or `{beat}-interactives` (e.g., `taylor-interactives`, `market-data-interactives`)
- **Standalone repos:** lowercase, hyphenated, descriptive of the content (e.g., `compass-partnership-map`, `brokerages-ranked-2026`)
- Avoid generic names like `Inman` or `tools`

### What's in the template

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Instructions Claude Code reads automatically — enforces Inman brand, code quality, accessibility, and deployment conventions. Includes a starter HTML boilerplate and recommended libraries. **Edit the "Project overview" line** to describe your interactive. |
| `DESIGN.md` | Pointer to the canonical [Inman design system](https://github.com/inman-product/brand-standards/blob/main/public/assets/downloads/Inman_Design.md), maintained in the `brand-standards` repo. Claude Code fetches it automatically when making visual decisions. |
| `.gitignore` | Prevents system files like `.DS_Store` from being saved to the repo. |

---

## 3. Working with Claude Code

### Starting a session
Open your project in Claude Code **from the repo root** — not from inside a subdirectory. This ensures Claude Code finds the `CLAUDE.md` file that enforces brand standards:
- **Desktop app:** Open Claude Code, then drag your repo folder (e.g., `taylor-interactives/`, not `taylor-interactives/mortgage-calculator/`) into the window, or use File → Open Folder
- **Terminal:** `cd` into your repo root and run `claude`

With `CLAUDE.md` in place, Claude Code will automatically follow Inman's brand guidelines and project conventions. It fetches the latest design system from the `brand-standards` repo when it needs to make visual decisions. You can then tell it which subdirectory to work in.

### Effective prompting
Be specific about what you're building and who it's for.

**Good:** "Build an interactive map showing MLS partnership coverage by county. Users should be able to click a county to see which MLS covers it. Use Leaflet for the map. Data is in `data/partnerships.json`."

**Less good:** "Make a map of MLS partnerships."

### Iterating on your work
- Ask Claude Code to review its own output: "Review this for accessibility issues" or "Does this match the design system?"
- Test at multiple screen sizes before publishing
- If something looks wrong, describe what you see: "The legend overlaps the map on mobile" is more useful than "fix the layout"

### What CLAUDE.md handles for you
If your project has the standard `CLAUDE.md` in place, Claude Code will automatically fetch the design system and use the right fonts, colors, class naming conventions, and accessibility patterns. You shouldn't need to correct it on these basics.

### What you still need to watch for
- **Test on mobile.** If you set up the Chrome DevTools MCP (see section 1), Claude Code can screenshot your interactive at different screen widths and catch layout problems itself. If you didn't, resize your browser or check on your phone before shipping.
- **Review the data.** Claude Code doesn't know if the numbers are right. Verify data accuracy yourself.
- **Don't over-engineer.** If Claude Code suggests adding React, a build system, or a component framework, push back. Vanilla HTML/CSS/JS is almost always sufficient for editorial interactives.

### Without Claude Code
If you need to add or update files without Claude Code, you can do it directly on GitHub:
1. Navigate to your repo on github.com
2. Click **Add file → Upload files**
3. Drag your HTML file (and any data files) into the upload area
4. Click **Commit changes**

This works, but you won't get the automatic brand enforcement, accessibility checks, or design system compliance that Claude Code provides.

---

## 4. Building the Interactive

### Recommended technology choices

**Default stack:** Vanilla HTML + CSS + JavaScript. No build tools, no frameworks. This is the right choice for most editorial interactives.

**When to add a library:** The `CLAUDE.md` file includes a table of recommended libraries with CDN URLs (Leaflet, Chart.js, D3, Choices.js). Claude Code will reference this automatically. All libraries are loaded from CDN — no `npm install`, no `node_modules`, no build step.

**Scrollytelling:** For narrative interactives that reveal content as the reader scrolls, use the `IntersectionObserver` API (built into the browser, no library needed). Several Inman interactives already use this pattern well. Add `prefers-reduced-motion` support when using scroll-triggered animations.

### Brand consistency
Your interactive should feel like it belongs on Inman. At minimum:

- **Colors:** Use the Inman palette. The starter HTML boilerplate in `CLAUDE.md` includes all CSS custom properties pre-defined. Claude Code will include these automatically.
- **Typography:** Use HEX Franklin for UI and body text. Use Harriet Display for editorial headlines if appropriate.
- **Layout:** Max content width of 970px, centered. Cards have 0px border-radius (sharp edges). Buttons get 9px radius.

### Handling data

A common pattern today is hardcoding all data directly in the JavaScript inside `index.html`. This works for a first draft but makes updates painful — to change a number in a chart, you have to edit HTML and risk breaking something.

**Better approach by dataset size:**
- **Small datasets** (under ~20 rows): inline in the JavaScript is fine
- **Medium datasets**: separate `.json` or `.csv` file in a `data/` directory. This lets you update data without touching code, and makes changes easier to review in a diff.
- **Large datasets** (hundreds of GeoJSON files, etc.): consider whether all the data is necessary, or if you can pre-aggregate. One repo currently has 400+ individual GeoJSON files — a single combined file would be simpler.
- **Never commit sensitive or embargoed data** to a public repo

### Accessibility basics
Accessibility is inconsistent across existing interactives — some have strong ARIA support and reduced-motion handling, others have none. Every interactive should meet this baseline:

- Use semantic HTML (`<header>`, `<main>`, `<nav>`, `<button>` not `<div onclick>`)
- Add `alt` text to images and `aria-label` to interactive controls
- Ensure interactive elements are keyboard accessible
- Test with sufficient color contrast (4.5:1 minimum for text)
- Add `@media (prefers-reduced-motion: reduce)` to disable animations for users who need it
- Include screen-reader-only text for data visualizations (e.g., a text summary of what the chart shows)

---

## 5. Deployment

### GitHub Pages
GitHub Pages is the default deployment target for all Inman interactives.

**You need to enable Pages once per new repo.** GitHub's template feature copies files but not settings, so each repo you create from the template needs this one-time setup:

1. Go to your repo on GitHub → **Settings** → **Pages**
2. Under "Build and deployment," set Source to **Deploy from a branch**
3. Select the **main** branch and **/ (root)** folder
4. Click **Save**

Your interactive will be live within a minute or two at:
- **Standalone repo:** `https://inman-product.github.io/your-repo-name/`
- **Workbench repo:** `https://inman-product.github.io/your-workbench/project-folder/`

After that, **every push to `main` automatically redeploys.** There is no separate deploy step. For a workbench repo, all subdirectories are served automatically.

### Visibility
- **Public repos** are required for GitHub Pages on the free plan. This is fine for published interactives — they're meant to be seen.
- **Private repos** can use GitHub Pages on paid plans. Use private for interactives that contain pre-publication data or are still in development.

### Custom domains
[TBD — does Inman want to serve interactives from a subdomain like `tools.inman.com` or `data.inman.com`?]

---

## 6. Embedding in WordPress

Your interactive lives on GitHub Pages. To display it inside an Inman article, you embed it in WordPress so it loads inside the article page.

Every interactive built with this template includes a small script ([Frames](https://github.com/rdmurphy/frames), ~1KB) that automatically communicates its height to the parent page. This means the embed can resize itself to fit its content — no more guessing a `height` value.

### Auto-resizing embed (recommended)

If the Frames parent script is loaded in your WordPress theme (a one-time setup — see below), embedding is a single line. In the classic editor, switch to the **Text** tab and paste:

```html
<div data-frame-src="https://inman-product.github.io/your-repo-name/" data-frame-attribute-title="Description of the interactive">&nbsp;</div>
```

That's it. The iframe is created automatically, and its height adjusts to fit the content. No `height` value to guess.

Replace `your-repo-name` with your actual repo name. For a workbench repo, include the subdirectory: `your-workbench/project-folder/`. Always write a short `data-frame-attribute-title` describing the interactive — this is read by screen readers.

**Important:** Keep the `&nbsp;` inside the div. WordPress's classic editor can strip empty elements — the non-breaking space prevents that. If you find the div is disappearing when you switch between Visual and Text tabs, this is why.

**One-time WordPress theme setup:** Add these two lines before `</body>` in your theme's `footer.php`:
```html
<script defer src="https://unpkg.com/@newswire/frames@1.0.0/dist/frames.umd.js"></script>
<script>document.addEventListener('DOMContentLoaded', function() { newswireFrames.autoInitFrames(); });</script>
```

Once this is in place, every `data-frame-src` div on the site will automatically become a responsive embed.

### Fallback: manual iframe embed

If the Frames parent script isn't set up in WordPress yet, use a standard iframe instead:

```html
<iframe
  src="https://inman-product.github.io/your-repo-name/"
  width="100%"
  height="600"
  style="border: none;"
  title="Description of the interactive"
  loading="lazy"
></iframe>
```

The `height` is a fixed pixel value you'll need to adjust — `600` is a starting point, but a tall table might need `1200` and a compact calculator might only need `400`. Preview and adjust until there's no clipping or excess whitespace.

**Don't remove these attributes:**
- `title` — describes the interactive for screen readers (required for accessibility)
- `loading="lazy"` — prevents the iframe from slowing down the article before the reader scrolls to it
- `style="border: none;"` — removes the default border browsers put around iframes

### Adding the embed in WordPress

1. In your post editor, switch from the **Visual** tab to the **Text** tab (top right of the editor area)
2. Place your cursor where you want the interactive to appear
3. Paste the embed code (either the `data-frame-src` div or the iframe)
4. Switch back to **Visual** to confirm it rendered — you'll likely see a gray box or blank space, which is normal. The interactive will display correctly on the live page.
5. Click **Preview** to see the actual interactive before publishing

### Tips for embeds
- Always preview the published article — the embed may look different from the editor preview
- Test at phone width (resize your browser to ~375px) to make sure the interactive fits
- If using the manual iframe and the content appears cut off, increase the `height` value

---

## 7. Publishing to the `inman-product` Organization

All interactives should live under the `inman-product` GitHub organization. See **Section 2** for how to create a workbench or standalone repo there.

### Transferring a personal repo
If you've been building on a personal GitHub account and want to move a repo to the org:
1. Go to your repo on GitHub → Settings → scroll to "Danger Zone" → Transfer Repository
2. Type `inman-product` as the new owner
3. GitHub will set up redirects from the old URL automatically

After transfer, update the GitHub Pages URL in any existing article embeds.

### Access and permissions
[TBD — who has admin access to `inman-product`? What permission level do editors get?]

---

## 8. Checklist: Before You Ship

**You should verify these yourself:**
- [ ] Interactive works on desktop and mobile (resize your browser or check your phone)
- [ ] Data is accurate — numbers, names, and dates match your source
- [ ] Data sources are credited where appropriate
- [ ] Project lives under `inman-product` (not your personal GitHub account)
- [ ] GitHub Pages is enabled (see Section 5)
- [ ] The embed has a title describing the interactive (either `title` on the iframe or `data-frame-attribute-title` on the Frames div)

**Claude Code handles these, but worth a glance:**
- [ ] Colors and typography match the Inman brand
- [ ] Interactive is keyboard accessible (try tabbing through it)
- [ ] Layout doesn't overflow or break on small screens

---

## Appendix: Quick Reference

### Inman brand colors
| Name | Hex | Use |
|------|-----|-----|
| Inman Blue | `#0a84ff` | Links, interactive elements, accents |
| Inman Dark | `#161a48` | Headers, dark surfaces |
| Inman Red | `#da3832` | CTAs, alerts, breaking news |
| Near-Black | `#232323` | Body text |
| Medium Gray | `#444444` | Secondary text, metadata |
| Light Gray | `#f3f3f3` | Backgrounds, dividers |
| Light Blue Wash | `#eff8fb` | Featured/sponsored section backgrounds |

### Inman typography
| Font | Use |
|------|-----|
| HEX Franklin | UI text, headlines, body copy |
| Harriet Display | Feature/editorial headlines, pull quotes |
| Tungsten | Event branding, large-format display (sparingly) |

### Optional: GitHub CLI (`gh`)
If you're comfortable with the command line, the [GitHub CLI](https://cli.github.com/) lets you create repos, enable Pages, and manage pull requests without leaving the terminal. It's not required — everything it does can be done on github.com — but some editors find it faster.

```bash
# Install (macOS)
brew install gh
gh auth login

# Create a new repo under the org
gh repo create inman-product/my-interactive --public

# Clone an existing repo
gh repo clone inman-product/my-interactive
```
