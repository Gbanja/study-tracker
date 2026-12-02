# Data Model (DATA_MODEL.md)

All data lives in one JSON object, `state`, saved in `localStorage` under the key **`shipwright-log-v1`**. Export/import uses the same shape.

```mermaid
erDiagram
    STATE ||--o{ COURSE : "courses[]"
    STATE ||--o{ DAY_ENTRY : "logs{date}"
    STATE ||--|| SETTINGS : "settings"
    DAY_ENTRY ||--o{ BLOCK : "blocks[]"
    COURSE ||--o{ BLOCK : "cid (snapshot)"
```

## 1. `state`
```json
{
  "version": 1,
  "courses": [ /* Course */ ],
  "logs": { "2026-12-02": { /* DayEntry */ } },
  "settings": { /* Settings */ }
}
```

## 2. Course
| Field | Type | Meaning |
| :--- | :--- | :--- |
| `id` | string | Stable id (`aplus`, `js`, `tcm`… for the starting courses; random for new ones) |
| `name` | string | Shown everywhere |
| `note` | string | Link or note (queue and someday lists) |
| `status` | `active` \| `queue` \| `wish` \| `done` | Which list it's in. `wish` is shown as **Someday**, `queue` as **Up next** |
| `slot` | `morning` \| `evening` \| `day` | Group in the day view (`day` = Any time) |
| `plan` | number[7] | Minutes per weekday, **index = `Date.getDay()`**: 0 Sun, 1 Mon … 6 Sat |
| `short` | number \| null | Minutes on a short day (null = same as normal) |
| `order` | number | Position inside its list |
| `finishedOn` | `YYYY-MM-DD` | Set when marked finished |

## 3. DayEntry (`logs["YYYY-MM-DD"]`)
| Field | Type | Meaning |
| :--- | :--- | :--- |
| `short` | boolean | Short day mode for this date |
| `blocks` | Block[] | Snapshot of the plan for that day |
| `recharge` | string[] | Any of `Bible`, `Music`, `Art` |
| `feel` | `fresh` \| `okay` \| `tired` \| `headache` \| null | How you felt |
| `note` | string | Free notes; on Sundays, the recall check |

A day only gets an entry once you interact with it (`ensureEntry`). Until then it's **virtual**: built from the current plan by `viewEntry`.

## 4. Block
| Field | Type | Meaning |
| :--- | :--- | :--- |
| `cid` | string | Course id |
| `name`, `slot` | string | Copied from the course when the day was created |
| `planned` | number | Planned minutes (already reduced on short days) |
| `actual` | number \| null | Minutes you typed; null means "same as planned" |
| `done` | boolean | Ticked |

## 5. Settings
| Field | Type | Meaning |
| :--- | :--- | :--- |
| `trialStart` | `YYYY-MM-DD` | Start of the two-week load trial |
| `lastExport` | ms timestamp \| null | Last backup, for the reminder |
| `weekAnchor` | `{ monday: 'YYYY-MM-DD', week: number }` | A known Monday and its study-week number. Default `{ monday: '2026-11-30', week: 103 }`. Any date's week = `week + whole weeks since monday` |

## 6. Derived values (never stored)
- **Day stats** (`dayStats`): planned = sum of `planned`; done = sum of `actual ?? planned` for ticked blocks; ratio = done ÷ planned (max 1); **kept** when ratio ≥ 0.7.
- **Current streak:** consecutive kept days back from today (today counts only once it's kept). Days with nothing planned are skipped, not breaks.
- **Best streak:** longest kept run since the first logged day.
- **Monthly hours per course:** summed from ticked blocks in logged days.

## 7. Versioning
`version: 1`. If the shape changes, bump it and add a migration step in `load()` (see the existing `weekAnchor` default as an example of adding a field safely).
