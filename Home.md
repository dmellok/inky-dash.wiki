# Inky Dash Wiki

Flask companion that composes dashboards in the browser, renders them through Playwright + Pillow, and pushes them to a Pimoroni Inky Impression e-ink panel over MQTT.

> **Note:** these pages were rewritten when v3 was archived. The v3 docs are gone — they referenced APIs and a layout system that no longer exist. The v3 source is archived at the [`v3-final`](https://github.com/dmellok/inky-dash/tree/v3-final) tag if you need it.

## Start here

- **[Writing a plugin](Writing-a-plugin)** — tutorial-style usage guide. Walks through the 30-second plugin, then layers on cell options, server-side fetch, settings, dynamic dropdowns, admin pages, theming, and testing.

## In the repo

- **[`README.md`](https://github.com/dmellok/inky-dash/blob/main/README.md)** — feature tour with screenshots
- **[`docs/v4-brief.md`](https://github.com/dmellok/inky-dash/blob/main/docs/v4-brief.md)** — architecture + milestone roadmap
- **[`docs/v4-plugins.md`](https://github.com/dmellok/inky-dash/blob/main/docs/v4-plugins.md)** — formal plugin contract spec
- **[`plugins/example_minimal/`](https://github.com/dmellok/inky-dash/tree/main/plugins/example_minimal)** — six-field manifest + 10-line client
- **[`plugins/example_full/`](https://github.com/dmellok/inky-dash/tree/main/plugins/example_full)** — every contract feature in one place

## Pi-side listener

The MQTT consumer that actually paints to the panel lives in a separate repo: [`dmellok/inky-dash-listener`](https://github.com/dmellok/inky-dash-listener). The wire format hasn't changed since v3 — the same listener works on both.
