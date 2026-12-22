# apps — Agent rules

Public legal and support pages for the user's apps, served by GitHub Pages from `main` (root) at
`https://bkrsln.github.io/apps/`. Repo: `github.com/bkrsln/apps` (**public**). Data level: `open`.

## Layout

| Path | Use |
|---|---|
| `index.md` | Landing page listing every app and its pages |
| `<app>/index.md` | App homepage (when needed), `permalink: /<app>/` |
| `<app>/privacy.md` | Privacy policy, front matter `permalink: /<app>/privacy/` |
| `<app>/terms.md` | Terms of use (when needed), `permalink: /<app>/terms/` |
| `<app>/support.md` | Support page (when an app needs one), `permalink: /<app>/support/` |
| `_config.yml` | Jekyll config; agent files are excluded from the site |

## Rules

- This repo is the single source of each page's text. App repos link here; they do not keep a copy.
- URLs are registered in App Store Connect; never rename or move a published path. If one must move, leave a
  redirect page at the old path.
- A page describes the app's real behavior. When an app adds an SDK, analytics, accounts, notifications or any new
  data flow, update its privacy page (and the "Last updated" date) before that build ships.
- Everything here is public: no secrets, phone numbers, internal notes or unpublished product plans.
- Commit and push only with the user's approval. This is deliberately stricter than the workspace rule (which allows plain pushes to personal `bkrsln/*` repos without approval): every push to this public repo needs the user's approval.
- After a push, check the page: `curl -sI https://bkrsln.github.io/apps/<app>/privacy/` returns 200.

## Adding an app

Create `<app>/privacy.md` (copy an existing one, rewrite every section for the new app's behavior), add it to
`index.md`, push, verify the URL, then link it from the app repo's docs.
