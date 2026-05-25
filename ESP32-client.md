# ESP32 client

[`dmellok/esp32-inky-dash-client`](https://github.com/dmellok/esp32-inky-dash-client) is firmware for the Waveshare ESP32-based Spectra 6 e-ink driver board. Unlike the Raspberry Pi listener — which is always on and fetches a PNG to quantise locally — the ESP32 spends most of its life in deep sleep and wakes on a timer to fetch a pre-quantised, panel-native `.bin`.

This page walks through enabling the ESP32 publish path in the companion. The wire-format spec lives at **[MQTT contract](MQTT-contract)**.

## Why this path exists

|  | Pi listener | ESP32 client |
| --- | --- | --- |
| **Power source** | Wall power | Battery (LiPo) |
| **Always on?** | Yes | No — deep sleep |
| **Resize / quantise** | On-device | **Server-side** (firmware streams bytes straight to SPI) |
| **Wire payload** | PNG URL + scale options | URL to a panel-native 4-bpp `.bin` |
| **Retain on broker** | No | **Yes** (asleep clients need the latest frame on wake) |

The two are not mutually exclusive — both publish flows can run together. Every push generates both payloads.

## 1. Enable the publish flow

`/settings` → **Push targets** → toggle `publish_esp32` on.

When enabled, every push (manual + scheduled) generates a `.bin` file at `data/core/renders/<digest>.bin` alongside the PNG and publishes a retained payload to `inky/esp32/update`:

```json
{ "url": "http://<companion>/renders/<digest>.bin" }
```

The `.bin` is regenerated every push so quantisation-knob changes take effect immediately (they don't change the PNG digest).

## 2. Pick a panel model

`/settings` → **Panel** → `model`.

The companion needs to know the exact pixel grid to pack the `.bin` (the firmware refuses any buffer that isn't exactly `width × height / 2` bytes). Pick the preset that matches your hardware — see [Setup](Setup) for the supported list.

Send-page uploads of arbitrary-resolution images are **auto-resized server-side** to panel dims using the chosen scale mode (fit / fill / stretch / center). Dashboard renders already land at panel dims, so they pass through unchanged.

## 3. Tune the quantiser

`/settings` → **ESP32 quantisation**. These knobs are hidden when `publish_esp32` is off.

| Knob | Default | Notes |
| --- | --- | --- |
| `quant_dither` | `floyd-steinberg` | Also: `none`, `atkinson`, `jarvis`, `stucki`, `bayer-8x8`, `halftone`, `crosshatch`. Floyd-Steinberg is the default; the others trade error-distribution patterns. |
| `quant_saturation` | `1.0` | Pre-quantise multiplier. Bump to ~`1.3` to kill the "white speck on near-saturated solids" artefact (pushes pixels onto the palette before dither propagates error). Range `0.0`–`3.0`. |
| `quant_contrast` | `1.0` | Pre-quantise multiplier. Useful when near-black or near-white regions dither noisily. Range `0.0`–`3.0`. |

These only affect the ESP32 path — the Pi-listener PNG ships full-colour because the listener does its own gamut projection.

## 4. ESP32 status indicator

When the firmware publishes its first heartbeat to `inky/esp32/status` (retained), a battery / RSSI / IP indicator appears in the top-right of the admin UI. Hover for the last-seen timestamp.

The indicator goes **amber** when no heartbeat has been seen for `2 × sleep_interval_s` (configurable below). That usually means: dead battery, can't reach Wi-Fi, or firmware crashed before the heartbeat.

The heartbeat payload shape is documented at [MQTT contract → `inky/esp32/status`](MQTT-contract#inkyesp32status--esp32-heartbeat).

## 5. Deep-sleep interval

`/settings` → **ESP32 config** → `sleep_interval_s`.

How long the firmware sleeps between wakes. The companion publishes a retained `{"sleep_interval_s": N}` payload to `inky/esp32/config`; the firmware reads it on the next wake and applies it.

| Bound | Value |
| --- | --- |
| Min | `30` (30 s — debug-friendly minimum) |
| Max | `604800` (7 days) |
| Firmware compile-time default | `900` (15 min) |

Picking the right value is the main battery-life lever. Rule of thumb on a 2000 mAh LiPo with a 13.3" Spectra 6:

- `900` (15 min) — ~2 weeks per charge
- `1800` (30 min) — ~4 weeks
- `3600` (1 h) — ~8 weeks

The companion stays in sync with the broker on this — it doesn't persist the value to disk. If you restart the companion, it re-subscribes and the broker redelivers the retained payload.

## 6. Topic names

If you need to change any of the three ESP32 topics (`update`, `config`, `status`), `/settings` exposes them all. Defaults match the firmware constants — change only when you genuinely need to (multi-broker setups, name collisions).

Don't forget to flash the matching topic on the firmware side if you do.

## Troubleshooting

**Panel never updates after a push** — check `data/core/renders/<digest>.bin` exists on the companion and `mosquitto_sub -t 'inky/esp32/update'` sees the retained payload. If both ✓ but the panel's still old, the firmware can't reach the companion URL — verify `base_url` is the companion's **LAN IP**, not `localhost`.

**Heartbeat indicator is amber** — `mosquitto_sub -t 'inky/esp32/status'` to see when the last heartbeat actually arrived. Compare against `sleep_interval_s × 2`. If older than that: device is offline (dead battery, Wi-Fi issue, etc.).

**`esp32: image is (W, H), expected ...` error in push history** — fixed in v1.5.0+; the companion now auto-resizes oversized uploads. If you still see it, you're on an old build.

**`sleep_interval_s` doesn't apply** — the firmware only reads the topic on wake. New values take effect on the next scheduled wake-up, not immediately. Drop the value low temporarily to force a faster apply cycle.

## Where to look next

- **[MQTT contract](MQTT-contract)** — formal wire-format spec for all five topics
- **[Setup](Setup)** — broader first-run walkthrough
- [Firmware repo](https://github.com/dmellok/esp32-inky-dash-client) — flashing instructions, hardware notes
