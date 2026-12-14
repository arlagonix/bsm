# AGENTS.md — bsm

Context for AI agents working in this repo. Read this before editing.

## What this is

`bsm` is a personal knowledge site built with [Gramax](https://github.com/arlagonix/gramax) — markdown/XML-hybrid docs rendered to a static site. Content is largely in Russian; catalog titles/descriptions are in English.

- Repo: https://github.com/arlagonix/bsm.git
- Site: https://arlagonix.github.io/bsm (deployed to `gh-pages` branch manually via `npm run deploy` — there are NO GitHub Actions workflows; pushing to `master` does NOT update the site)
- Branch: `master`

## Layout

```
workspace/
  workspace.yaml          # site sections + catalog list
  microservices_patterns/ # "Книги" section — book catalog, .doc-root.yaml at root
  posts/                  # monthly digests (YYYY-MM-NAME), each with _index.md
  summaries/              # summaries section
build/                    # generated output — DO NOT EDIT, gitignored
build-all.mjs             # site builder
DEPLOY.md                 # deployment notes
```

### Markdown conventions (Gramax XML syntax)

- Front matter: `title`, `order` (floats allowed for sorting)
- Notes: `<note type="info">` / `<note type="tip">`
- Highlights: `<highlight color="yellow|blue|purple">**Term**</highlight>`
- Images: `![](./file.jpg){width=Npx height=Mpx}` — **always preserve width/height attrs when editing**
- `.doc-root.yaml` in a directory defines catalog title/description/style/logo (`syntax: XML`, `lfs: auto: true`)

### Highlight conventions used in catalogs

- **Bold terms inside `<note type="info">` blocks → blue highlight**, e.g. `<highlight color="blue">**API composition pattern**</highlight> -- description`
- Pattern/topic bullet lists → yellow highlight on the bold term only (not the whole line)
- Emotional/transition stages → purple highlight

## Images

### Optimization skill

A project-level skill lives at `.agents/skills/optimize-images/SKILL.md` (pi loads it as `optimize-images`). Use it when asked to optimize/compress images.

Quick version: use `sharp` (already in `node_modules` via package.json `overrides`, pinned `^0.35.4`):

```bash
node -e "require('sharp')"   # works; require('sharp/package.json') does NOT (ERR_PACKAGE_PATH_NOT_EXPORTED)
```

- PNG (diagrams, no alpha) → JPG: `jpeg({ quality: 85, progressive: true, mozjpeg: true })`
- Typical savings: 60–75%
- WebP would save even more (~25 KB vs 45 KB for diagrams) but convention is JPG so far
- After converting: update markdown refs, delete original PNG
- **Never reuse a filename** — if the target name exists, use a descriptive suffix (`-saga`, `-hd`, `-deployment`). A prior session lost an image this way; it is now tracked in git, but keep the habit.
- Before finishing: verify every `![](./...)` reference in the catalog resolves to an existing file.

### Status

Catalog images were optimized in commit `d69a12d` (Nov 28). `logo.png` (38 KB) stays PNG on purpose.

## Environment

- Node v24.19.0
- Everything under `workspace/` is tracked in git — commit and push promptly; uncommitted images are unrecoverable.
- CRLF warnings on `git add` are normal on this Windows setup; ignore them.

## Workflow when asked to publish

1. `git status` + review diff
2. `git add -A && git commit -m "..."` (descriptive message)
3. `npm run deploy` — builds the site and pushes `build/` to `gh-pages` (this is what actually updates the live site)
4. `git push origin master`

Note: Gramax build FAILS on empty catalogs ("This is an empty catalog") — every catalog in `workspace.yaml` must contain at least one markdown page.
