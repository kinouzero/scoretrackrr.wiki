# Architecture

Scoretrackrr is a static web app that runs its scoring and storage on the player's device. SvelteKit builds HTML, JavaScript and CSS; an HTTPS host distributes those files. There is no gameplay API, user account service or remote match database.

## System overview

```mermaid
flowchart TD
  Host[Static HTTPS host] --> Worker[Service worker and offline files]
  Worker --> UI[Svelte interface]
  UI --> App[Application helpers]
  UI --> Store[Storage repositories]
  App --> Rules[Pure TypeScript scoring engines]
  Store --> Rules
  Store --> DB[(Browser IndexedDB)]
```

After the initial download, game controls, rules, translations and saved matches are available offline. The service worker also caches game controls that are loaded only when needed, so loading code on demand does not remove offline access.

## Where to find code

| Directory | Responsibility |
| --- | --- |
| `src/routes/` | The six application pages and navigation |
| `src/lib/components/` | Shared UI and game-specific score-entry controls |
| `src/lib/application/` | Presentation, preferences, previews and release/update checks |
| `src/lib/application/granboard/` | Browser-side board transports, shared connection state and hit decoding |
| `src/lib/domain/` | Records, validation, scoring rules and history replay |
| `src/lib/storage/` | Database migrations, repositories, transactions and JSON backups |
| `src/lib/i18n/` | Translation catalogs and reactive language selection |
| `src/lib/development/` | Explicit local demo-data loader |
| `src/service-worker/` | Offline caching and controlled update activation |
| `static/` | Manifest and application icons |
| `docker/` | Web container configuration and optional Linux GranBoard relay |
| `tests/` | Unit tests, browser tests and synthetic fixtures |

The domain does not import Svelte, Dexie or browser/network APIs. ESLint checks that boundary. Repositories own persistent writes; components must not change stored totals directly.

## A saved score

When a player confirms an entry, the repository validates the match version, checks the stored events and saves the accepted events with the resulting state in one transaction. Each open journal can reuse its last verified state when the snapshot and complete event sequence still match. Changes, corrections, imports and rebuilds trigger replay using the saved rules. The UI then refreshes from that result.

This design keeps score previews, saved scores, corrections and restored backups consistent. See [the scoring engine](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Scoring-Engine) for the steps and terminology.

## Three kinds of state

| State | Storage | Examples |
| --- | --- | --- |
| Match data | IndexedDB | Rules, participants, recorded scores and match status |
| Persistent preferences | IndexedDB or bounded localStorage records | Language, theme, favorite setups and display choices |
| Pending input | Component state, with optional local recovery | An unsaved hand, bid or dice selection |

A recovered input is never submitted automatically. It is discarded when the match history changes enough to make it stale. Named setups and pending-input recovery are not included in JSON backups. See [local data](https://github.com/kinouzero/scoretrackrr/wiki/Backups).

## Game controls

`domain/games/engine.ts` selects a trusted engine for the saved game version. `GameControls.svelte` loads the matching input component. Updating a score does not remount the form, so unrelated pending values survive. A loading failure offers retry while preserving the match.

Common components provide the game title, actions, scores, rules disclosure and history timeline. Game-specific controls handle details such as a Yams grid, Skull King bonuses or the Time's Up! timer.

## GranBoard integration

The X01 and Cricket controls pass accepted board input to the same match journal as manual entry. `GranBoardControls.svelte` selects a transport. `bluetooth.ts` owns direct browser pairing, GATT notifications, and LED writes. `relay.ts` opens a same-origin session and its event stream. Both send frames through `session.svelte.ts`, which owns the connection lifecycle and decodes frames before the match uses them.

The web app starts from `compose.yaml`. Add `compose.granboard.yaml` to configure and run the Linux relay. The web image includes the Nginx route in `docker/granboard-proxy.conf`, which resolves the relay on demand through Docker DNS. The `docker/granboard/` directory contains the Python implementation, its image build, and the environment template. Copy the template into a private `.env` beside the root Compose files.

The app's Nginx accepts relay traffic from the configured HTTPS proxy when its overwritten client address is inside the configured LAN subnet. It rewrites public relay paths to private endpoints so an older web image cannot expose the code-free relay. The relay issues an automatic short-lived token, reserves the event stream and LED commands for one browser, and opens Bluetooth when that browser starts the event stream. Match data stays in IndexedDB. [Relay setup](https://github.com/kinouzero/scoretrackrr/wiki/Hosting#optional-granboard-relay-for-iphone).

## Offline updates

The app downloads a new worker and its complete file set before offering an update. Detection alone never reloads an active game. Installation is an explicit action in Settings, after running games, transfers and other windows have been checked.

Activation preserves IndexedDB. Current and two previous cached shells remain available to help an older open document finish loading its files. Failed downloads do not replace a working version. See [installation and updates](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update).

## Compatibility

Some stored records describe older game definitions or earlier authority/replica formats. Their validators remain so existing matches and backups can still be read safely. These records do not enable current multi-device play.

Current matches use frozen rules and rosters. A catalog or team edit affects future matches, not matches already saved. Compatibility details are in [the data model](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Data-Model) and [storage](https://github.com/kinouzero/scoretrackrr/wiki/Backups).

## Adding a feature

Keep score calculation in the domain, persistence in a repository and presentation in the UI. Reuse the shared controls and translation catalog. Add behavior tests at the relevant boundary, and update the user or game guide when a workflow changes. [Contributing](https://github.com/kinouzero/scoretrackrr/blob/master/CONTRIBUTING.md) lists the commands and conventions.
