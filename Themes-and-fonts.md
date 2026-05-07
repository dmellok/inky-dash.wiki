# Themes and fonts

## Themes

A theme is a palette of 12 colour tokens applied per-cell via shadow-DOM CSS variables. Bundled themes live in [`plugins/themes_core/plugin.json`](https://github.com/dmellok/inky-dash/blob/main/plugins/themes_core/plugin.json); user themes are JSON files saved by the theme builder under `data/themes/`.

### The 12 palette keys

| Key | Used for |
| --- | --- |
| `bg` | Page background under the cells |
| `surface` | Card / cell background |
| `surface-2` | Tonal tile inside cards (metric pills, chart fills, scale tracks) |
| `fg` | Primary text |
| `fg-soft` | Secondary text |
| `muted` | Tertiary / labels |
| `accent` | Hero numbers, icons, active states, chart strokes |
| `accent-soft` | Faint accent backgrounds (active pills) |
| `divider` | Hairline rules |
| `danger` | Error / above-threshold states |
| `warn` | Warning / mid-threshold states |
| `ok` | Success / below-threshold states |

Widgets read these as `--theme-bg` / `--theme-fg` / etc. — the composer rewrites the `bg → --theme-bg` mapping when building the cell wrapper.

### Light / dark grouping

The dashboard editor's theme dropdown groups themes into Light / Dark `<optgroup>`s, computed from the perceived luminance of `bg`:

```
0.2126·R + 0.7152·G + 0.0722·B  > 140  →  light
```

Same heuristic in the theme builder's list.

### Bundled themes

19 in total — 7 light (light, daisy, sage, coral, cerulean, lilac, sand) and 12 dark (twilight, ember, lime, cobalt, carmine, midnight, vapor, orchid, velvet, neon, iris, bauhaus-plum). Cover roughly:

- Neutral defaults: `light` (cool slate), `twilight` (warm cream-on-charcoal)
- Punchy lights: `daisy` / `coral` / `sage` / `cerulean` / `lilac` / `sand` — saturated bgs with deep accents
- Dark families: `midnight` / `cobalt` (cool blues), `ember` / `carmine` (warm reds), `vapor` / `orchid` / `velvet` (purples), `neon` / `lime` (greens), `iris` (violet), `bauhaus-plum` (a desaturated user-saved theme that ships as a starter)

### Theme builder

`/plugins/theme_builder/` is a full palette editor:

- Sidebar lists every theme grouped Light / Dark, with bundled vs user pills
- Editor pane is one colour input per palette key
- Preview pane is a miniature dashboard rendering the same widget patterns the real composer uses (hero card, tonal stat tiles, todo with progress bar, status pills) so you see how each key reads in practice

Bundled themes are read-only — clone first to edit. User themes save as `data/themes/<id>.json` and surface in every theme dropdown immediately.

## Fonts

38 woff2 fonts bundled in [`plugins/fonts_core/plugin.json`](https://github.com/dmellok/inky-dash/blob/main/plugins/fonts_core/plugin.json), grouped roughly by feel:

- **Modern (clean contemporary sans)** — Inter, Plus Jakarta Sans, Onest, Geist, Hanken Grotesk, Public Sans, Lexend, Work Sans, Nunito, Lato, etc.
- **Mid-century / retro / geometric** — Jost, Sen, Dosis, Sora, Karla, Questrial, Comfortaa, Krona One
- **Thick / bold / display** — Anton, Bebas Neue, Russo One, Black Ops One, Titan One, Ultra, Bowlby One, Alfa Slab One, Bungee, Bagel Fat One

### One global font, not per-theme

Earlier versions had a font field per theme. This was simplified — one global font for the whole app, set via the **Font** card in the theme builder sidebar. The picker writes to `data/preferences.json`. Themes carry palette only.

### Weight picker

Below the font picker is a Weight dropdown. It auto-filters to the weights the chosen font actually ships with — picking a single-weight font (Anton, Bebas Neue, etc.) gives you "Regular (400)" only; picking Plus Jakarta Sans gives you Light / Regular / Bold.

The weight is applied as `body { font-weight: <n> }` only when not 400 — so widgets that hardcode their own weights (display-bold hero numbers, uppercase labels) still win, but everything else inherits.
