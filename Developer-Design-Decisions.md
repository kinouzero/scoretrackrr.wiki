# Design decisions

These choices explain the current application. They are useful when deciding where a feature belongs or whether a proposed change fits the product.

## One shared device

Players pass one phone or tablet around the table. This keeps setup simple and lets scoring work without a server or connection. There is no pairing, remote account or browser-to-browser synchronization. Multi-device play would need a separate design for a future native application.

## Static app and local data

SvelteKit builds static files, and Dexie manages IndexedDB in the browser. Hosting distributes code and updates; it does not receive match records. This makes deployment small, but also means users need their own JSON backups. See [Architecture](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Architecture).

## Rules and rosters belong to the match

A saved match freezes its rules, settings and participants. Editing a team or updating the catalog must not change an existing game. Historical definitions remain supported so old matches and backups keep their original meaning.

## Record actions, then calculate scores

The app keeps an append-only history and calculates totals from it. Undo and corrections add records rather than deleting evidence. This supports reliable replay and backup validation, at the cost of explicit history limits and rejection of corrections that would invalidate later actions. See [the scoring engine](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Scoring-Engine).

## Reusable players and teams

Teams are reusable, with ordered members. Profiles and teams can be edited or deleted; there is no temporary-team or archive workflow. Saved match rosters remain unchanged when current profiles change.

## Update only when the player chooses

New files may download in the background. Activating them and reloading the page requires an explicit Settings action after checking running games, transfers and other windows. The app must not reload in the middle of a game. See [updates](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update).

## Keep rules executable only as trusted code

Built-in scoring is locally compiled TypeScript. Imported JSON can describe supported historical rules but cannot execute arbitrary code. Domain functions do not depend on storage or the UI, so they can be tested directly.

## Load less code without losing offline games

Game-specific UI loads when selected. The service worker still caches every game's generated files during installation. This reduces the work needed to open a match while keeping all games available offline.
