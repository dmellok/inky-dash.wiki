# Inky Dash Wiki

Flask companion that composes dashboards in the browser, renders them through Playwright + Pillow, and pushes them to a Pimoroni Inky Impression e-ink panel over MQTT.

> **Note:** these pages were rewritten when v3 was archived. The v3 docs are gone — they referenced APIs and a layout system that no longer exist. The v3 source is archived at the [`v3-final`](https://github.com/dmellok/inky-dash/tree/v3-final) tag if you need it.

## Start here

- **[Setup](Setup)** — first-run walkthrough: install, password, broker, panel, base URL, publish targets, first push.
- **[Writing a plugin](Writing-a-plugin)** — tutorial-style usage guide. Walks through the 30-second plugin, then layers on cell options, server-side fetch, settings, dynamic dropdowns, admin pages, theming, and testing.
- **[MQTT contract](MQTT-contract)** — formal wire-format spec for all five topics (publish + subscribe, both wire formats).
- **[ESP32 client](ESP32-client)** — operator walkthrough for the battery-powered Waveshare path: publish toggle, quantiser knobs, status indicator, deep-sleep interval.

## In the repo

- **[`README.md`](https://github.com/dmellok/inky-dash/blob/main/README.md)** — feature tour with screenshots
- **[`docs/architecture.md`](https://github.com/dmellok/inky-dash/blob/main/docs/architecture.md)** — how the pieces fit (Flask + Lit + Playwright + MQTT)
- **[`schema/plugin.schema.json`](https://github.com/dmellok/inky-dash/blob/main/schema/plugin.schema.json)** — formal plugin manifest schema
- **[`plugins/example_minimal/`](https://github.com/dmellok/inky-dash/tree/main/plugins/example_minimal)** — six-field manifest + 10-line client
- **[`plugins/example_full/`](https://github.com/dmellok/inky-dash/tree/main/plugins/example_full)** — every contract feature in one place

## Pi-side listener

The MQTT consumer that actually paints to the panel lives in a separate repo: [`dmellok/inky-dash-listener`](https://github.com/dmellok/inky-dash-listener). The wire format hasn't changed since v3 — the same listener works on both. Contract details: [MQTT contract → `inky/update`](MQTT-contract#inkyupdate--pi-listener).

## ESP32 client

A separate firmware for battery-powered Waveshare Spectra-6 panels lives at [`dmellok/esp32-inky-dash-client`](https://github.com/dmellok/esp32-inky-dash-client). The companion publishes a panel-native `.bin` URL (4 bpp packed, retained) that the firmware streams straight to SPI on each wake — different wire format from the Pi listener, but both publish flows can run alongside each other. Toggle either path under `/settings`. Setup walkthrough: [ESP32 client](ESP32-client).
