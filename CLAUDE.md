# learning-pages: conventions

A public GitHub Pages site of self-contained learning pages.
Live site: https://ugne-sak.github.io/learning-pages/

## Layout

- `pages/<slug>/index.html` is the **published copy** of each page. Slugs are lowercase-kebab-case.
- `pages.json` is the manifest. The landing page `index.html` reads it, and the README's page list mirrors it. **Its order is the order on the site**: keep it as the user set it, and add new pages at the end unless they say otherwise.
- `assets/` is for shared files (style.css, favicon) once there are any.
- `SETUP.md` is the setup checklist. Keep its checkboxes current.

## Workflow

- Each page is drafted and refined in its own **Claude chat** (Chat tab / claude.ai, in the "learning pages" Project, named `page - <Topic>`). While it's being worked on, the claude.ai **artifact is the master copy**. Those chats can't touch this repo.
- **Publishing is pull-based:** when the user says a page is ready, a Code session in this folder reads the artifact by its URL (`artifact_url` in `pages.json`), checks it, saves it to `pages/<slug>/index.html`, commits and pushes to `main`. Use the `publish-learning-page` skill (`.claude/skills/publish-learning-page/SKILL.md`).
- Don't edit a published page here unless the user asks: the next publish overwrites it from the artifact. A fix made here must also be made in the artifact's chat.
- **Taking a page off the site:** always confirm first ("Remove <Title> from the site? It will stop working at its address."). "Depublish" and "republish" are easy to mix up; when in doubt, the user means republish.
- Commit only the page's own folder plus `pages.json` / `README.md` / `SETUP.md`. Never `git add -A`.
- Never add Claude/AI attribution to commits.

## Page rules

- Self-contained: inline CSS/JS, or only files in this repo. No claude.ai runtime (`window.claude`, artifact capabilities, artifact types). Those only work on claude.ai.
- Relative links only, so the pages work under `/learning-pages/`.
- Needs a `<title>` and `<meta name="viewport">`.

## pages.json entry

```json
{
  "slug": "authn-authz",
  "title": "Authentication and authorization",
  "description": "How apps check who you are and what you may do.",
  "updated": "2026-11-29",
  "artifact_url": "https://claude.ai/artifact/…",
  "session": "page - Authentication and authorization"
}
```

`artifact_url` is required: it's where every republish reads from.

## Artifact quirks

- claude.ai may wrap the page in an extra outer document: a first line `<!doctype html><html><head>…<body>` before the real `<!doctype html>`, and a trailing `</body></html>`. Strip both so the file starts at the page's own `<!doctype html>`.
