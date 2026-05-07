# Inky Dash

A Flask companion for [Pimoroni Inky Impression](https://shop.pimoroni.com/products/inky-impression-7-3) e-ink panels. Compose dashboards in the browser, render them to PNG via headless Chromium, and push to your panel over MQTT.

## Getting started

- **[[Installation]]** — clone, virtualenv, dependencies, the `.env` file
- **[[Quickstart]]** — first dashboard in five minutes
- **[[Configuration]]** — every env var explained, panel auto-detect, MQTT topics
- **[[Panel listener]]** — running the listener on the Raspberry Pi attached to your panel

## Using the app

- **[[Dashboards]]** — composing pages with cell layouts, per-cell themes, the editor
- **[[Schedules]]** — interval + one-shot schedules, priority drag-to-reorder
- **[[Send page]]** — pushing files, URLs, webpages, saved dashboards
- **[[Themes and fonts]]** — palette structure, the theme builder, the font weight picker

## Reference

- **[[Plugins]]** — every bundled widget, theme, font and admin plugin
- **[[Building a plugin]]** — the plugin contract: `plugin.json`, `server.py`, `client.{js,css}`
- **[[Architecture]]** — request flow, render pipeline, where state lives

---

The repo lives at [dmellok/inky-dash](https://github.com/dmellok/inky-dash). Issues + discussions live there too.
