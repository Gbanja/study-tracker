# Changelog

All notable changes to this project are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/); versions follow [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-02
### Added
- **Editable study week:** Plan & backup → Study week. Stored as `settings.weekAnchor`.
- `docs/` suite: architecture, data model, setup, developer guide, design system, roadmap, dev log, technical debt, learning notes, learning path, project map.
- **Developer Codebook** at `docs/codebook/`.

### Fixed
- Study week showed 102 (an example number); now defaults to **103** for 30 Nov–6 Dec 2026.

## [1.0.0] - 2026-12-02
### Added
- Month calendar with tide fill, kept-day flags (70%+) and short-day markers.
- Day plan with morning/evening/any-time blocks, ticks and minutes.
- Full/short day mode (TCM and Python drop to 30 min).
- Recharge chips, "how did you feel" check, notes and Sunday recall prompt.
- Streaks, monthly hours and hours per course.
- Courses: Active, Up next, Someday, Finished, with reorder, start, edit and finish.
- Daily/alternating plan presets and a two-week trial banner.
- Export/import backups (file or text).
