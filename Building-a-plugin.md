# Building a plugin

A plugin is a directory under `plugins/` with up to four files:

```
plugins/myplugin/
  plugin.json     # manifest — required
  server.py       # optional — fetch() / blueprint() / choices()
  client.js       # optional — default export render(host, ctx)
  client.css      # optional — scoped to the cell's shadow DOM
```

Drop the folder in, restart, the loader picks it up. Done.

## plugin.json

The manifest declares everything the loader needs to know without parsing code.

```json
{
  "id": "myplugin",
  "label": "My Plugin",
  "icon": "ph-star",
  "version": "1.0.0",
  "kinds": ["widget"],
  "full_bleed": false,
  "cell_options": [
    { "name": "label", "label": "Label", "type": "text", "default": "Hello" },
    { "name": "count", "label": "Count", "type": "int", "default": 3 }
  ],
  "settings": {
    "title": "My Plugin",
    "fields": [
      { "key": "MYPLUGIN_CACHE_S", "label": "Cache (seconds)", "type": "int", "default": 600 }
    ]
  },
  "choice_providers": ["myplugin_choices"],
  "admin_nav": {
    "label": "My Plugin",
    "icon": "ph-star",
    "endpoint": "myplugin.index"
  }
}
```

| Field | Purpose |
| --- | --- |
| `id` | Folder name; must match the directory |
| `label` | Display name in the UI |
| `icon` | Phosphor name (no leading `ph-` prefix isn't accepted; use the full `ph-star`) |
| `version` | Free-form semver |
| `kinds` | Any of `widget`, `theme`, `font`, `admin` |
| `full_bleed` | When `true`, composer skips the inner cell padding so the widget fills edge-to-edge — for image-style widgets like gallery / APOD / unsplash / webpage |
| `cell_options` | Per-cell options the dashboard editor surfaces. Types: `text`, `bool`, `int`, `float`, `select` (with `choices` or `choices_from`), `date`, `color` |
| `settings.fields` | Plugin-wide settings that surface in `/settings` and read from env at fetch time |
| `choice_providers` | Names this plugin handles when another plugin's `cell_options` uses `choices_from` |
| `admin_nav` | Adds a sidebar entry in the admin UI to a Flask endpoint defined in `server.py` |

## server.py

```python
from flask import Blueprint, jsonify, render_template


def fetch(options, settings, *, panel_w, panel_h, preview=False):
    """Called once per cell render. Return a dict that gets passed to
    client.js as ctx.data. Server-side caches go here — there's no
    server framework managing freshness for you."""
    return {
        "label": options.get("label") or "Hello",
        "count": int(options.get("count") or 0),
    }


def choices(name: str):
    """Optional. Called when another plugin's cell_options has
    `choices_from: '<name>'`. Return a list of {value, label}."""
    if name == "myplugin_choices":
        return [{"value": "a", "label": "Option A"}]
    return []


def blueprint():
    """Optional. Returns a Flask Blueprint that gets mounted at
    /plugins/<id>/. Use this for plugins that need their own admin UI
    or REST API beyond the basic widget contract."""
    bp = Blueprint("myplugin", __name__, template_folder="templates")

    @bp.route("/")
    def index():
        return render_template("myplugin/admin.html")

    @bp.get("/api/items")
    def list_items():
        return jsonify({"items": []})

    return bp
```

`fetch()`'s `settings` dict is populated from the env vars declared in `plugin.json.settings.fields`. The render path passes them in fresh on every call — no caching at the framework level, so a `/settings` save (which restarts the process) takes effect on the next render.

## client.js

```javascript
// ES module — composer dynamic-imports it.
export default function render(host, ctx) {
  const d = ctx.data || {};
  const opts = ctx.options || {};
  const W = ctx.width || 800;
  const H = ctx.height || 480;

  // host is the .content div inside the cell's shadow root.
  // Paint into it however you like.
  host.innerHTML = `
    <article class="my">
      <h1>${escapeHtml(d.label || "")}</h1>
      <p>Count: ${d.count}</p>
    </article>
  `;

  // Optional: return a cleanup function that runs when the cell tears
  // down. Composer calls it when a different page navigates.
  return () => {};
}

function escapeHtml(s) {
  return String(s).replace(/[&<>"']/g, (c) => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", "\"": "&quot;", "'": "&#39;",
  }[c]));
}
```

The `ctx` argument:

| Field | What's in it |
| --- | --- |
| `data` | Whatever your `server.fetch()` returned |
| `options` | The cell's options dict (same shape as `cell_options` defaults) |
| `theme` | The 12 palette keys for this cell |
| `width` / `height` | The cell's pixel dimensions — use these for size-class branching |
| `compact` | True when the cell's options have `compact: true` |
| `preview` | True when this is the editor preview, not a real push |
| `for_push` | True when this render is going to Playwright (use to disable live tickers) |
| `has_page_header` | True on multi-cell pages where the page-level header strip is showing — usually means your widget should suppress its own clock/title chrome to avoid duplication |
| `signal` | AbortController signal — abort long-running async work if the cell tears down |

## client.css

Scoped to the cell's shadow root. Read theme tokens via the canonical CSS variables:

```css
@import url('/static/vendor/phosphor/style.css');

:host { display: block; height: 100%; }

.my {
  height: 100%;
  padding: 18px 22px;
  color: var(--theme-fg, #111);
  background: var(--theme-surface, var(--theme-bg, #fff));
  font-family: var(--theme-font, var(--font-family, system-ui, sans-serif));
}
.my h1 { color: var(--theme-accent, currentColor); }
```

Importing Phosphor inside the shadow root is the supported way to use the icon font — it's lazy-loaded once per page.

## Charts

`Chart.js` is shipped at `/static/vendor/chartjs/chart.umd.min.js` with a thin loader. Import it from any plugin:

```javascript
import { loadChart } from "/static/vendor/chartjs/loader.js";

const Chart = await loadChart();
new Chart(canvas, { ... });
```

The loader caches `window.Chart` and coalesces concurrent calls — multiple chart-using cells on the same page only fetch the UMD once.

## Size-class hooks

Most bundled widgets pick a CSS class from `ctx.height`:

```javascript
const sizeClass =
  H < 200 ? "h-xs" :
  H < 360 ? "h-sm" :
  H < 600 ? "h-md" :
  H < 900 ? "h-lg" : "h-xl";
```

Then size-tier rules in `client.css`:

```css
.my.h-xs .num { font-size: 22px; }
.my.h-sm .num { font-size: 36px; }
.my.h-md .num { font-size: 64px; }
.my.h-lg .num { font-size: 96px; }
.my.h-xl .num { font-size: 130px; }
```

**Avoid `vw` / `vh` units.** The cell iframe runs at panel native pixels, so `1vw` on a 1200-px-wide panel is 12px — a `12vw` hero font becomes 144px on a 200×100 mini cell. Use fixed pixels per size class instead.
