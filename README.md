# Learning pages

Explainer pages on topics I've studied, each a single self-contained HTML page.

**Live site:** https://ugne-sak.github.io/learning-pages/

## Pages

<!-- pages:start -->
- [MCP explained](https://ugne-sak.github.io/learning-pages/pages/mcp/): How agents reach external tools, and what MCP changes.
- [Agent runtime](https://ugne-sak.github.io/learning-pages/pages/agent-runtime/): How a simple agent loop grows into a runtime.
- [Authentication and authorization](https://ugne-sak.github.io/learning-pages/pages/authn-authz/): How apps check who you are and what you may do.
- [Data systems](https://ugne-sak.github.io/learning-pages/pages/data-systems/): Databases, warehouses, data lakes and lakehouses.
- [Programming languages](https://ugne-sak.github.io/learning-pages/pages/programming-languages/): A transit map of programming languages since 1950.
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
3. **[Code]** In the publisher session, type the page's name the way you'd say it:

   ```text
   republish Agent runtime
   ```

   Pasting the artifact link instead of the name works too. What happens:
   - finds the page's `artifact_url` in `pages.json`
   - reads the latest artifact, through your claude.ai account
   - saves it to the repo and pushes; GitHub Pages puts it online
4. **[Browser]** After about a minute, check the live page.

Old chat too long and slow? **[Chat]** Start a fresh chat in the Project, paste the artifact link, and ask it to keep editing that artifact.

### Add a new page

1. **[Chat]** In the **learning pages** Project, start a new chat named `page - <Topic>` and build the page as an artifact.
2. **[Chat]** When it's ready, copy the artifact link.
3. **[Code]** In the publisher session, type:

   ```text
   publish this as a new learning page: <artifact link>
   the chat is page - <Topic>
   ```

   The chat name is optional, but it's recorded in `pages.json` so you can find the chat later.
4. **[Code]** Say OK to the web address it suggests, for example `…/pages/kubernetes-basics/`.
5. **[Browser]** After about a minute, check the live page and the landing page.

### Rules of thumb

- Don't edit pages in this repo by hand: the next republish overwrites them from the artifact.
- The publisher may suggest small fixes. If one matters, make it in the page chat too.
- You never need to know a page's **slug**: it's just the folder name in the page's web address (`…/pages/authn-authz/`), and the publisher works it out from the name you say.

## How the repo works

- Each page lives in `pages/<slug>/index.html`.
- `pages.json` lists every page; `index.html` (the landing page) reads it.
- GitHub Pages serves the `main` branch, so pushing to `main` publishes.

See [SETUP.md](SETUP.md) for the setup checklist and [CLAUDE.md](CLAUDE.md) for the conventions.
