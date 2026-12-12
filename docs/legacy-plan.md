# Plan: Horizon as a read-only legacy site

**Status:** agreed, on hold until agni-links, agni-tools and agni-steam-discovery are close to release (the maintainer,
2026-12-12). Remove this file when the last step is done; the history keeps it.

## Goal

Horizon keeps running as a static site with no API, no database and no Discord bot, so it costs almost nothing to host. Its
links, tools and a slice of Steam Insight stay usable; the admin section and sign-in go. The full-stack source stays in the
repository for reference.

## What was found (2026-12-11)

- The client reaches the API only through `TokenService` (`client/src/app/core/services/token.service.ts`). Outside the admin
  section, two features use it:
  - **Link Library:** `GET /link-library/links`, `/categories`, `/tags`. About 60 links, 20 categories and 86 tags, well under
    1 MB.
  - **Steam Insight:** `GET /steam-insight` (paged search) and `/steam-insight/:appid`. About 189,000 games, roughly 1.4 GB,
    searched in PostgreSQL with trigram indexes.
- Text Analyzer, Base Converter, LaTeX Editor and Pathfinder run in the browser already.
- The Discord bot's `/links` command calls the link-library API.
- The auto-deploys run on a push to `master` under `client/**`, `server/**` or `discord-bot/**`; the rest are manual.
- `.gitignore` ignores every `scripts/` folder, so new scripts go in `tools/`.

## Decisions (the maintainer, 2026-12-11)

| Question | Decision |
|---|---|
| Steam Insight | Keep a slice: the top 2,000 games by recommendations, with only the fields the pages show. |
| Discord bot | Retire it. |
| The full-stack source | Mark the last full-stack commit with the branch `archive/full-stack`; on `master`, move `server/` and `discord-bot/` into `archive/` with a README on running them; they are no longer built or deployed. |
| Admin section | Removed, with sign-in, the auth guard, the token interceptor and the login dialog. |
| Hosting | The static client on Cloudflare Pages; the Heroku apps and the database go once the static site is confirmed. |
| Workspace | Legacy, in `legacy/project-horizon` (workspace rule C24); the repository moved to agnisky-labs. |

## Steps

| # | Step | Who |
|---|---|---|
| 1 | Create `archive/full-stack` on the last full-stack commit of `master`, and push it. | Session, push on approval |
| 2 | `tools/export-legacy-data/`: a read-only export writing `links.json`, `categories.json`, `tags.json`, `steam-index.json` (app id, name, short description, genres and what the search page shows, for the top 2,000) and `steam/<appid>.json` (one per game, for the detail page) into `client/src/assets/data/legacy/`. | Session writes it; the maintainer runs it against the production database |
| 3 | On a branch: the Link Library and Steam Insight services read the JSON; search, filters and paging run in the browser; the admin routes, sign-in and their menu entries go; a banner says Horizon is read-only and links its successors. | Session |
| 4 | Same branch: `server/` and `discord-bot/` move into `archive/` with a README; the server, bot and stage workflows go; the client deploys to Cloudflare Pages. | Session; the Pages project is the maintainer's |
| 5 | The maintainer confirms the static site, then deletes the Heroku apps and the database add-on and decides what `aw-horizon.com` points to. | Maintainer |

**Checked by:** `npm run build` and `npm test` in `client/` pass; no request to the old API remains (no `apiUrl` in the
client); the size of the built site is reported.

## Left out

- Upgrading Horizon to the shared rule packs, agni-ui or the `@agni/*` packages.
- Any new feature, and any change to the successor projects.
