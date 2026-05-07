# Configuration

Configuration lives in two places:

- **`.env`** — secrets + things that don't fit a UI (MQTT credentials, file paths, API keys).
- **`/settings` UI** — panel presets, plugin tunables, anything you want to change without an SSH session. The save button reloads the env via a clean re-exec.

## Environment variables

| Var | Default | Purpose |
| --- | --- | --- |
| `HOST` | `0.0.0.0` | Flask bind address |
| `PORT` | `5555` | Flask bind port |
| `PUBLIC_BASE_URL` | `http://localhost:5555` | URL the panel listener uses to fetch rendered PNGs. **Must be reachable from the Pi** — `localhost` won't work over the LAN |
| `PANEL_WIDTH` / `PANEL_HEIGHT` | `800` / `480` | Native panel resolution. If `height > width` the panel is treated as portrait and a base 90° rotation is composed onto every push automatically |
| `DATA_DIR` | `data` | Where pages, schedules, history.db, renders, uploads, todos, galleries live |
| `RENDER_DIR` | `data/renders` | Where rendered PNGs are written |
| `UPLOAD_DIR` | `data/uploads` | Where the Send page's file uploads land |
| `MAX_UPLOAD_BYTES` | `52428800` | 50 MB upload cap |
| `MQTT_HOST` / `MQTT_PORT` | — / `1883` | Broker the companion publishes to |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | — | Optional creds |
| `MQTT_CLIENT_ID` | `inky-dash-companion` | Client id; bump if you run multiple instances |
| `MQTT_TOPIC_UPDATE` | `inky/update` | Topic the companion publishes wire payloads on |
| `MQTT_TOPIC_STATUS` | `inky/status` | Topic the listener publishes panel status to |
| `MQTT_TOPIC_LOG` | `inky/log` | Optional listener log stream |
| `STATUS_STALE_SECONDS` | `120` | If no status arrives within this window the panel is "offline" |
| `REFRESH_LOCKOUT_SECONDS` | `30` | Minimum gap between pushes (epaper hardware needs ~10s; 30s is safe headroom) |
| `LOG_BUFFER_SIZE` | `50` | Rolling MQTT log size kept in memory |

Plugin-specific settings (e.g. `NASA_API_KEY`, `WEATHER_ICON_SET`, `TODO_PRUNE_HOURS`) live in the same `.env` and surface in `/settings` automatically — each plugin's manifest declares which keys to expose.

## Panel auto-detect

`/settings` ships a **Panel** card with one-click presets for every Inky Impression size. Picking a preset writes `PANEL_WIDTH` / `PANEL_HEIGHT` and triggers a clean re-exec of the companion. The composer + push pipeline pick up the new size immediately.

## Save & restart

Settings the companion has cached at boot (env vars, plugin settings) need a process restart to take effect. The `/settings` Save button uses a small subprocess helper that:

1. Scrubs the managed env keys from the parent's environment
2. Re-execs the Python process

This is safer than reading `.env` on demand because it guarantees no stale values from the prior shell environment leak through. Done in ~1-2 seconds.

## Where state lives

| File / dir | What's in it |
| --- | --- |
| `data/pages.json` | Saved dashboards |
| `data/schedules.json` | Schedules (order matters — top wins on conflict) |
| `data/preferences.json` | Global font + body weight |
| `data/todos.json` | Todo widget items |
| `data/galleries.json` | Gallery widget folder mappings |
| `data/habits.json` | Habit widget — habit definitions + check-in dates |
| `data/widget_settings.json` | Plugin enable/disable overrides |
| `data/history.db` | SQLite push history (one row per push) |
| `data/renders/` | Rendered PNG cache (cleaned by history clear) |
| `data/uploads/` | Send-page image uploads |
| `data/themes/` | User-defined themes (saved from theme builder) |

The whole `data/` directory is gitignored.
