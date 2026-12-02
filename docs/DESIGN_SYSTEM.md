# Design System (DESIGN_SYSTEM.md)

**Theme: a ship's log on chart paper.** The calendar is the logbook, and each day fills like water as you study. That ties to the Shipwright name.

## 1. Color tokens (`:root`)
| Token | Hex | Use |
| :--- | :--- | :--- |
| `--paper` | `#EAF0EC` | Page background (chart paper) |
| `--paper-2` | `#F5F8F6` | Panels |
| `--ink` | `#1D2A44` | Text, primary buttons, today outline |
| `--ink-2` | `#4B5A73` | Secondary text |
| `--depth` | `#3E6E8E` | Water fill, progress, checked boxes |
| `--depth-soft` | `#B7CFDC` | Empty progress tracks |
| `--signal` | `#F2B33D` | Kept-day flag, focus ring, trial banner |
| `--buoy` | `#C8423B` | Short day, headache, destructive actions |
| `--rule` | `#BFCDC6` | Borders, grid lines |

## 2. Type
- One family: **Archivo** (Google Fonts), using its width axis instead of a second font.
  - Title: `font-stretch: 125%`, weight 800 (wide, like a ship's nameplate)
  - Week number and stats: `font-stretch: 62–75%`, tabular numbers (condensed, like logbook figures)
  - Body: 100%, 16px, line-height 1.5
- Sentence case everywhere; no all-caps labels.

## 3. Shapes and spacing
- Radius: 6px (cells, inputs), 12px (panels), pill (buttons, chips, tabs)
- Page padding 16px; panel padding 16px; gaps 6–18px
- Grid background: 48px chart lines under an 82% paper wash

## 4. Signature element
The **tide fill**: each calendar day fills from the bottom with `--depth`, with a scalloped wave edge, up to the share of planned minutes done. It's the one bold visual; everything else stays quiet.

## 5. Accessibility
- Visible focus ring (`--signal`, 3px)
- Calendar days are buttons with full `aria-label`s ("Wednesday 2 December. 90 of 230 minutes done…")
- Toasts use `role="status"`; tabs use `role="tab"` and `aria-selected`
- `prefers-reduced-motion` turns off transitions
- Works from 320px wide up
