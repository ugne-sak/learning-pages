# Setup checklist

What this publishing setup needs, and where each piece stands.

- [x] **1. `learning-pages` repo:** local folder at `~/Documents/dev/learning-pages`.
  - [x] Public GitHub repo `ugne-sak/learning-pages`, with `main` pushed.
- [x] **2. GitHub Pages:** in the repo, go to Settings → Pages → Deploy from a branch → `main` / `(root)`. Do this once, in the browser.
  The site will be at https://ugne-sak.github.io/learning-pages/
- [x] **3. Git on this Mac:** `gh` is logged in as `ugne-sak` (HTTPS), so `git push` works.
- [x] **4. `publish-learning-page` skill:** a project skill in this repo, at `.claude/skills/publish-learning-page/SKILL.md`. Claude Code sessions opened in this folder load it automatically.
- [x] **5. One Claude chat per page:** each page is drafted in its own chat (Chat tab / claude.ai), and its artifact is the master copy while it's being worked on. The chats need no setup: they never touch the repo.

  | Page | Slug | Published |
  |---|---|---|
  | Agent runtime | `agent-runtime` | [x] |
  | Data systems (databases & data lakes) | `data-systems` | [ ] unpublished 2026-12-01; artifact: https://claude.ai/artifact/K24K3do9AkJhyMEbuZYUCM, chat: page - Data systems |
  | Authentication & authorization | `authn-authz` | [x] |
  | Programming languages | `programming-languages` | [x] |
- [x] **6. `learning-pages` Code session:** a Claude Code session in this folder that publishes: "republish auth", or paste an artifact link. It reads the artifact, checks it, saves it to `pages/<slug>/`, commits and pushes. Also for repo-wide work: the landing page and shared styling.
- [x] **7. Claude Project "learning pages":** the page chats live in this claude.ai Project, named `page - <Topic>` (see `session` in `pages.json`). The Project also holds "Publishing learning pages on GitHub", where this setup was planned. Code sessions can't manage chats, so keep this up to date by hand.
- [x] **8. `CLAUDE.md`:** the conventions for sessions working in this repo.

## Later

- `assets/style.css` for a shared look across pages
- A custom domain
