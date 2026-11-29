# learning-pages: conventions

A public GitHub Pages site of self-contained learning pages.
Live site: https://ugne-sak.github.io/learning-pages/

## Layout

- `pages/<slug>/index.html` is the **master copy** of each page. Slugs are lowercase-kebab-case.
- `pages.json` is the manifest. The landing page `index.html` reads it, and the README's page list mirrors it.
- `assets/` is for shared files (style.css, favicon) once there are any.
- `SETUP.md` is the setup checklist. Keep its checkboxes current.

## Workflow

- Each page has its own Claude session, where it is drafted and refined. That session edits `pages/<slug>/index.html` directly, and may republish the page's private claude.ai artifact from that same file as a preview.
- **Publishing means commit + push to `main`.** Do it only when the user says a page is ready. Use the `publish-learning-page` skill.
- Commit only the page's own folder plus `pages.json` / `README.md`. Never `git add -A`: other sessions may have uncommitted drafts in this working tree.
- Never add Claude/AI attribution to commits.

## Page rules

- Self-contained: inline CSS/JS, or only files in this repo. No claude.ai runtime (`window.claude`, artifact capabilities, artifact types). Those only work on claude.ai.
- Relative links only, so the pages work under `/learning-pages/`.
- Needs a `<title>` and `<meta name="viewport">`.

## pages.json entry

```json
{
  "slug": "authn-authz",
  "title": "Authentication & authorization",
  "description": "One sentence on what the page explains.",
  "updated": "2026-11-29",
  "artifact_url": "https://claude.ai/artifact/…",
  "session": "Name of the Claude session that owns this page"
}
```
