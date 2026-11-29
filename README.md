# Learning pages

Explainer pages on topics I've studied, each a single self-contained HTML page.

**Live site:** https://ugne-sak.github.io/learning-pages/

## Pages

<!-- pages:start -->
- [What is an agent runtime?](https://ugne-sak.github.io/learning-pages/pages/agent-runtime/): From a plain agent loop to an agent runtime: where the loop breaks in real use, and what sessions, workers, sandboxes and events add around it.
- [Data systems, from first principles](https://ugne-sak.github.io/learning-pages/pages/data-systems/): What a database is, the main kinds, storage and compute, the path from database to warehouse, lake and lakehouse, plus DuckDB, DuckLake and Redis.
- [Authentication and authorization, from first principles](https://ugne-sak.github.io/learning-pages/pages/authn-authz/): Passwords, sessions and cookies, tokens and JWT, authorization models, OAuth 2.0, OpenID Connect, app registration and Entra ID, through one payroll example.
<!-- pages:end -->

## How it works

- Each page lives in `pages/<slug>/index.html`.
- `pages.json` lists every page; `index.html` (the landing page) reads it.
- GitHub Pages serves the `main` branch, so pushing to `main` publishes.

See [SETUP.md](SETUP.md) for the setup checklist and [CLAUDE.md](CLAUDE.md) for the conventions.
