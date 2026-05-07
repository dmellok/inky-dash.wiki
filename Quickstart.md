# Quickstart

Five-minute path from a fresh clone to a dashboard on the panel.

## 1. Boot

```bash
python app.py
# → http://localhost:5555
```

You'll land on the **dashboard list**. Empty by default.

## 2. Pick a panel preset (once)

`http://<host>:5555/settings` → **Panel** → pick the preset matching your hardware (e.g. `Inky Impression 7.3" landscape`). Hit **Save & restart**. The companion re-execs cleanly, so this is a 2-second pause.

Why: portrait-vs-landscape detection drives a base 90° rotation on every push automatically (see [[Configuration]]).

## 3. Compose a dashboard

`/dashboards/new`:

1. **Layout** — pick a tile (single is fine to start).
2. **Theme** — pick from the dropdown (light or dark group). Each cell can also override.
3. **Cells** — for each cell, pick a widget. Widget options appear inline below.
4. **Save**.

The right pane shows a live preview at panel aspect ratio. It uses the same render code the push pipeline uses — what you see is what gets painted.

## 4. Push it

Either:

- Hit **Save & push** in the editor, or
- Go to `/send` → **Dash** tab → pick the dashboard → **Push selected dashboard**.

The Send page shows progress, a render preview, and a history list with replay buttons.

## 5. Wire up a schedule (optional)

`/schedules/new`:

- **Kind** — interval (every N minutes within a window) or one-shot (daily at HH:MM).
- **Target** — pick a saved dashboard.
- **Days** — leave empty for "every day", or pick weekdays / weekend / specific days.

Drag rows on `/schedules` to set priority — when several schedules fire in the same tick, the topmost wins (see [[Schedules]]).

---

Next: [[Dashboards]] for the composition system, [[Plugins]] for the widget catalogue, or [[Building a plugin]] if you want to extend it.
