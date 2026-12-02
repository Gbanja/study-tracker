# Project Map (PROJECT_MAP.md)

Where everything lives.

---

## 1. Root
- App (HTML + CSS + JS): `index.html`
- Project overview: [`README.md`](../README.md)
- Release history: [`CHANGELOG.md`](../CHANGELOG.md)
- Git ignore rules: `.gitignore`

## 2. Documentation (`docs/`)
- System architecture: [`ARCHITECTURE.md`](./ARCHITECTURE.md)
- Data model: [`DATA_MODEL.md`](./DATA_MODEL.md)
- Local setup and deploy: [`SETUP.md`](./SETUP.md)
- Developer guide (how to use and extend): [`DEVELOPER_GUIDE.md`](./DEVELOPER_GUIDE.md)
- Design system: [`DESIGN_SYSTEM.md`](./DESIGN_SYSTEM.md)
- Roadmap and milestones: [`ROADMAP.md`](./ROADMAP.md)
- Development log: [`DEV_LOG.md`](./DEV_LOG.md)
- Technical debt and trade-offs: [`TECHNICAL_DEBT.md`](./TECHNICAL_DEBT.md)
- Learning notes (concepts in this project): [`LEARNING_NOTES.md`](./LEARNING_NOTES.md)
- Learning path (skills tracker): [`LEARNING_PATH.md`](./LEARNING_PATH.md)
- **Developer Codebook** (interactive book of the whole codebase): [`codebook/index.html`](./codebook/index.html), live at https://gbanja.github.io/study-tracker/docs/codebook/

## 3. Inside `index.html`
| Section | What's there |
| :--- | :--- |
| `<head>` | Meta tags, Archivo font, `<style>` with design tokens and all CSS |
| Masthead | Title, study-week badge `#weekBadge` |
| Tabs | `nav.tabs` → `#tab-log`, `#tab-courses`, `#tab-settings` |
| Log tab | Calendar `#days`, legend, `#stats`, `#bars`, day panel `#dayPanel` |
| Courses tab | `#listActive`, `#listQueue`, `#listWish` + `#addForm`, `#listDone` |
| Plan & backup tab | Presets, `#weekForm`, trial, export/import, erase |
| `<script>` | Constants → date helpers → default data → storage → plan logic → renderers → actions → event listeners → first `renderAll()` |
