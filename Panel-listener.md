# Panel listener

The companion in this repo renders dashboards to PNG. The **listener** is the small daemon that runs on the Raspberry Pi attached to your e-ink panel — it subscribes to MQTT, fetches the rendered PNG, and paints it onto the Inky Impression.

The reference listener lives in its own repo:

> 👉 **[github.com/dmellok/inky-dash-listener](https://github.com/dmellok/inky-dash-listener)**

It's MIT-licensed, around 600 lines of Python, and ships with an installer that wires it up as a systemd service. You can run it without the companion — anything that publishes JSON to MQTT can drive the panel.

## Architecture

```
   companion (this repo)                          Pi (listener repo)
   ┌──────────────────────┐                     ┌────────────────────┐
   │ Playwright renders   │                     │ inky-mqtt.service  │
   │ dashboard → PNG      │                     │   ↓                │
   │   ↓                  │   inky/update       │ inky_mqtt.py       │
   │ publishes JSON       │ ──────────────────▶ │   spawns ↓ per job │
   │ {url, scale, ...}    │                     │ inky_render.py     │
   │                      │   inky/status       │   ↓                │
   │ subscribes for state │ ◀────────────────── │ Inky Impression    │
   └──────────────────────┘                     └────────────────────┘
```

Status (rendering / idle / offline) is republished as a **retained** message, so the Send page in the companion can show panel state immediately on load — no polling.

## What you need

- A Raspberry Pi with a Pimoroni Inky Impression panel attached.
- The [official Pimoroni Inky software](https://github.com/pimoroni/inky) installed. The installer expects the venv at `~/.virtualenvs/pimoroni`; pass `PIMORONI_VENV=/path/to/venv` if yours lives elsewhere.
- An MQTT broker reachable from both the Pi and the machine running the companion (Mosquitto on the LAN is the simplest setup).

## Install on the Pi

```bash
git clone https://github.com/dmellok/inky-dash-listener.git
cd inky-dash-listener
sudo ./install.sh
```

The installer:

1. Enables SPI + I²C via `raspi-config nonint`.
2. Adds `paho-mqtt`, `requests`, `python-dotenv` into the Pimoroni venv.
3. Copies `inky_mqtt.py` and `inky_render.py` to `/opt/inky-mqtt/`.
4. Prompts for broker / port / user / password / topic and writes `/etc/inky-mqtt/.env` (mode 0600).
5. Registers `inky-mqtt.service` and starts it.

Re-running is safe — it updates files in place and restarts the service.

## Match the topic with the companion

The companion's `.env` and the listener's `.env` need to agree on the MQTT topics:

| Companion (`.env`) | Listener (`/etc/inky-mqtt/.env`) | Default |
|---|---|---|
| `MQTT_BROKER` | `MQTT_BROKER` | — |
| `MQTT_TOPIC_UPDATE` | `MQTT_TOPIC` | `inky/update` |
| `MQTT_TOPIC_STATUS` | `MQTT_STATUS_TOPIC` | `inky/status` |

If you leave the defaults in both places, they'll just work.

## Smoke test

From any machine with `mosquitto-clients`:

```bash
# Push a random test image
mosquitto_pub -h <broker> -t inky/update \
  -m '{"url":"https://picsum.photos/1600/1200","scale":"fill"}'

# Watch the panel's status update in real time
mosquitto_sub -h <broker> -t inky/status -v
```

You should see `state: rendering` immediately, then `state: idle` ~30 s later when the e-ink refresh completes, with the picture on the panel.

## Operational tips

```bash
sudo systemctl status inky-mqtt
sudo systemctl restart inky-mqtt
sudo journalctl -u inky-mqtt -f      # follow live logs

sudoedit /etc/inky-mqtt/.env         # change broker / topic / log level
sudo systemctl restart inky-mqtt
```

## Why a fresh subprocess per render?

The `inky` driver gradually accumulates GPIO / SPI state inside a single process; after enough consecutive renders, `set_image()` and `show()` silently stop actually updating the panel. The listener works around this by spawning a fresh `inky_render.py` subprocess per job — the kernel resets all hardware state when it exits. Costs ~1 second of import overhead, invisible against the ~30-second e-ink refresh.

## Wire format

The companion publishes one JSON object per push:

```jsonc
{
  "url":        "http://<companion-host>:5555/renders/<file>.png",
  "rotate":     0,        // 0 | 90 | 180 | 270
  "scale":      "fit",    // fit | fill | stretch | center
  "bg":         "white",  // white | black | red | green | blue | yellow | orange
  "saturation": 0.5
}
```

`url` resolves to `<PUBLIC_BASE_URL>/renders/<file>.png` from the companion's `.env`. Make sure `PUBLIC_BASE_URL` is reachable from the Pi (LAN IP, not `localhost`).

The full payload contract — including the optional `path` form for local files and the status-topic shape — is documented in the [listener README](https://github.com/dmellok/inky-dash-listener#mqtt-contract).

## Troubleshooting

- **Service starts but panel never paints.** Check `journalctl -u inky-mqtt -f` for HTTP errors — usually `PUBLIC_BASE_URL` in the companion is set to `localhost`, which doesn't resolve from the Pi. Set it to the LAN IP / hostname of the companion machine.
- **`last_result: timeout` repeatedly.** The renderer was killed after 120 s. Most often the panel ribbon has come unseated — power-cycle the Pi.
- **`state: offline` shown in the companion.** The listener disconnected from MQTT. The broker auto-publishes this via the listener's Last Will. Restart the service or check broker logs.
