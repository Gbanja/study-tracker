# Developer Guide (DEVELOPER_GUIDE.md)

The owner's manual for running, changing and extending Shipwright Log.

---

## 1. Daily use (as the user)
| I want to… | Do this |
| :--- | :--- |
| Log a study block | **Log** tab → tap the date → tick the block. Type minutes if different from the plan |
| Have a late night | Switch the day to **Short day** (TCM and Python drop to 30) |
| Record Bible, music or art | Tap the **Recharge** chips |
| Flag a headache | **How did you feel?** → Headache. Patterns show up over the trial |
| Sunday review | Open Sunday, write what you remember in **Notes**, then check your gaps |
| Finish a course | **Courses** → Edit → **Mark finished**, then **Start now** on the top of Up next |
| Add a future course | **Courses** → Someday form → Add course |
| Change the study week | **Plan & backup → Study week** → type the number → Save week |
| Switch to alternating | **Plan & backup → Use the alternating plan** |
| Move to another device | **Export backup file** (or Copy backup as text) → on the other device, **Import** |

## 2. Where to change things in code
| Change | Where in `index.html` |
| :--- | :--- |
| Starting courses and minutes | `defaultCourses()` (only affects new or erased data) |
| Default study week | `DEFAULT_ANCHOR` |
| "Kept day" threshold (70%) | `const KEPT = 0.7` |
| Slot names | `SLOTS` |
| Daily vs alternating presets | `applyPreset(kind)` |
| Colors and fonts | `:root` CSS variables at the top of `<style>` |
| Trial length (14 days) | `renderHeader()` |

## 3. How to add a feature (pattern)
1. **Data:** add the field to `state` (and to `load()` defaults so old saves still work). Update `DATA_MODEL.md`.
2. **Render:** show it in the right `render*()` function. Escape user text with `esc()`.
3. **Action:** add a `data-*` attribute to the button and a branch in the click/change/submit listener.
4. **Save:** change `state`, call `save()`, then re-render.
5. **Test:** check phone width (390px) and desktop, and the Console for errors.
6. **Log it:** add a `DEV_LOG.md` entry and a `CHANGELOG.md` line.

Example: the editable study week added `settings.weekAnchor`, a default in `load()`, a `#weekForm` in Plan & backup, `renderWeekForm()`, and a `weekForm` branch in the submit listener.

## 4. Safety rules for this codebase
- Never put user text into HTML without `esc()`.
- Never rename the storage key `shipwright-log-v1` without a migration, or everyone's log will look empty.
- Keep `plan` arrays indexed by `getDay()` (0 = Sunday).
- Don't edit the DOM directly in an action; change `state` and re-render.

## 5. Debugging
- **Blank page or nothing works:** DevTools Console; one JS error stops the script.
- **Data looks wrong:** Application → Local Storage → `shipwright-log-v1`. Copy it out before experimenting.
- **Phone shows the old version:** pull to refresh; GitHub Pages can cache for a few minutes.
