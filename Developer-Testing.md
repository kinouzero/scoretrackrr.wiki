# Testing and acceptance

## Automated checks

| Command                     | Scope                                                                                                       |
| --------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `pnpm check`                | Documentation links, ICU catalogs, generated validators, Svelte/application/worker types                    |
| `pnpm lint`                 | ESLint architecture rules and Prettier                                                                      |
| `pnpm test`                 | Scoring, invalid commands/state, journals, storage transactions/migrations, backups and application helpers |
| `pnpm build`                | Prerendered static app and complete service-worker asset list                                               |
| `pnpm test:e2e --workers=2` | Production flows in mobile Chromium and WebKit                                                              |
| `pnpm audit`                | Known dependency advisories; does not replace source review                                                 |
| `pnpm docs:screenshots`     | Reproducible synthetic production screenshots and overflow checks                                           |

Browser tests serve only the compiled app, apart from an isolated localhost worker-version fixture. That fixture changes the compiled worker’s version marker or one missing asset in the served response; production files are never modified. It exercises real install/wait/activation/controller-change behavior. Tests explicitly wait for a controlling worker before disabling networking.

The main product scenarios use a French device locale. Preference cases select their own regional/unsupported locales. Browser contexts and fake IndexedDB fixtures are isolated and synthetic; no existing user profile is cleared to make a test pass.

## Required regression coverage

- Every game: correct scoring, physical-result inputs, bounds/phases/turns, correction/undo, pause/resume, end/ties and offline reload.
- Profiles/teams: reusable ordered memberships, deletion/reference preservation and invalid/stale selections.
- Histories: append-only revisions, idempotent/stale commands, forged projections, rematches and frozen rules/options.
- Persistence: migrations through schema 7, quota rollback, backup round trip/conflicts and old authority fences.
- PWA: first install versus waiting update, deferral, no unsolicited reload, single Settings client, active-game/transfer/storage refusal, offline activation, failed download recovery and retained/bounded old shells.
- Localization/accessibility: live language changes with open forms, device fallback, keyboard/focus and mobile layout.

## Current evidence

The audit’s exact final command results and metrics are recorded in [AUDIT](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Verification). The checked-in CI workflow runs the software checks on macOS 15 Intel, with two browser workers and an early stop on a confirmed failure. The first authorized [hosted quality run](https://github.com/kinouzero/scoretrackrr/actions/runs/44182624003) passed 714 unit tests and all 228 browser cases. Current results are available in [GitHub Actions](https://github.com/kinouzero/scoretrackrr/actions/workflows/ci.yml).

A prior complete browser pass had one WebKit setup-navigation timeout; a complete retry passed without weakening that test. Preserve unexpected failures/traces and investigate reproducibility rather than adding arbitrary waits or marking them successful.

## Physical-device acceptance — still outstanding

Use one actual iPhone and one Android device with a static HTTPS deployment:

1. Install from the system browser; verify Home Screen launch and offline readiness.
2. Create profiles and teams, start a game and score with airplane mode enabled.
3. Pause, background, close/relaunch and resume; verify timer semantics and all saved values.
4. Export JSON using the native file UI, move it deliberately and restore in a separate installation; verify conflicts and destination preferences.
5. Publish a complete new static build, observe/defer the notice, then apply it with games paused and verify saved data offline.
6. Try large text, keyboard/screen-reader navigation and both themes; record device/OS/browser/build and actual outcome.
7. Keep a backup before any explicit eviction/uninstall/site-data-clearing experiment.

These checks are not completed by Playwright device emulation. Multi-device gameplay and native peer diagnostics are not acceptance requirements for this PWA.

## Configurable X01 starts

Domain/storage regressions verify every integer101–701 under both checkout modes, invalid/fractional/out-of-range values, unchanged301/501 definitions, aggregate scores above501, checkout routes, canonical-version reuse/conflicts/rollback, bounded setup reads with more than100 stored configurations, JSON round trip, loser-first rematch and leg reset to701. Browser scenarios verify the seven fixed selector options,101-point victory/rematch,701-point cork/series/aggregate scoring and pause/reload, plus a401-point English setup retaining the value across Cricket changes.

## Five play improvements

Verify named setup save/apply/delete with participant order, unavailable/deleted references, unchanged historical rosters and fresh cork selection. Verify every game's input recovery at the same journal context, no automatic event, grouped penalties/cards/dice/Yams dialog and invalidation after a saved action/correction. Previews must agree with validated scoring and never change state or storage. Check tabletop navigation/score/control layouts in both themes at320/390/768/1440px, screen-lock refusal, release on pause/navigation/hidden and late-acquisition cleanup. Physical battery/OS screen-lock behavior still requires STR-41.

## Skull King shared counters

Output-only result/capture steppers must never exceed remaining round tricks or the classic category pool. Check saved and unsubmitted allocations across players, release on decrement, zero-trick capture clearing/gating, king/pirate incompatibility, offline recovery, keyboard focus and read-only saved results. Keep simultaneous bidding, ten-round scoring and winning undo intact. Helpers are tested independently; a browser case exhausts every category, releases capacity to another player and verifies persisted captures remain unavailable.

## Test duration and diagnostics

Exhaustive X01 reducer checks keep every route and partition them into batches of at most 128. Rule-guide browser checks run separately for each language. Gameplay prerequisites can use the existing normalized player fixture; dedicated profile/team editor journeys still exercise their real UI. Avoid replaying a journal twice merely to obtain the state already returned by a successful command.

The complete ten-round Skull King browser journey is explicitly configured as a long Playwright scenario: it enters all player bids and results using the real counter buttons. Its overall budget is 90 seconds; individual assertions retain the default five-second wait. Other browser scenarios use 30 seconds normally and 60 seconds during coverage collection. Fresh-context service-worker installation has a separate 15-second readiness budget and must complete before networking is disabled. This accommodates full-game coverage collection on hosted runners without adding sleeps or weakening behavior checks.

The workflow uploads retained traces and error contexts on failure for seven days. Chromium coverage collection flushes before document replacement and serializes navigation/teardown operations to avoid stopping V8 twice.

The static test server logs failed HTTP responses rather than every successful precached asset. Retained Playwright traces still contain network details for failures.
