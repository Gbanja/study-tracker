# Technical Debt & Decisions Registry (TECHNICAL_DEBT.md)

Intentional shortcuts and known limits, so they're never forgotten.

---

| Item ID | Description | Severity | Introduced | Target | Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DEBT-001** | Data lives only in one browser's localStorage; no sync between phone and laptop | MEDIUM | v1 | Phase 2 | Free, private, no sign-in, same-day launch. Export/import is the workaround |
| **DEBT-002** | No automatic backup; clearing browser data or losing the phone loses the log | MEDIUM | v1 | Phase 1.5 (reminder) / Phase 2 (cloud) | Backup reminder text exists; a Sunday prompt is planned |
| **DEBT-003** | Importing replaces everything instead of merging two devices' logs | LOW | v1 | Phase 2 | Merge needs conflict rules; sync makes it unnecessary |
| **DEBT-004** | Whole app is one 800+ line `index.html` | LOW | v1 | Phase 2 | Easy to read and deploy now; split into modules (or move to a framework) when adding a backend |
| **DEBT-005** | Each render rebuilds whole sections with `innerHTML` | LOW | v1 | Only if slow | Tiny data size makes this instant; a framework or diffing would be needed at scale |
| **DEBT-006** | Skipped past days with no entry are shown with *today's* plan, not the plan that applied then | LOW | v1 | Phase 2 | Snapshots are only taken when a day is touched; a nightly snapshot needs a server or a "fill gaps" step on load |
| **DEBT-007** | Renaming a course doesn't rename it in already-logged days (blocks store a copy of the name) | LOW | v1 | Phase 1.5 | Keeps history accurate to what you saw; per-course hours group by name |
| **DEBT-008** | Presets (`applyPreset`) only know the starting course ids (`aplus`, `tcm`, `py`, `aic`) | LOW | v1 | Phase 1.5 | Fine for the current plan; a general "alternate with" setting per course would replace it |
| **DEBT-009** | Font loads from Google Fonts; offline first load falls back to system fonts | LOW | v1 | Phase 1.5 (PWA) | Self-host the font when adding a service worker |
| **DEBT-010** | No automated tests; checked manually with a headless browser | LOW | v1 | Phase 2 | Add Playwright tests for the core loop when the backend arrives |
