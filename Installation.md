# Installation

## Prerequisites

- **Python 3.11+** (the code uses 3.11 stdlib features like `tomllib` / `zoneinfo`)
- **An MQTT broker** the companion can reach over the LAN (Mosquitto, the broker built into Home Assistant, etc.)
- **A Pimoroni Inky Impression panel** wired to a Raspberry Pi running the listener (see "Panel listener" below)

## Companion setup

```bash
git clone https://github.com/dmellok/inky-dash.git
cd inky-dash

# Python 3.11+ recommended — venv keeps your system Python clean
python3 -m venv .venv
source .venv/bin/activate

# Install Python deps + the headless Chromium that Playwright needs
pip install -r requirements.txt
playwright install chromium

# Copy the example .env and fill in the panel + MQTT bits
cp .env.example .env
$EDITOR .env

# Run
python app.py
# → http://localhost:5555
```

The first launch creates `data/` (pages, schedules, todos, history.db, render cache, uploads). Open `http://<host>:5555/widgets` to enable the plugins you want, then `http://<host>:5555/dashboards/new` to compose your first page.

## Panel listener (the Pi side)

The companion does the rendering; the Pi does the painting. The reference listener lives in its own repo:

```bash
# On the Raspberry Pi attached to the panel:
git clone https://github.com/dmellok/inky-dash-listener.git
cd inky-dash-listener
sudo ./install.sh
```

This installs `inky-mqtt.service` (a systemd unit) which subscribes to `inky/update`, fetches the rendered PNG, paints it onto the Inky Impression, and republishes panel state to `inky/status`. Make sure the companion's `MQTT_TOPIC_UPDATE` matches the listener's `MQTT_TOPIC` (default `inky/update` on both — leave it alone and it just works).

Full setup, MQTT contract, troubleshooting → [[Panel listener]].

## Verifying the install

- `http://<host>:5555/widgets` — should list ~30 plugins and show a green "loaded" badge per row.
- `http://<host>:5555/api/status` — JSON status (panel size, MQTT topics, last push).
- `http://<host>:5555/dashboards/new` — the editor; pick a layout, add a cell, hit Save & push.

If the panel doesn't paint, the issue is almost always either MQTT (broker unreachable, wrong topic) or `PUBLIC_BASE_URL` (the listener can't reach the companion to fetch the PNG). Both surface in `data/history.db` errors and on the Send page's history list.
