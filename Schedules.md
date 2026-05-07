# Schedules

Schedules push a dashboard to the panel automatically.

## Two kinds

- **Interval** — fires every N minutes within a `start_time` / `end_time` window, optionally restricted to specific weekdays. Use this for "show the morning brief every 30 min between 06:30 and 09:00 on weekdays".
- **One-shot** — fires once per day at `HH:MM`, optionally restricted to weekdays. Use this for "show the comic at 12:30 every day".

Both stored in `data/schedules.json` (gitignored).

## Priority — top of stack wins

The order of schedules in the list is their priority. When multiple schedules are due in the same scheduler tick (default 10 s tick interval), only the **topmost** schedule fires. Lower-priority schedules defer to the next tick.

This avoids the panel painting twice in two seconds when two schedules happen to land in the same window.

Drag rows on `/schedules` to set priority. Drop reorders persist to `POST /api/schedules/reorder`.

## Day-of-week mask

`days_of_week` is an array of integers (Monday=0, Sunday=6). Empty array = every day. Common patterns:

- Weekdays: `[0, 1, 2, 3, 4]`
- Weekend: `[5, 6]`
- Specific day: `[2]` (Wednesdays only)

## Each schedule has

| Field | Notes |
| --- | --- |
| `id` | Slug; generated from the name if you don't provide one |
| `name` | Human-friendly label |
| `kind` | `"interval"` or `"one_shot"` |
| `target` | `{type: "page", page_id: "<id>"}` |
| `enabled` | Defaults to `true`; use `false` to keep a schedule definition without firing |
| `color` | Hex string used for the timeline bar / list indicator stripe |
| `every_minutes` | Interval kind only |
| `start_time` / `end_time` | Interval kind only — `HH:MM` |
| `at` | One-shot kind only — `HH:MM` |
| `last_fired_at` / `last_result` / `last_error` | Server-managed |

## Daily timeline

The `/schedules` page renders a 24-hour ribbon at the top with each enabled schedule as a row. Interval schedules show their active window as a tinted pill; one-shots show as a small accent capsule at the fire time. The bar tints come from each schedule's `color` field at 60% accent / 85% border.

## Manual fire

The Send page's **Dash** tab is the manual equivalent — pick a saved dashboard and push it now. Manual pushes don't update the schedule's `last_fired_at`.

## Lockout

Pushes are gated by `REFRESH_LOCKOUT_SECONDS` (default 30s) so the panel hardware isn't asked to refresh too often. If a schedule fires during a lockout window the push manager raises `PushBusy` and the scheduler defers — the slot is silently skipped.
