# How scoring works

This guide is for developers changing game rules or score entry. If you want to learn how to play, start with the [game guides](https://github.com/kinouzero/scoretrackrr/wiki/Games).

## The basic idea

A score is calculated from the match's rules and recorded actions. The number shown on screen is a result of that calculation, rather than a separate value that a form can edit directly.

For example, Alice starts an X01 leg at 301. Recording a single 20 produces a remaining score of 281. If that input is undone, the app calculates the match again without that effective input and Alice returns to 301. The original action remains in the history.

The scoring code is in `src/lib/domain/games/`. `engine.ts` selects the appropriate implementation. It has no database, UI or network dependency, which lets the same rules run during input validation, previews, backup restoration and tests.

## Terms used in the code

| Term | Meaning | Example |
| --- | --- | --- |
| Configuration | Participants and game settings | Two players, starting at 301, double out |
| State | Everything needed to calculate the next action | Remaining scores, active player and darts left |
| Command | An action requested by the interface | Alice records a single 20 |
| Event | A scoring fact accepted by the engine | That throw was recorded under the saved rules |
| View | Scores and progress prepared for display | Alice: 281; two darts left |
| Replay | Calculate state again from the recorded history | Restore scores after an undo or JSON import |

A scoring owner is either a player or a team. Team members share that owner's score; the active member is calculated separately where the game requires it.

## The engine contract

The shared contract is `GameDefinition` in `src/lib/domain/engine/types.ts`.

| Method | Responsibility |
| --- | --- |
| `validateConfig` | Accept supported modes, participants and settings |
| `initialState` | Create the state before the first score |
| `validateAction` | Check a command's shape and bounds |
| `decide` | Check the current turn/phase and produce events |
| `evolve` | Apply one accepted event to the state |
| `getView` | Produce totals, rankings, winners and progress |
| `isFinished` | Report whether the current state ends the game |

`decide` and `evolve` calculate results without writing to storage. A preview can therefore show a potential result without saving it. Storage calls the same rules when the player confirms the input.

## Configured built-in rules

Time’s Up!, Skull King and 6 qui prend! use trusted configured-version factories. Match creation validates the requested options and saves the canonical version in the same transaction as the match. The frozen definition drives scoring, controls, previews, option badges, rules, rematches and JSON replay.

Time’s Up! stores the card count and duration explicitly. Skull King stores advanced-card, expansion, Loot and scoring choices; enabled captures determine the command fields and shared inventory. Rascal scores may contain half-points, which must survive event serialization. 6 qui surprend! uses an eight-player limit and exactly two rounds; Joker rules increase the round’s bullhead bound by the number of players.

These configured formats replace the earlier fixed definitions without legacy adapters. New options must receive distinct canonical version IDs rather than modifying a stored definition in place.

## From button press to saved score

```mermaid
flowchart LR
  Input[Score entry] --> Validate[Validate command and match version]
  Validate --> Replay[Read rules and replay history]
  Replay --> Decide[Calculate accepted events]
  Decide --> Save[Save events and calculated state together]
  Save --> Display[Refresh scores and history]
```

The repository performs the save in one IndexedDB transaction. It checks the saved match version and participants before writing. If another tab has already changed the match, the stale input is rejected. If the transaction fails, the previous saved match remains intact.

A repeated command ID is accepted only once. Submitting the same request again does not award the points twice. Grouped forms, such as Skull King bids and 6 qui prend! round scores, save all pending entries together.

## Rules belong to the match

A new match saves a complete copy of its rules, settings and roster. This is called a snapshot. It prevents a later catalog or team edit from changing an existing game.

For example, changing the default Yams straight values does not change a match already started with 30/40-point straights. Replay uses that match's saved definition. Existing historical definitions must keep their original behavior.

Built-in definitions select locally compiled TypeScript code. Imported JSON cannot load a module or execute JavaScript. Older declarative games use a limited expression format with explicitly supported operations.

## Corrections and undo

Corrections append a new history record and change the effective input at the original position. Undo also adds a record; it does not delete the original action. Replay then checks the remaining sequence again.

A correction can reopen a finished match if it removes the winning result. It can also be refused: changing an early action may make a later recorded turn impossible. In that case, undo the dependent later actions first. The app never silently drops them.

A match supports 10,000 journal events, including lifecycle changes and corrections. At capacity, a running match can still be paused or canceled. A paused match at capacity can be canceled, but further play requires a new match.

During full replay, corrections reuse the last state checkpoint at or before the affected command. Checkpoints are spaced 32 score slots apart. Replaying the suffix refreshes all subsequent checkpoints. See [storage limits](https://github.com/kinouzero/scoretrackrr/wiki/Backups) for backup limits.

## Changing a rule safely

1. Find the game implementation and the tests for its existing definition.
2. Decide whether the change needs a new rules version. Preserve the behavior of saved historical definitions.
3. Test valid scores, invalid inputs, turns/phases, winning conditions, corrections and replay.
4. Update the game's controls, both translation catalogs and its [guide](https://github.com/kinouzero/scoretrackrr/wiki/Games) when user-visible behavior changes.
5. Run the relevant tests, then the checks in [Contributing](https://github.com/kinouzero/scoretrackrr/blob/master/CONTRIBUTING.md).

Trusted schemas live in `src/lib/domain/engine/schemas.ts`. After changing them, run `pnpm generate:engine`; `pnpm check` verifies that generated validators match their source. Validators are generated during development, rather than compiled from imported rules at runtime.
