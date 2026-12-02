# System Architecture (ARCHITECTURE.md)

## 1. High-level overview

Shipwright Log is a **static, single-page web app**. There's no server, no build step and no database server. The whole app is one file, `index.html`, which holds the HTML, CSS and JavaScript. GitHub Pages serves it, and all data is saved in the visitor's own browser (`localStorage`).

```mermaid
flowchart LR
    subgraph GitHub["GitHub (Gbanja/study-tracker)"]
        Repo["main branch: index.html, README, docs/"]
        Pages["GitHub Pages: gbanja.github.io/study-tracker"]
    end
    subgraph Device["Your phone or laptop browser"]
        UI["index.html: UI + logic"]
        LS[("localStorage: key shipwright-log-v1")]
        File["Backup file (.json)"]
    end
    Repo -->|push| Pages -->|HTTPS download once| UI
    UI <-->|load() / save()| LS
    UI -->|Export| File -->|Import on another device| UI
```

## 2. Inside index.html

| Layer | What it does | Key names |
| :--- | :--- | :--- |
| **Markup** | Masthead, tabs (Log, Courses, Plan & backup), empty containers the script fills in | `#days`, `#dayPanel`, `#stats`, `#listActive`… |
| **Styles** | Design tokens in `:root`, then the calendar, day panel, courses and toast | `--paper`, `--ink`, `--depth`, `--signal`, `--buoy` |
| **Date helpers** | Turn dates into `YYYY-MM-DD` keys, find Mondays, work out the study week | `keyOf`, `parseKey`, `mondayOf`, `weekNo` |
| **Data** | Default courses, load/save to localStorage | `defaultCourses`, `defaultState`, `load`, `save` |
| **Plan logic** | Builds a day's blocks from active courses, scores days, counts streaks | `templateBlocks`, `viewEntry`, `ensureEntry`, `dayStats`, `currentStreak`, `bestStreak` |
| **Rendering** | Rebuilds each section's HTML from `state` | `renderHeader`, `renderCalendar`, `renderStats`, `renderDay`, `renderCourses`, `renderAll` |
| **Actions** | Change `state`, save, re-render | `setDayMode`, `applyPreset`, `reorder`, `setStatus`, `exportData`, `importText` |
| **Events** | One listener each for click, change, input and submit on `document` (event delegation) | `data-*` attributes route each click |

## 3. The core loop

Every interaction follows the same three steps:

1. **Event:** a click or form submit is caught by the single document listener and routed by its `data-*` attribute.
2. **Update state:** the matching action changes the in-memory `state` object, then calls `save()`.
3. **Re-render:** the affected `render*()` functions rebuild their HTML from `state`.

The screen is always a reflection of `state`. Nothing is edited in the DOM by hand. React and other UI libraries use the same idea, done here without a framework.

## 4. Key design decisions

| Decision | Why | Trade-off |
| :--- | :--- | :--- |
| One HTML file, no framework | Starts instantly, nothing to install, easy to read end to end | The file grows; it would be split into modules for v2 |
| `localStorage` instead of a database | Free, works offline, private, no sign-in | Data is per browser; moving devices needs export/import (see TECHNICAL_DEBT) |
| **Plan snapshot per day** | Once you interact with a day, its blocks are saved, so later plan changes don't rewrite history | Logged days keep old course names if you rename a course |
| Untouched days are *virtual* | Days you never opened aren't stored; they're built on the fly from the current plan | Past days you skipped show today's plan, not the plan at the time |
| Event delegation | One listener handles every button, even ones rendered later | Each handler checks `data-*` attributes in order |
| Escaping all user text (`esc`) | Course names and notes are inserted as HTML; escaping blocks XSS | Must remember to use `esc()` for any new user text |

## 5. Future architecture (v2)

See [ROADMAP.md](./ROADMAP.md). The plan is to keep the same UI but replace `load()`/`save()` with calls to a backend (for example, Supabase Postgres with row-level security, or a Node/Express API), add sign-in, and keep localStorage as an offline cache.
