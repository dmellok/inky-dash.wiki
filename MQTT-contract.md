# MQTT contract

Formal wire-format spec for the topics Inky Dash publishes to and subscribes from. Pin this if you're porting a listener, debugging with `mosquitto_sub`, or wiring up a second device.

## Topics at a glance

| Topic (default) | Direction | Retained | Payload format |
| --- | --- | --- | --- |
| `inky/update` | publish → | no | JSON: PNG-URL payload (Pi listener wire format) |
| `inky/bin` | publish → | no | JSON: `.bin`-URL payload for the bin-capable Pi listener |
| `inky/status` | ← subscribe | yes | JSON: listener heartbeat (Pi side) |
| `inky/esp32/update` | publish → | **yes** | JSON: `.bin`-URL payload (ESP32 wire format) |
| `inky/esp32/config` | publish → / ← subscribe | **yes** | JSON: `{"sleep_interval_s": int}` |
| `inky/esp32/status` | ← subscribe | yes | JSON: ESP32 heartbeat |

All six topic names are configurable under `/settings`. The defaults match the firmware/listener constants — change only if you're running multiple devices on the same broker.

QoS is **1** across the board.

---

## `inky/update` — Pi listener

The original Inky Dash wire format. **Frozen since v3** — the same Pi listener works against v3 and v4 companions byte-for-byte.

**Direction**: companion → broker. Companion publishes; [`dmellok/inky-dash-listener`](https://github.com/dmellok/inky-dash-listener) subscribes.

**Retain**: `false`. Each push lands as a fresh message; missed pushes don't get re-delivered on listener reconnect.

**Payload** (JSON):

```json
{
  "url":        "http://192.168.50.42:5555/renders/abc123def456.png",
  "rotate":     0,
  "scale":      "fit",
  "bg":         "white",
  "saturation": 0.5
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `url` | string | HTTP(S) URL to a PNG hosted by the companion at `/renders/<digest>.png`. The listener fetches this. |
| `rotate` | int | One of `0` / `90` / `180` / `270`. 90° increments only. Pre-publish rotation lives on the companion (`PanelSettings.rotate_quarters()`), but this field still ships in case the listener wants to apply more. |
| `scale` | string | One of `fit` / `fill` / `stretch` / `center`. Tells the listener how to fit the PNG onto the panel grid. |
| `bg` | string | One of `black` / `white` / `red` / `green` / `blue` / `yellow` / `orange`. Fill colour for `fit` and `center` modes. |
| `saturation` | float | `0.0`–`1.0`. Passed to the listener's quantiser. |

The PNG itself is **full-colour** — gamut projection happens on the Pi listener side because it knows its own ink primaries.

---

## `inky/bin` — Pi listener (bin mode)

Newer Pi-listener builds can also consume the panel-native `.bin` format directly — same bytes the ESP32 firmware accepts. This topic is the entry point for that path. When the Pi listener supports it, you can enable this publish flow alongside or instead of `inky/update`.

**Direction**: companion → broker. Companion publishes; the bin-capable Pi listener subscribes.

**Retain**: `false`. The Pi is always on, so retain offers no benefit and the semantics stay aligned with `inky/update`.

**Payload** (JSON):

```json
{ "bin": "http://192.168.50.42:5555/renders/abc123def456.bin" }
```

| Field | Type | Notes |
| --- | --- | --- |
| `bin` | string | HTTP(S) URL to the panel-native `.bin` at `/renders/<digest>.bin`. Note: key is `bin`, not `url` — so the listener can route on payload shape if it's subscribed to both this and `inky/update`. |

Same .bin file as the ESP32 path consumes; the companion packs it exactly once and both consumers fetch it independently. See the `inky/esp32/update` section below for the file format details.

---

## `inky/status` — Pi listener heartbeat

**Direction**: ← subscribe. The Pi listener publishes here; the companion subscribes to surface the listener's state in the UI.

**Retain**: `true`. The broker hands the most recent value to any new subscriber on connect.

Payload shape is owned by the listener repo — see [`dmellok/inky-dash-listener`](https://github.com/dmellok/inky-dash-listener) for the canonical schema.

---

## `inky/esp32/update` — ESP32 client

Panel-native binary path for the battery-powered Waveshare firmware.

**Direction**: companion → broker. Companion publishes; [`dmellok/esp32-inky-dash-client`](https://github.com/dmellok/esp32-inky-dash-client) subscribes on wake.

**Retain**: `true`. The ESP32 spends most of its life asleep — retain means a freshly-woken client sees the latest frame on first subscribe.

**Payload** (JSON):

```json
{
  "url": "http://192.168.50.42:5555/renders/abc123def456.bin"
}
```

Just a URL pointing at the companion's `/renders/<digest>.bin`. The `.bin` is the **panel-native 4-bpp packed buffer**:

- **Layout**: `height` rows × `width / 2` bytes per row, single contiguous blob, scanline order.
- **Packing**: two pixels per byte. **High nibble = even column**, low nibble = odd column.
- **Size**: exactly `width × height / 2` bytes — the firmware rejects anything else.
- **Width** must be even.

The companion handles gamut projection + dither server-side (the firmware can't — it streams bytes straight to SPI). Dither method + saturation + contrast are configurable knobs under `/settings` — see [ESP32 client](ESP32-client).

---

## `inky/esp32/config` — ESP32 deep-sleep interval

Retained config payload that the firmware reads on every wake.

**Direction**: bidirectional. Companion publishes new values on save; companion also subscribes to read the current value back into the UI (the broker is the source of truth — companion doesn't persist it to disk).

**Retain**: `true`. Must be — the ESP32 is asleep when the companion publishes; it sees the message only when it wakes and subscribes.

**Payload** (JSON):

```json
{ "sleep_interval_s": 900 }
```

| Field | Type | Constraints |
| --- | --- | --- |
| `sleep_interval_s` | int | `30` ≤ N ≤ `604800` (30 s … 7 days). Firmware compile-time default is `900` (15 min). |

Bounds match `SLEEP_INTERVAL_MIN_S` / `SLEEP_INTERVAL_MAX_S` in the firmware's `include/app_config.h`. The companion silently ignores out-of-range payloads from the broker (defends against a stale value from an older firmware).

---

## `inky/esp32/status` — ESP32 heartbeat

**Direction**: ← subscribe. The firmware publishes on every wake; the companion subscribes to drive the header status indicator.

**Retain**: `true`. Companion sees the most-recent payload immediately on subscribe, even if the device is currently asleep.

**Payload** (JSON, from `src/heartbeat.c` in `dmellok/esp32-inky-dash-client`):

```json
{
  "battery_mv":  3920,
  "battery_pct": 78,
  "rssi":        -67,
  "ip":          "192.168.50.81"
}
```

| Field | Type | Notes |
| --- | --- | --- |
| `battery_mv` | int | Raw ADC reading in mV. `0` ⇒ ADC failed; treat as unknown, not flat. |
| `battery_pct` | int | `0`–`100`. Firmware-mapped from `battery_mv` against a LiPo curve. |
| `rssi` | int | dBm. Negative. `0` ⇒ no RSSI available (shouldn't happen — defensive). |
| `ip` | string | IPv4 of the firmware after Wi-Fi connect. |

The companion marks a device as **stale** when no heartbeat has arrived for `2 × sleep_interval_s` — the indicator turns amber and shows the age.

---

## Customising topic names

Every topic above defaults to a sensible string but is editable under `/settings`. Use that if you're:

- Running multiple ESP32 clients (topics need device-specific suffixes — current firmware is single-device, so this is a future hook).
- Avoiding name collisions on a shared broker.

Changing `inky/update`, `inky/status`, or `topic_status` will break the Pi listener unless you update it on that side too. Changing the ESP32 trio requires firmware changes too — they default to the firmware constants for a reason.

## Where to look next

- **[ESP32 client](ESP32-client)** — UI walkthrough for the ESP32 publish path
- **[Setup](Setup)** — full first-run guide
- [`docs/architecture.md`](https://github.com/dmellok/inky-dash/blob/main/docs/architecture.md) — how the pieces fit together
