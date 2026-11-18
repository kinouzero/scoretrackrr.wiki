# Data model

The types in `src/lib/domain/records.ts` describe saved application data. Database tables and indexes are defined in `src/lib/storage/database.ts`.

## Main records

| Record | Purpose |
| --- | --- |
| Player | A local player profile, or a guest used in a match |
| Team | A reusable roster with a defined member order |
| Game | A catalog entry, such as Yams or Pétanque |
| Game version | A particular immutable definition of that game's rules |
| Match | One game session with saved settings, participants and status |
| Score event | An action recorded in the match's history |
| Projection | The scores, progress and result calculated from that history |

```mermaid
erDiagram
  PLAYER ||--o{ TEAM_MEMBERSHIP : belongs
  TEAM ||--o{ TEAM_MEMBERSHIP : contains
  GAME ||--o{ GAME_VERSION : versions
  GAME_VERSION ||--o{ MATCH : uses
  MATCH ||--o{ SCORE_EVENT : records
  MATCH ||--|| MATCH_PROJECTION : calculates
```

## Player, team and scoring owner

An individual game assigns a score to each player. A team game assigns a score to each team. The engine calls either kind of score holder an **owner**.

Darts, Mölkky and Time's Up! also track which team member plays next, following the saved member order. Pétanque leaves individual throwing order to the team.

Profiles and teams can be edited or deleted. They have no archive workflow. Deletion removes them from future selections, while saved match rosters preserve the information needed to display and replay earlier games.

## Why matches store snapshots

A match contains copies of its rules, settings and rosters. Those copies are snapshots, embedded in the match rather than separate snapshot tables.

For example, Alice and Bob start a match as Team Blue. Adding Charlie to Team Blue later changes the team available for the next match; it does not add Charlie to the running match or change its turn order.

## Match lifecycle

```mermaid
stateDiagram-v2
  draft --> in_progress: Start
  in_progress --> paused: Pause
  paused --> in_progress: Resume
  in_progress --> finished: Winning result
  in_progress --> cancelled: Cancel
  paused --> cancelled: Cancel
```

A cancelled match is viewable but cannot be resumed. A correction or undo can reopen a finished match when it removes the winning result. A rematch creates a separate match with its own history, starting from zero; it does not reset the old one.

## History and calculated results

The history records commands, identities and revisions. A projection is a convenient calculated result, not the authoritative source of the score. Restoring a backup or correcting an input recalculates the projection from accepted history.

Historical permission, authority and replica records remain for import compatibility and integrity checks. They are not a current account system or multi-device service. See [storage and backups](https://github.com/kinouzero/scoretrackrr/wiki/Backups) for formats and [the engine](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Scoring-Engine) for replay.
