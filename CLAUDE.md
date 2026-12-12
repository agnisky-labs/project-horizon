# Project Horizon

Horizon is the maintainer's earlier tool platform: an Angular client, a NestJS API on PostgreSQL, and a Discord bot, each
deployed to Heroku. Its features live on in agni-links (the link library), agni-tools (the small browser tools) and
agni-steam-discovery (Steam Insight).

**Stage:** legacy (register row C24 in the workspace). It sits in `legacy/project-horizon`. It is to become a read-only static
site with no database; the plan, its decisions and its order are in [docs/legacy-plan.md](docs/legacy-plan.md). That work is
on hold until its successors are close to release (the maintainer, 2026-12-12).

The shared Agni Sky rules load from the workspace folder two levels above this repository. If the section "Agni Sky: shared
agreements" is not in your context, say so and stop: do not work without them, and do not reconstruct them.

## Never

- Change anything here that the maintainer did not ask for. A legacy project gets the planned conversion, a security fix or a
  fix for a broken page, nothing else.
- Run a deploy workflow, a migration or anything against the Heroku apps or the database. The export of the read-only data is
  run by the maintainer, with the command the session gives.
- Push to `client/`, `server/` or `discord-bot/` on `master` without knowing it deploys: a push there starts the stage deploy of
  that part.

## Commands

Each part has its own `package.json`; there is no root check and no `npm run verify`.

- Client: `npm run build` and `npm test` in `client/`.
- Server: `npm run build` and `npm test` in `server/`.
- Discord bot: `npm run build` in `discord-bot/`.

## Docs

- [README.md](README.md): what Horizon is, its stack, deployment and database.
- [docs/legacy-plan.md](docs/legacy-plan.md): the read-only conversion.
- `resources/`: the old planning notes, design files and snippets.

## Exceptions

Each holds for this legacy project only (the maintainer, 2026-12-12):

- **Default branch `master`,** not `main`: kept as it was, so the deploy workflows and the history stay as they are.
- **No rule packs, templates or shared packages** (`@agni/*`, agni-ui, `npm run verify`, the README layout, `stats.json`, the
  changelog): the code predates them and is frozen; bringing it up to them is work the plan leaves out.
- **The name `project-horizon`,** not `agni-<name>`: the repository keeps the name its history and links use.
