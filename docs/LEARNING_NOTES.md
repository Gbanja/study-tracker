# Developer Learning Notes (LEARNING_NOTES.md)

The concepts used in this project, explained against what you already know (HTML/CSS/JS, PHP, Node.js, MySQL).

---

## [2026-12-02] 1. localStorage: a tiny database in the browser
### What is it?
A key-value store built into every browser. It saves strings that survive refreshes and restarts.
```js
localStorage.setItem('shipwright-log-v1', JSON.stringify(state)); // save
const state = JSON.parse(localStorage.getItem('shipwright-log-v1')); // load
```
### Compared to MySQL
Like a table with just two columns, `key` and `value`, on the user's own device. No SQL, no server, ~5 MB limit, and **each browser has its own copy**. That's why we need export/import.

## [2026-12-02] 2. State → render: one source of truth
Instead of changing the page piece by piece (`element.textContent = …` everywhere), the app keeps everything in one `state` object and **rebuilds** the screen from it after each change. If the screen is wrong, the bug is in `state` or in a `render*()` function, never somewhere random. React, Vue and Svelte are built on this same idea.

## [2026-12-02] 3. Event delegation
One listener on `document` handles every click:
```js
document.addEventListener('click', ev => {
  const t = ev.target.closest('button');
  if (t?.dataset.day) selectDay(t.dataset.day);
});
```
Buttons created later still work, because the click bubbles up to `document`. `data-*` attributes (`data-day`, `data-start`) carry what to do.

## [2026-12-02] 4. Escaping output (XSS defense)
Anything you type (a course name, a note) is put into HTML. If a course were named `<img src=x onerror=alert(1)>`, the browser would run it. `esc()` turns `<` into `&lt;` and so on, so text is always shown as text. Same idea as `htmlspecialchars()` in PHP. This connects to your ethical hacking course: this is exactly how stored XSS is prevented.

## [2026-12-02] 5. Dates without timezone bugs
`new Date('2026-12-02')` is read as UTC midnight and can show the previous day in some timezones. The app builds dates with `new Date(y, m-1, d)` (local time) and stores days as `YYYY-MM-DD` strings (`keyOf`, `parseKey`). Weeks start Monday: `(getDay()+6) % 7` gives days since Monday.

## [2026-12-02] 6. Snapshots vs live data
When you first touch a day, its plan is **copied** into the log (`ensureEntry`). Later plan changes don't rewrite old days, the same way an invoice keeps the price at the time of sale even if the product price changes.

## [2026-12-02] 7. Static hosting (GitHub Pages)
GitHub Pages serves files as-is: HTML, CSS, JS, images. It can't run PHP, Node or a database. Free accounts can only publish **public** repos. Anything needing a server (sign-in, shared data) needs another service. That's the v2 plan.

## [2026-12-02] 8. CSS custom properties (design tokens)
`--depth: #3E6E8E;` in `:root`, then `background: var(--depth)` everywhere. Change the color once and it updates the whole app. This is how design systems keep apps consistent.
