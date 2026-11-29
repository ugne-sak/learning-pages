# Learning pages

Explainer pages on topics I've studied, each a single self-contained HTML page.

**Live site:** https://ugne-sak.github.io/learning-pages/

## Pages

<!-- pages:start -->
- [What is an agent runtime?](https://ugne-sak.github.io/learning-pages/pages/agent-runtime/): From a plain agent loop to an agent runtime: where the loop breaks in real use, and what sessions, workers, sandboxes and events add around it.
- [Data systems, from first principles](https://ugne-sak.github.io/learning-pages/pages/data-systems/): What a database is, the main kinds, storage and compute, the path from database to warehouse, lake and lakehouse, plus DuckDB, DuckLake and Redis.
- [Authentication and authorization, from first principles](https://ugne-sak.github.io/learning-pages/pages/authn-authz/): Passwords, sessions and cookies, tokens and JWT, authorization models, OAuth 2.0, OpenID Connect, app registration and Entra ID, through one payroll example.
<!-- pages:end -->

## How I work on pages

There are two kinds of Claude sessions:

| | Where | What it's for |
|---|---|---|
| **[Chat]** page chat | Claude **Chat** tab, in the claude.ai Project **learning pages**. One chat per page, named `page - <Topic>`. | Writing and refining the page. Its artifact is the master copy. |
| **[Code]** publisher session | Claude **Code** tab, in the folder `~/Documents/dev/learning-pages`. | Copying a finished artifact into this repo and putting it online. |

The repo never changes on its own. Only the publisher puts pages online.

### Update an existing page

1. **[Chat]** Open the page's chat in the **learning pages** Project, e.g. `page - Agent runtime` (each page's chat name is `session` in [`pages.json`](pages.json)).
   Can't find it? Open the page's `artifact_url` from [`pages.json`](pages.json) instead.
2. **[Chat]** Make your changes until the artifact looks right.
3. **[Code]** In the publisher session, say **"republish `<slug>`"**, for example "republish authn-authz".
4. **[Browser]** After about a minute, check the live page.

Old chat too long and slow? **[Chat]** Start a fresh chat in the Project, paste the artifact link, and ask it to keep editing that artifact.

### Add a new page

1. **[Chat]** In the **learning pages** Project, start a new chat named `page - <Topic>` and build the page as an artifact.
2. **[Chat]** When it's ready, copy the artifact link.
3. **[Code]** In the publisher session, paste the link and say **"publish this as a new learning page"**.
4. **[Code]** Confirm the slug it suggests, for example `kubernetes-basics`.
5. **[Browser]** After about a minute, check the live page and the landing page.

### Rules of thumb

- Don't edit pages in this repo by hand: the next republish overwrites them from the artifact.
- The publisher may suggest small fixes. If one matters, make it in the page chat too.

## How the repo works

- Each page lives in `pages/<slug>/index.html`.
- `pages.json` lists every page; `index.html` (the landing page) reads it.
- GitHub Pages serves the `main` branch, so pushing to `main` publishes.

See [SETUP.md](SETUP.md) for the setup checklist and [CLAUDE.md](CLAUDE.md) for the conventions.
