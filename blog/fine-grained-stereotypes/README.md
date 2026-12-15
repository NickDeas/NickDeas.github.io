# Blog template

A self-styled, Distill-lineage template for the fine-grained-stereotypes
interpretability blog: plain HTML/CSS/JS, no build step, no framework
identity to fight when you re-theme it.

## Structure

```
.
├── index.html                        # main article page
├── pages/
│   └── example-widget-demo.html      # reference page — working widget demos, delete once copied from
├── assets/
│   ├── css/
│   │   ├── tokens.css                # ALL colors/fonts/spacing — edit this to re-theme
│   │   ├── base.css                  # reset + typography
│   │   ├── layout.css                # header/footer/TOC/sidenote/article grid
│   │   └── components.css            # buttons, callouts, widget chrome
│   ├── js/
│   │   ├── shared-chrome.js          # <site-header>/<site-footer> custom elements + nav config
│   │   ├── toc.js                    # auto-builds TOC + scroll-spy from your h2/h3s
│   │   ├── copy-blocks.js            # wires up copy-to-clipboard buttons (citation boxes, etc.)
│   │   └── widgets/
│   │       ├── network-demo.js       # draggable D3 force graph (demo)
│   │       └── plotly-demo.js        # button-driven Plotly figure (demo)
│   └── img/
└── .nojekyll                         # tells GitHub Pages not to run Jekyll on this
```

## Adding a page

1. Copy `pages/example-widget-demo.html` (or `index.html`) as a starting point.
2. Set `<site-header root="../" current="your-page-key">` — `root` is the
   relative path back to the folder containing `index.html` (`"./"` at the
   root, `"../"` one level down in `pages/`, `"../../"` two levels down,
   etc.). Do the same for `<site-footer root="...">` and your CSS/JS
   `<link>`/`<script>` paths.
3. Add an entry to `NAV_LINKS` in `assets/js/shared-chrome.js` so the new
   page shows up in the nav on every page automatically.

## Theming

Everything visual is a custom property in `assets/css/tokens.css` —
`base.css`/`layout.css`/`components.css` never hard-code a color, font, or
spacing value. To make this not look like a copy of any other blog:

- **`--color-accent` / `--color-accent-ink`** — the single highest-impact
  choice. Currently a red, deliberately not the blue commonly seen on
  Distill-lineage ML blogs.
- **`--font-serif` / `--font-sans`** — typeface pairing. A Google Fonts
  `<link>` for the current pairing (Source Serif 4 / IBM Plex Sans) is
  commented out in the `<head>` of each page — uncomment it there, or swap
  in different families and load them the same way.
- **`--content-max-width` / `--sidenote-width` / `--toc-width`** — overall
  page proportions and how airy it feels.
- **Dark mode** is wired up (see the theme toggle button in the header) and
  uses the same token names under `:root[data-theme="dark"]`, so it never
  needs separate component rules.

## Widgets

Widget-specific JS lives under `assets/js/widgets/`, loaded only on pages
that use them (see the `<script>` tags at the bottom of
`pages/example-widget-demo.html`) — the shared chrome/TOC scripts load
site-wide, but D3/Plotly and per-figure logic stay page-scoped so the main
article page doesn't pull in libraries it doesn't need.

Two working patterns are included as reference:

- **Draggable network** (`network-demo.js`) — D3 v7 force simulation,
  nodes draggable, "reheat" and "add node" controls. Swap `DEMO_NODES`/
  `DEMO_LINKS` for real data (e.g. attention heads/MLP layers as nodes,
  attribution weights as edges).
- **Button-driven Plotly figure** (`plotly-demo.js`) — uses `Plotly.react`
  (not a full redraw) so switching datasets animates. Swap
  `DATASET_A`/`DATASET_B` for real distributions.

Markup pattern for any figure:

```html
<figure class="widget full-bleed">
  <div class="widget-controls"> ... buttons ... </div>
  <svg id="..." class="widget-canvas"></svg>   <!-- or <div> for Plotly -->
  <figcaption><span class="fig-number">Figure N.</span> Caption text.</figcaption>
</figure>
```

Drop the `full-bleed` class to keep a figure within the normal text column
instead of extending into the sidenote margin.

## Sidenotes, TOC, math, citations

- **Sidenotes**: `<label class="sidenote-number"></label><span class="sidenote">note text</span>`
  right after the word being annotated. Numbering is automatic via CSS
  counters — no JS, no manual numbers to keep in sync. They float into the
  right margin on wide screens and become inline notes on narrow ones.
- **TOC**: automatic from `<h2>`/`<h3>` headings inside `.article-body` —
  `assets/js/toc.js` builds it and highlights the section in view. Just
  write headings normally.
- **Math**: KaTeX, loaded via CDN, auto-renders `\( ... \)`, `\[ ... \]`,
  and `$$ ... $$`.
- **Citations/references**: no auto-citation system by design (kept
  simple) — write numbered references in the `.references` section at the
  bottom of `index.html` and link to them manually (`<a href="#ref-1">`).
  Ask me if you want this upgraded to auto-numbered `[1]`-style citations
  later.
- **Copy-to-clipboard**: wrap a `<pre>` in `<div class="citation-box">` and
  add a `<button class="copy-btn" data-copy-target="the-pres-id">Copy</button>`
  pointing at its id — see the two boxes in the Citation section of
  `index.html` for the pattern. Not citation-specific despite the name; the
  same pair works around any block (a config snippet, a shell command)
  where a copy button is useful.
- **Wrapping long code/text lines**: `<pre>` scrolls horizontally by
  default so monospace alignment survives narrow viewports. Add
  `class="wrap"` to a `<pre>` (as done on the plain-text citation block) to
  make it wrap instead — better for prose-like content such as a citation
  string, worse for anything where column alignment matters (like BibTeX).

## Deploying to GitHub Pages

This site is 100% relative-pathed (`./assets/...`, `../assets/...`, etc.)
— no absolute paths — so it works unmodified at any subdirectory depth.
Two common setups:

**A. Dedicated repo for this blog** (simplest): push this folder's
contents to the repo root, enable Pages in *Settings → Pages → Deploy from
a branch → `main` / `/ (root)`*. The site is served at
`https://<username>.github.io/<repo-name>/`.

**B. Subfolder of an existing Pages site**: copy this folder's contents
into e.g. `research/llm-stereotypes/` inside a repo that already has Pages
enabled (or an existing GitHub Pages-hosted lab/personal site). It will be
served at `https://<username>.github.io/<repo-name>/research/llm-stereotypes/`
with no path changes needed on your end, since every reference here is
relative to the page, not the domain root.

In both cases keep `.nojekyll` at the same level as `index.html` — it stops
GitHub Pages from running its default Jekyll build (which otherwise
ignores folders/files starting with `_` and can interfere with plain
static HTML).

## What's still a placeholder

- `index.html` has bracketed `[...]` placeholder text throughout — title,
  authors, abstract, section content, citation block. Replace with your
  real text.
- `REPO_URL` and `SITE_TITLE`/`SITE_SHORT_TITLE` near the top of
  `assets/js/shared-chrome.js` — update before publishing.
- `assets/img/social-preview.png` referenced in `index.html`'s Open Graph
  tags doesn't exist yet — add one (or remove the tag) before sharing
  links externally.
- `pages/example-widget-demo.html` is a reference/demo page, not part of
  the paper narrative — delete it (and its nav entry in
  `shared-chrome.js`) once you've copied what you need from it, or keep it
  as a permanent "interactive figure index" if that's useful.
