# Roadmap (ROADMAP.md)

## Vision
Start as Gbanjah's personal study tracker; grow into an app anyone can sign into to plan study and daily life, built around sustainable habits (few active goals, finish before adding, recall over rereading, protect sleep).

---

## Phase 1: Personal tracker (v1) ✅ *Dec 2026*
- [x] Month calendar with tide fill, kept-day flags, short-day dots
- [x] Day plan: morning/evening/any time blocks, tick + minutes
- [x] Full/short day mode
- [x] Recharge chips, "how did you feel", notes, Sunday recall prompt
- [x] Streaks, monthly hours, hours per course
- [x] Courses: Active, Up next, Someday, Finished; reorder, start, edit, finish
- [x] Daily/alternating presets, two-week trial
- [x] Export/import backups
- [x] Editable study week (starts at 103)
- [x] Docs folder + Developer Codebook

## Phase 1.5: Polish (next)
- [ ] Installable PWA (manifest + service worker, works offline, home-screen icon)
- [ ] Weekly summary view (week 103, 104…): hours, kept days, feelings
- [ ] Course progress (% complete, lessons done, target finish date)
- [ ] Backup reminder on Sundays
- [ ] Dark mode

## Phase 2: Accounts and sync (v2)
- [ ] Sign-in (email magic link)
- [ ] Cloud database (Supabase Postgres or Node/Express + Postgres) with row-level security
- [ ] Sync phone ↔ laptop; import existing JSON backups on first sign-in
- [ ] Keep localStorage as an offline cache

## Phase 3: For everyone (v3)
- [ ] Onboarding: goals, available hours, courses → generated plan
- [ ] Templates: career paths, exam prep, daily routines beyond study
- [ ] Reminders and weekly email summaries
- [ ] Spaced-repetition recall prompts per course
- [ ] Insights: best study times, burnout warnings from feelings data
- [ ] Study groups / accountability partners
- [ ] Pricing model (free personal tier; paid teams/schools)
