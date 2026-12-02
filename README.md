# Shipwright Log: Study Tracker

**Plan your study days, log the work and keep the streak.**

Shipwright Log is a daily study tracker built around how people actually learn alongside a full-time job. Each evening it tells you exactly what to study and for how long. You tick off each block as you go, and the calendar fills up like a water level. It keeps your other courses in a visible queue, so you finish what you started before adding more.

It started as my personal tracker for my software engineering, IT support and security path. Over time it is meant to grow into an app anyone can sign into to plan their study and their days.

**Live app:** https://gbanja.github.io/study-tracker/

---

## Why I built it

I had 18 subjects on my daily study list and did about 4 of them. The blank lines turned into guilt, and the long sessions turned into headaches. This tracker is built on a few rules that fix that:

- **Only a few active courses at a time.** Everything else waits in a queue, so nothing is forgotten and nothing nags you.
- **Finish before you add.** When a course is finished, the next one in the queue moves up.
- **Recall beats rereading.** A weekly recall review is part of the plan: close the notes, write what you remember, then check the gaps.
- **Protect sleep and health.** Short-day mode for late evenings, a "how did you feel?" check, and a two-week trial to test whether the load is sustainable.

## Features

### Calendar
- A month view, starting on Monday, with a running week number (study week 103 = 30 Nov to 6 Dec 2026, editable)
- Each day fills from the bottom as minutes are logged
- A yellow flag marks a **kept day** (70% or more of the planned minutes)
- A red dot marks a **short day**
- Future days show the planned total

### Day view
- Tap any date to see its plan, grouped into **Morning**, **Evening** and **Any time**
- Tick off each block and log the actual minutes
- A **Full day / Short day** switch: on late evenings, heavy courses drop to their short-day minutes
- **Recharge** chips (Bible, Music, Art) that are tracked but don't count as study
- **How did you feel?** (Fresh, Okay, Tired, Headache) to spot overload early
- Daily notes, plus a Sunday recall-check prompt

### Progress
- Hours studied this month, days kept, current streak and best streak
- Hours per course, as bars

### Courses
- **Active:** on the daily plan, with minutes set for each weekday and an optional short-day limit
- **Up next:** an ordered queue. Reorder it, or start the next course with one tap.
- **Someday:** a wishlist of courses to take after the queue
- **Finished:** completed courses with their finish date

### Plan & backup
- Switch between the **daily** plan and the **alternating** plan (heavy courses on alternate days)
- A two-week trial banner to test the load
- Export or import a JSON backup, or copy and paste it as text, to move data between phone and laptop

## Default plan

| When | Course | Minutes |
|---|---|---|
| Mon–Fri morning | A+ (CompTIA) | 40 |
| Mon–Fri evening | JavaScript | 30 |
| | freeCodeCamp | 20 |
| | TCM Practical Help Desk | 50 (short day 30) |
| | Python, Dr. Angela | 50 (short day 30) |
| | AI Coder, Ed Donner | 40 |
| Saturday | Project · Ethical Hacking labs · AI Coder | 90 · 60 · 30 |
| Sunday | Weekly recall review · Project | 30 · 45 |

**Up next:** Shipwright Dev Academy, CCNA, Cloud Hacking, PHP, AI/LLM Pentesting (Martin Voelk), Antigravity, Mimo, French
**Someday:** DevOps

All of this can be edited in the app.

## Documentation

Full docs are in [`docs/`](docs/). Start with [`docs/PROJECT_MAP.md`](docs/PROJECT_MAP.md). The **Developer Codebook**, an interactive book of the whole codebase, is at [`docs/codebook/`](https://gbanja.github.io/study-tracker/docs/codebook/).

## Tech

- One self-contained `index.html` file: plain HTML, CSS and JavaScript, with no build step and no dependencies
- Data is stored in the browser's `localStorage` (key `shipwright-log-v1`). There's no server and no account, and the data never leaves your device.
- Hosted on GitHub Pages
- Mobile first, keyboard accessible, and respects reduced motion

> **Note:** browser storage is per device and per browser. Export a backup every week, and export on one device then import on the other to move your log.

## Run it locally

```bash
git clone https://github.com/Gbanja/study-tracker.git
cd study-tracker
# open index.html in a browser, or serve it:
python3 -m http.server 8000
```

## Roadmap

The long-term goal is a multi-user app for planning study and daily life.

**v1 (now):** personal tracker with browser storage
- [x] Calendar, day plans, streaks, course pipeline
- [x] Short days, alternating plan, trial, backups
- [x] Editable study week, docs suite, Developer Codebook

**v2: accounts and sync**
- [ ] Sign-in (email magic link or OAuth)
- [ ] Cloud database with per-user data and row-level security
- [ ] Sync between phone and laptop, and import of existing JSON backups
- [ ] Installable PWA with offline support

**v3: for everyone**
- [ ] Onboarding: pick your goals, available hours, and courses
- [ ] Plan templates (career paths, exam prep, daily routines beyond study)
- [ ] Reminders and weekly summary emails
- [ ] Spaced-repetition recall prompts tied to each course
- [ ] Insights: best study times, burnout warnings from "how did you feel" data
- [ ] Study groups and accountability partners

## Author

**Gbanjah Campbell**, IT Support Technician, aspiring software engineer and ethical hacker
Portfolio: https://gbanjah-digital-twin.vercel.app/
