# Send page

`/send` is the unified push interface. Every push (whether from the editor, a schedule, or this page) goes through the same render → publish → history pipeline; the Send page just exposes the manual entry points.

## Three sources

### Image tab

Three sub-tabs:

- **From file** — drag-and-drop or browse. Uploads to `data/uploads/` and gets an upload id.
- **From URL** — paste a URL; the companion fetches it and treats the result as a regular upload.
- **From webpage** — render any URL through headless Chromium (Playwright). Useful for live dashboards from the wider web — Home Assistant cards, Stack Overflow front page, etc.

Shared options below the source tabs:

| Option | What it does |
| --- | --- |
| `Rotate` | 0° / 90° / 180° / 270°. **Acts as an offset on top of the panel's intrinsic rotation** — portrait panels already get +90° automatically, so a setting of 0° keeps the orientation natural |
| `Scale` | `fit` (contain), `fill` (cover), `stretch`, `center` — how the image fills the panel |
| `Background` | Solid colours + `blurred` (zoomed blurred copy of the image behind the foreground) |
| `Saturation` | 0..1 — slider, applied at render time |

### Dash tab

Lists every saved dashboard. Click a row to select it (radio-button style); the right preview pane loads `/compose/<id>` in an iframe at panel aspect ratio. Click **Push selected dashboard** to fire.

### History tab

SQLite-backed list of every push attempt — successful and failed. Click a row to preview the rendered PNG in the side card. Per-row **Replay** button re-fires the exact wire payload. **Clear all** wipes both the table and the underlying render PNGs.

## Side preview pane

The right side of the page is a sticky preview card that follows the active tab:

- **Image tab** — `<img>` for file/URL sources, iframe for webpage. Live-updates when you change rotate / scale / bg / saturation.
- **Dash tab** — iframe of `/compose/<id>` at panel native pixels with a CSS `transform: scale()` to fit the column. Same trick the dashboard editor uses, so layouts that depend on the actual panel viewport (e.g. `grid_2x2` widget reflows) render correctly.
- **History tab** — full PNG of the selected push.

## Lockout

Pushes have a `REFRESH_LOCKOUT_SECONDS` cooldown (default 30s). After a successful push the **Push** button shows a countdown — same lockout that gates schedules.
