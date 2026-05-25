# Setup

Walks through getting Inky Dash running end-to-end the first time. Assumes you've already cloned the repo and have an MQTT broker reachable on the LAN.

> Looking for the dev quickstart? [`README.md`](https://github.com/dmellok/inky-dash/blob/main/README.md) covers `git clone` and `install.sh`. This page picks up at first launch.

## 1. First launch

```bash
./scripts/install.sh
./scripts/run.sh
```

`run.sh` binds to **`0.0.0.0:5555`** by default. Open the UI at `http://localhost:5555` (or `http://<host-LAN-ip>:5555` from another device).

Override the port with `INKY_DASH_PORT=5556 ./scripts/run.sh` if 5555 is taken. On macOS, **avoid port 5000** — it conflicts with AirPlay Receiver.

## 2. Set the admin password

The admin UI is gated by a single shared password. First boot redirects to `/setup`:

- Pick anything reasonably long (your household shares this — there are no accounts).
- The password is stored as a PBKDF2-HMAC-SHA256 hash in `data/core/settings.json`. Empty string ⇒ "no password set" ⇒ /setup is reachable again.

**This isn't internet-grade auth.** Run on a private network only — VPN / Tailscale if you need remote access.

## 3. Configure the MQTT broker

`/settings` → **MQTT** section.

| Field | Notes |
| --- | --- |
| `host` | Broker IP or hostname. Required for any publishing to work. |
| `port` | Default `1883`. |
| `username` / `password` | Leave blank for an open broker. |
| `topic_update` | Default `inky/update` — frozen for the Pi listener wire format. |
| `topic_status` | Default `inky/status` — Pi listener publishes heartbeat here. |
| `client_id` | Default `inky-dash-companion`. Change only if you run multiple companions. |

You can pre-seed these from env vars before the first `install.sh` (or `run.sh`): `MQTT_HOST`, `MQTT_PORT`, `MQTT_USERNAME`, `MQTT_PASSWORD`, `MQTT_TOPIC_UPDATE`, `MQTT_TOPIC_STATUS`.

## 4. Pick a panel model + orientation

`/settings` → **Panel** section.

`Model` matches your physical hardware. Built-in presets cover Pimoroni Inky Impression and Waveshare Spectra 6:

| ID | Label | Native pixels |
| --- | --- | --- |
| `impression_4` | 4″ ACeP | 640×400 |
| `impression_5_7` | 5.7″ ACeP | 600×448 |
| `impression_7_3` | 7.3″ ACeP | 800×480 |
| `spectra_6_7_3` | 7.3″ Spectra 6 | 800×480 |
| `spectra_6_13_3` | 13.3″ Spectra 6 | 1600×1200 (default) |

`Orientation`: `landscape` (default) composes at native pixel grid; `portrait` composes at swapped dims (e.g. 1200×1600) and rotates 90° before publishing.

`Underscan` insets each edge in pixels — use it to push content inside a physical mat / bezel that occludes the panel rim.

## 5. Set the companion base URL

`/settings` → **Base URL**. This is the URL the **Pi listener** (or ESP32 firmware) uses to fetch the rendered PNG/.bin from this companion's `/renders/<digest>.png` (or `.bin`) endpoint.

- **Local-only dev**: `http://localhost:5555` (default).
- **Real deployment**: `http://<companion-LAN-ip>:5555` — `localhost` / `127.0.0.1` is unreachable from another device.

Wrong base URL ⇒ the panel never paints, even though the broker shows publishes. Most common first-run gotcha.

## 6. Choose the publish path(s)

`/settings` → **Push targets**. Three independent flows, any subset opt-in:

- **Pi listener** (`publish_python`, on by default) — publishes a PNG-URL JSON payload to `inky/update`. Pair with [`dmellok/inky-dash-listener`](https://github.com/dmellok/inky-dash-listener) on a Raspberry Pi attached to the panel.
- **Pi listener (bin)** (`publish_pi_bin`) — same Pi listener, newer wire: publishes a `.bin`-URL payload (`{"bin": "..."}`) on its own topic (default `inky/bin`). The .bin is the panel-native 4-bpp packed buffer — listener fetches and writes straight to the panel, no on-device quantise. Pair with a bin-capable build of the Pi listener.
- **ESP32 client** (`publish_esp32`) — publishes a panel-native `.bin`-URL JSON payload, retained, to `inky/esp32/update`. Pair with [`dmellok/esp32-inky-dash-client`](https://github.com/dmellok/esp32-inky-dash-client). See **[ESP32 client](ESP32-client)** for the dedicated walkthrough.

Any combination is valid — every push generates all enabled payloads. All off is also valid: useful for "render to disk for HA / debug" without broker traffic. The two .bin consumers share the same packed file on disk; the .bin is only generated once per push regardless of how many bin topics are publishing.

The exact wire format for each is on the **[MQTT contract](MQTT-contract)** page.

## 7. First push

`/editor` lists shipped dashboards. Pick one of the `show-*` samples or build your own from a layout picker.

Once a page is saved, hit `Push to panel` (top right). The Push history at `/send/history` shows every attempt with a thumbnail. If a push lands in the broker but the panel doesn't update, the issue is downstream (listener / firmware) — the history's "sent" status only attests that the MQTT publish succeeded.

## 8. Run as a service (Linux)

Once `run.sh` looks healthy, install a systemd unit so it survives reboots:

```bash
./scripts/install-service.sh
# log tail: journalctl -u inky-dash -f
```

`./scripts/install-service.sh --uninstall` removes the unit (leaves repo + `data/` alone). The service runs as the user who invoked the script; override with `INKY_DASH_SERVICE_USER=<user>`.

## Where to look next

- **[ESP32 client](ESP32-client)** — battery-powered Waveshare path setup
- **[MQTT contract](MQTT-contract)** — formal wire-format spec for both publish flows
- **[Writing a plugin](Writing-a-plugin)** — extend the widget catalog
- [`docs/architecture.md`](https://github.com/dmellok/inky-dash/blob/main/docs/architecture.md) — internals
