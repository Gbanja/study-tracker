# Engineering Development Log (DEV_LOG.md)

A factual, chronological record of every session.

---

## [2026-12-02] Session 1: v1 build and launch
**Worked on:**
- Reworked the study plan: 18 subjects → active set + queue + someday. Daily plan: A+ 40 (morning), JavaScript 30, freeCodeCamp 20, TCM 50, Python 50, AI Coder 40; weekends Project, Ethical Hacking, AI Coder, recall review.
- Chose browser storage over Supabase (free-project limit; wanted to start same day) and over Docker (GitHub Pages can't run containers).
- Built `index.html`: calendar with tide fill, day panel, short-day mode, streaks, course pipeline, presets, trial banner, export/import.
- Added Shipwright Dev Academy to the top of Up next and DevOps to Someday.
- Created the repo, pushed, made it public, enabled GitHub Pages.

**Files changed:** `index.html`, `README.md`, `.gitignore`

**Bugs fixed during build:**
- `form.name` returned the form's name attribute, not the input → switched to `form.elements['name']`.
- Day numbers overlapped planned-time labels on phones → hide labels under 560px.
- Wave edge showed on empty days → only render the tide when there's progress.
- Empty toast pill visible at the bottom → `visibility: hidden` until shown.

## [2026-12-02] Session 2: Study week and documentation
**Worked on:**
- Study week was hard-coded to 102 (an example). Now defaults to **103** for 30 Nov–6 Dec 2026 and is editable in **Plan & backup → Study week** (`settings.weekAnchor`). Old saves get the default automatically.
- Added the `docs/` suite and the Developer Codebook.

**Files changed:** `index.html`, `README.md`, `CHANGELOG.md`, `docs/*`
