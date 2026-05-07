# Architecture

## The shape

```
   browser                companion (this repo)              panel
   ┌────────┐  HTTP    ┌─────────────────────────┐       ┌──────────┐
   │ /send  │─────────▶│  Flask                  │       │ listener │
   │ /comp* │          │   ├ composer (HTML+CSS) │       │ (Pi)     │
   │ /admin │          │   ├ plugin loader       │       │          │
   └────────┘          │   ├ schedule + push     │       │          │
                       │   └ history (SQLite)    │       │          │
                       │                         │ MQTT  │          │
                       │  Playwright ──────PNG──▶│──────▶│  paint   │
                       └─────────────────────────┘       └──────────┘
```

## Render pipeline

1. **Trigger** — schedule fires, manual push from `/send`, or "Save & push" in the editor
2. **Compose URL** — internal `/compose/<page_id>?for_push=1` is the canonical render entry point
3. **Headless render** — Playwright loads `/compose/...` at panel native pixels, waits for `body[data-ready]`, takes a screenshot
4. **Wire payload** — composer wraps the PNG path + the per-push options (rotate, scale, bg, saturation) into a JSON envelope
5. **MQTT publish** — payload goes to `MQTT_TOPIC_UPDATE`. The PNG itself stays on the companion; the envelope contains a URL the listener fetches it from
6. **Listener paints** — Pi-side loop downloads the PNG, applies wire-payload transforms, calls `inky.set_image()`, publishes status back on `MQTT_TOPIC_STATUS`
7. **History** — companion records the push (success / error / duration / wire payload / render filename) in `data/history.db`

## Shadow-DOM cell mounting

The composer uses a per-cell shadow root for style isolation. For each cell:

1. Build a wrapper `<div>` sized to the cell's rect, with `border-radius: cell_radius` and `--theme-*` CSS vars set to the cell's theme
2. Attach a shadow root
3. Inject a `<link>` to the widget's `client.css`
4. Inject a small base style with `:host { width: 100%; height: 100% }` and a `.content { padding: <inner> }` (where `<inner>` is `cell_radius` for normal widgets, `0` for `full_bleed`)
5. Dynamic-import `client.js` and call `default(content, ctx)`

This keeps each widget's CSS scoped to its own shadow tree — Phosphor `@import`s, `font-family`s, even `:host` rules can't leak across cells.

## Plugin loader

Boot sequence in `plugin_loader.py`:

1. Walk every directory under `plugins/` looking for `plugin.json`
2. Validate the manifest (`kinds`, `cell_options`, `settings.fields`, `full_bleed`, `themes`, `fonts` shapes)
3. If `server.py` exists, dynamic-import it and bind the `fetch / blueprint / choices` callables
4. If the plugin declares a Flask `blueprint()`, mount it at `/plugins/<id>/` with a per-blueprint `before_request` gate that 404s when the plugin is disabled
5. Build a synthetic `user_themes` plugin from `data/themes/*.json` so the theme builder's saves take effect without a restart

`registry.fetch_widget_data(plugin_id, options, panel_w, panel_h, preview)` is the single entry point the composer calls per cell — it injects the plugin's settings (read from env per the manifest declarations) and forwards the call to the plugin's `fetch()`.

## Composer route

`/compose/<page_id>` (or `/compose/draft/<draft_id>` for the editor preview):

1. Server resolves the `Page` from the page store, the per-cell themes, and the global font
2. Builds a `view` dict the template (`templates/composer.html`) flattens into HTML
3. The HTML loads `/static/composer.js` which:
   - reads the `<script type="application/json" id="page-config">` JSON
   - iterates cells, mounts each as a shadow-DOM widget per the contract above
   - tracks readiness — sets `body[data-ready]` once every cell's `default()` has resolved, signalling Playwright to screenshot

The same composer route is what the editor's preview iframe loads. WYSIWYG by construction.

## Schedule loop

`scheduler.py` runs a small background thread:

1. Tick every 10s by default
2. Walk the (priority-ordered) schedules list
3. For each enabled, due schedule:
   - Build the compose URL
   - Call `push_manager.push(...)`
   - On `PushBusy` (lockout window), defer to the next tick — no state change
   - On success or non-busy error, update `last_fired_at` / `last_result` / `last_error`
4. **Top-of-stack wins** — break after the first successful fire so two simultaneously-due schedules don't both paint within seconds

## State

| File | Owner | Notes |
| --- | --- | --- |
| `data/pages.json` | `state/pages.py` PageStore | Atomic write via `*.tmp` rename |
| `data/schedules.json` | `state/schedules.py` | Order matters; preserve on update |
| `data/history.db` | `state/history.py` | SQLite, single table, indexed by ts DESC |
| `data/preferences.json` | `state/preferences.py` | Global font + body weight |
| `data/widget_settings.json` | `state/widget_settings.py` | Per-plugin enable/disable |

## Restart helper

`/settings` Save uses `restart.py` to clean re-exec the process with the env vars stripped of managed keys — guarantees no stale shell-environment values leak past a save. Done in 1-2s.
