# Plugins

The companion ships ~30 plugins out of the box. Drop a folder into `plugins/` to add more — the loader picks them up at boot. See [[Building a plugin]] for the contract.

## Widgets

### Time + dates (local, no network)

| Plugin | Purpose |
| --- | --- |
| `clock` | Digital / analog / both, 12h / 24h, optional seconds + date. Server snapshot drives push, ticks live in editor preview |
| `countdown` | Days-until / since for a target date with `today+Nd` shorthand |
| `year_progress` | Day-of-year hero + 52-week ribbon + accent bar; optional radial doughnut variant |
| `world_clock` | N timezones in a strip with per-zone day/night track + "now" cursor |
| `sun_clock` | 24-hour polar dial with daylight / civil-twilight / night segments |
| `moon_calendar` | Full-month grid with the SVG moon phase rendered per day |
| `sticky` | Display-weight free-text card — quotes / goals / room labels |

### Astronomy + sky

| Plugin | Purpose |
| --- | --- |
| `sun_moon` | Sunrise / sunset / civil twilight / day length + moon phase tile (sunrise-sunset.org) |
| `nasa_apod` | NASA Astronomy Picture of the Day (falls back through prior days when today's is a video) |

### Weather + environment

| Plugin | Purpose |
| --- | --- |
| `weather` | open-meteo current + hourly Chart.js curve + daily bars (meteocons or phosphor icons) |
| `wind` | Compass rose with directional arrow + speed / gusts (open-meteo) |
| `tide` | 24-hour sea-level curve with high / low markers (open-meteo marine) |
| `air_quality` | Current AQI hero with severity-tinted scale + 24h chart + pollutant tiles (open-meteo) |
| `earthquakes` | Recent USGS quakes with severity-tinted magnitude bars |

### News + reading

| Plugin | Purpose |
| --- | --- |
| `news` | Generic RSS / Atom feed digest |
| `the_age` | The Age homepage scrape |
| `hn` | Hacker News top / new / best / ask / show — list view or horizontal score chart |
| `wikipedia` | Today's Featured Article with hero image + extract |
| `on_this_day` | Wikipedia "On this day" — selected / events / births / deaths / holidays |

### Image / display

| Plugin | Purpose |
| --- | --- |
| `xkcd` | Comic of the day |
| `gallery` | Random or sequential image rotation from a local folder (admin page manages galleries) |
| `unsplash` | Curated Unsplash photo |
| `webpage` | Render any URL through headless Chromium |

### Personal data + tools

| Plugin | Purpose |
| --- | --- |
| `calendar` | iCal feed (URL or file), agenda view |
| `todo` | Quick-entry list with age-based auto-prune (admin page) |
| `habits` | GitHub-style 26-week contribution grid for a single habit (admin page) |

### Markets

| Plugin | Purpose |
| --- | --- |
| `fx` | ECB FX rates with 30-day sparklines (frankfurter.dev — no key) |
| `crypto` | CoinGecko crypto prices with 7-day sparklines (no key) |

## Themes / fonts / admin

| Plugin | Kind | Purpose |
| --- | --- | --- |
| `themes_core` | theme | 19 light + dark themes covering classic + punchy palettes |
| `theme_builder` | admin | Palette editor with live widget-style preview, per-theme save |
| `fonts_core` | font | 38 bundled woff2 fonts in three families — modern / mid-century / thick-punchy — with a global weight picker filtered to the weights each font ships |

## API keys

Most plugins need none. The exceptions:

| Plugin | Env var | Source |
| --- | --- | --- |
| `nasa_apod` | `NASA_API_KEY` | [api.nasa.gov](https://api.nasa.gov) — DEMO_KEY works for low-volume use |
| `unsplash` | `UNSPLASH_ACCESS_KEY` | [unsplash.com/developers](https://unsplash.com/developers) |

`weather`, `wind`, `tide`, `air_quality`, `sun_moon`, `sun_clock` all use **open-meteo** which requires no key. `fx` uses `frankfurter.dev` and `crypto` uses CoinGecko's public tier — both unauth.

## Enabling / disabling

`/widgets` is a one-page UI for toggling every plugin. Disabled plugins are excluded from:

- Theme builder's theme list
- Dashboard editor's widget select
- Schedule's targetable pages list
- `/api/cell-data` rendering (cells with a disabled widget render a placeholder)

Disable state persists in `data/widget_settings.json`.
