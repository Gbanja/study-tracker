# Local Setup Guide (SETUP.md)

## 1. Prerequisites
- A modern browser (Chrome, Edge, Firefox, Safari)
- **Git** (`git --version`)
- Optional: **Python 3** or **Node.js** to run a local web server

No `npm install`, no `.env`, no database.

## 2. Get the code
```bash
git clone https://github.com/Gbanja/study-tracker.git
cd study-tracker
```

## 3. Run it
**Quickest:** double-click `index.html` to open it in your browser.

**Recommended** (closer to how GitHub Pages serves it):
```bash
python3 -m http.server 8000
# or
npx serve .
```
Then open http://localhost:8000

> Data saved on `localhost` is separate from data on `gbanja.github.io`. Browsers keep localStorage per address, so testing locally won't touch your real log.

## 4. Edit
1. Open `index.html` in VS Code.
2. Change HTML, CSS (in `<style>`) or JavaScript (in `<script>`).
3. Save and refresh the browser.
4. Open DevTools (F12) → **Console** to see errors, and **Application → Local Storage** to inspect your data.

## 5. Deploy
```bash
git add -A
git commit -m "Describe the change"
git push
```
GitHub Pages republishes automatically in 1–2 minutes. On your phone, pull down to refresh.

**One-time Pages settings:** repo must be **public** (free plan). Settings → Pages → Deploy from a branch → `main` / `(root)`.

## 6. Reset test data
In the app: **Plan & backup → Erase everything**. Or in DevTools console:
```js
localStorage.removeItem('shipwright-log-v1'); location.reload();
```
