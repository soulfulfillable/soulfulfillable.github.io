# soulfulfillable.github.io

Source for **https://soulfulfillable.github.io** — a one-page portfolio of e-commerce
operations, reporting automation and Amazon listing work.

Static site: one `index.html`, one `favicon.svg`. No build step, no framework, no
tracking. Fonts come from Google Fonts; everything else is hand-written CSS, SVG and
about 200 lines of vanilla JavaScript.

## Structure

| Path | What it is |
|---|---|
| `index.html` | The whole site: styles, markup, case data, interactions |
| `favicon.svg` | The tab icon |
| `assets/og.png` | Social preview card (1200×630) used by link previews |

Inside `index.html`:

- **CSS** in `<style>` — design tokens at the top (`:root`), then layout blocks.
- **`CASES`** in the `<script>` — the eight case studies as data (title, context,
  what was built, pipeline, result, stack). The drawer renders from this array;
  the list rows above it are static markup.
- **Architecture diagram** — inline SVG in the `#system` section, with a stacked
  HTML fallback below 900px.

## Editing

Case text: change the matching object in `CASES`. Keep `n` in sync with the row's
`data-case` index in the list. Pipeline columns are `flow.sources`, `flow.process`,
`flow.outputs`.

Metrics, services and stack are plain HTML — edit in place.

## Preview

    python3 -m http.server 8000
    # http://localhost:8000

## Deploy

Push to `main`. GitHub Pages serves the repository root; no action needed.

---

No client names, data or figures from client systems appear in this repository.
Numbers and diagrams on the site are illustrative.
