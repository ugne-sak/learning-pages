---
name: publish-learning-page
description: Publish or republish a learning page to this repo's public GitHub Pages site by pulling the latest version of its claude.ai artifact. Use when the user says a page or artifact is ready to publish/republish (e.g. "republish auth"), or pastes an artifact link to add as a new page.
---

# Publish a learning page

Run from the repo root. The site is served by GitHub Pages from `main`:
`https://ugne-sak.github.io/learning-pages/`, and a page is at `…/pages/<slug>/`.
`CLAUDE.md` holds the conventions; this skill follows them.

## 1. Pull the latest artifact

Pages are drafted in Claude chats; the claude.ai **artifact is the master copy**. The repo holds the published copy.

- The user names the page loosely ("republish Agent runtime", "the auth page", "data lakes one") and doesn't know slugs. Match it against `title`, `session`, `slug` and `description` in `pages.json`, or match a pasted artifact link to `artifact_url`. If it's still ambiguous, list the pages by title and ask. Take the match's `artifact_url`.
- For a new page, the user pastes the artifact link. If they didn't give the chat's name, ask for it (Code sessions can't see chat titles), but don't block on it: publish with `session` empty and fill it in when they answer. Propose a slug (lowercase-kebab-case, short), showing it as the page's web address `…/pages/<slug>/`, and confirm it with the user.
- Read the artifact by URL with the Artifact tool (`action: "read"`). It saves the full HTML to a local file and says where.
- Copy it to `pages/<slug>/index.html`. claude.ai often wraps the page in an extra outer document: a first line `<!doctype html><html><head>…<body>` before the page's own `<!doctype html>`, and a trailing `</body></html>` after the page's own `</html>`. Keep only the page itself, from its own `<!doctype html>` through its own `</html>`. Check the result's first and last lines.
- On a republish, run `git diff --stat pages/<slug>/` and tell the user roughly what changed. If the repo copy has edits that aren't in the artifact, ask before overwriting them.

## 2. Check that the page is self-contained

It's going on a public site. For a new page, read the whole file. For a republish, read the full diff (the rest was checked when it was first published). Check:
- No claude.ai runtime: no `window.claude`, no artifact capabilities, not built from an artifact type. If it relies on one, stop and tell the user what won't work on GitHub Pages.
- No absolute or `/`-rooted links to local files. Assets are inline or under `pages/<slug>/` or `assets/`, linked relatively.
- It has a `<title>` and `<meta name="viewport">`.

Fix small issues. Ask before making larger changes.

## 3. Update the manifest and README

- In `pages.json`, add or update the entry (a new page goes at the end; the array order is the order on the site): `slug`, `title` (just the topic name, 1–4 words, e.g. "Data systems"), `description` (one short sentence, under ~60 characters, saying what the page is about), `updated` (today, YYYY-MM-DD), `artifact_url` (required), `session` (the chat's name, `page - <Topic>`).
- In `README.md`, rebuild the list between `<!-- pages:start -->` and `<!-- pages:end -->` from `pages.json`, one line per page:
  `- [Title](https://ugne-sak.github.io/learning-pages/pages/<slug>/): description`
- In `SETUP.md`, add the page to the table in step 5 if it's new, with "Published" ticked.

## 4. Commit and push

```bash
git add pages/<slug>/ pages.json README.md SETUP.md
git commit -m "Publish <slug>"     # or "Update <slug>"
git push
```
- Stage only these paths. **Never** `git add -A` or `git add .`.
- No Claude/AI attribution or Co-Authored-By lines in the commit message.
- If the push is rejected because the remote moved ahead, run `git pull --rebase` and push again. If there's a conflict, stop and tell the user.

## 5. Report

Give the user the live page URL and mention that GitHub Pages takes about a minute to update.
