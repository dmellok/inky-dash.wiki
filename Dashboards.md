# Dashboards

A dashboard is a saved page composed of cells. Each cell is a widget plus its options and (optionally) its own theme.

## Layouts

| Name | Cells | Shape |
| --- | --- | --- |
| `single` | 1 | Full panel |
| `stack_2` | 2 | Two horizontal stripes |
| `stack_3` | 3 | Three horizontal stripes |
| `row_2` | 2 | Two vertical columns |
| `grid_2x2` | 4 | 2×2 grid |
| `hero_top_two_below` | 3 | 60%-tall hero on top, two cells below |
| `hero_bottom_two_above` | 3 | Two cells on top, 60%-tall hero below |
| `hero_left_two_right` | 3 | 60%-wide hero on left, two cells stacked right |
| `hero_right_two_left` | 3 | Two cells stacked left, 60%-wide hero on right |

Layout rects are normalised to 0..1 in `state/pages.py` `LAYOUTS`. `cell_gap` (px) and `cell_radius` (px) trim each rect at render time.

## Editor

`/dashboards/new` (or `/dashboards/<id>/edit`):

- **Layout picker** — tile grid, click to set
- **Theme** — page-level palette (drives the header strip + cells without explicit themes)
- **Header icon** — Phosphor name, with a search-filterable popover
- **Advanced** disclosure — header theme, bg colour, cell gap, cell radius
- **Cells** — one row per cell with widget select, theme override, and inline options for that widget
- **Live preview** on the right at panel aspect ratio

The preview iframe loads `/compose/draft/<draft_id>` — same renderer as the push pipeline, so what you see is what gets painted. The draft is regenerated on every change with a small debounce.

## Action bar

| Button | What it does |
| --- | --- |
| **Push without saving** | Render + push the current state without persisting |
| **Save** | Persist to `data/pages.json` |
| **Save & push** | Both |

## Per-cell themes

A cell that doesn't set its own theme inherits the page theme. Setting `cell.theme` overrides per-cell — useful when a multi-widget dashboard wants each cell visually distinct (a deep midnight panel for an APOD cell next to a sage panel for a wind cell, etc.).

The theme drops a `--theme-*` CSS variable set onto the cell's wrapper, which the widget's shadow root picks up. Widgets read the same canonical token names (`--theme-bg`, `--theme-fg`, `--theme-fg-soft`, `--theme-muted`, `--theme-accent`, `--theme-accent-soft`, `--theme-divider`, `--theme-surface`, `--theme-surface-2`, `--theme-danger`, `--theme-warn`, `--theme-ok`).

## Header theme override

For multi-cell layouts the page renders a small header strip at the top showing the dashboard name + clock. By default it inherits the page theme; setting `header_theme` overrides just the strip — handy when you want the chrome to clash deliberately with the cells below.

## cell_gap and cell_radius

Both default to **38 px** and **20 px** for new dashboards. The composer:

- Insets each cell's rect by `cell_radius` for the inner content area, then sets `border-radius: cell_radius` on the wrapper
- Reserves `cell_gap` worth of pixels between adjacent cells
- Full-bleed widgets (gallery, NASA APOD, Unsplash, webpage screenshot) drop the inner padding so the image fills the cell edge-to-edge inside the same rounded corners — see `full_bleed: true` in their manifests

## Gallery cells

Galleries live in `data/galleries.json` (managed via `/plugins/gallery/`). A gallery cell takes the gallery's id and a per-cell `mode` (random / sequential). The cursor for sequential mode lives on the gallery itself — multiple cells can share, or one cell can advance while another cell is random against the same folder.
