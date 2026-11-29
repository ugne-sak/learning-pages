# Setup checklist

What this publishing setup needs, and where each piece stands.

- [x] **1. `learning-pages` repo:** local folder at `~/Documents/dev/learning-pages`.
  - [x] Public GitHub repo `ugne-sak/learning-pages`, with `main` pushed.
- [x] **2. GitHub Pages:** in the repo, go to Settings → Pages → Deploy from a branch → `main` / `(root)`. Do this once, in the browser.
  The site will be at https://ugne-sak.github.io/learning-pages/
- [x] **3. Git on this Mac:** `gh` is logged in as `ugne-sak` (HTTPS), so `git push` works.
- [x] **4. `publish-learning-page` skill:** a user-level skill at `~/.claude/skills/publish-learning-page/SKILL.md`, so every Claude session can use it.
- [ ] **5. One Claude session per page:** each existing topic session gets:
  - the repo folder added to the session (or its write prompts approved)
  - the instruction: "From now on, the master copy of this page is `pages/<slug>/index.html` in the learning-pages repo. Edit that file and republish the artifact from it."

  | Page | Slug | Imported |
  |---|---|---|
  | Agent runtime | `agent-runtime` | [x] |
  | Data systems (databases & data lakes) | `data-systems` | [x] |
  | Authentication & authorization | `authn-authz` | [ ] |
- [ ] **6. `learning-pages` session:** a Claude session in this folder for repo-wide work: the first import of existing artifacts (read each by URL, save to `pages/<slug>/`), the landing page and shared styling.
- [ ] **7. Sidebar group (optional):** put all the learning-pages sessions in one group in the Claude app.
- [x] **8. `CLAUDE.md`:** the conventions for sessions working in this repo.

## Later

- `assets/style.css` for a shared look across pages
- A custom domain
