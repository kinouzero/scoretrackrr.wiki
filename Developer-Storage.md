# Local data and JSON backups

## Where your data lives

Players, teams and matches are stored in your browser's IndexedDB database. There is no account, server copy or automatic cloud backup. A different hostname, port or browser profile can have different data.

Export a JSON backup regularly, especially before changing the hosting address, clearing browser data or uninstalling. App updates preserve IndexedDB, but browser data can still be cleared or evicted independently.

## Export a backup

1. Open **Settings**.
2. Choose **Export JSON**.
3. Keep the downloaded file outside the browser, somewhere you control.

The file contains saved profiles, optional cached photos, teams, game definitions, matches and their histories. It can include names and emails, so avoid attaching a personal backup to a public issue.

Language and device identity stay local to the destination. Named favorite setups, display preferences and recovered unsaved input are not a cloud profile and are not included in the match backup.

## Restore a backup

Choose **Import JSON** in Settings and select a compatible file. The app validates the whole document before writing it.

- Missing records are added.
- Exact duplicates are accepted without adding them again.
- Conflicting records are refused instead of overwritten.
- Invalid data or storage failure rolls back the import.

Restore is a merge, not a destructive replacement of the destination database. Scores are recalculated from recorded histories; the app does not trust totals supplied in a file. Review a rejected backup's error rather than editing score totals by hand.

There is no CSV, individual-match export or standalone game-import workflow.

## Saved rules and deleted players

A match keeps copies of its original rules, settings and participants. Editing a team affects future games, not existing matches. Deleting a profile removes its current private metadata while preserving the references needed to display earlier matches. Replace deleted members before reusing an affected team.

## Formats and limits for developers

The current database schema is **7**. Files without photos use format **2**. Format **3** stores a single top-level `images` array of data URLs. Each `avatarImage` in the players table or a match roster holds a zero-based index into that array. Restore checks the references and bounds expanded photo data at 128 MiB before writing. Built-in game versions with identical content can have different installation timestamps. A merge keeps the local publication date and preserves saved match snapshots. Exports contain 13 source tables. Calculated projections are omitted and rebuilt during restore.

| Limit | Current value |
| --- | ---: |
| Journal events per match | 10,000 plus two slots for pause and cancellation |
| JSON backup size | 20 MiB |
| Records per exported table | 50,000 |

Supported historical backups include format 1/schema 3 and format 2/schemas 4–6. Migration normalizes older temporary-team/archive metadata without changing saved scoring rules. Historical authority records retain their integrity constraints; importing a file does not grant new control of a previously transferred match.

Database versions and indexes live in `src/lib/storage/database.ts`:

| Schema | Main change |
| --- | --- |
| 1 | Local device settings |
| 2 | Players, teams, catalog, matches, events and projections |
| 3 | Catalog name index |
| 4 | Historical authority locks and replica records |
| 5 | Reusable teams |
| 6 | Existing/deleted player profiles |
| 7 | Existing/deleted teams |

Repositories save accepted events and their calculated state in one transaction. Grouped score forms are atomic, and a failed save preserves the previous saved match. See [the data model](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Data-Model) and [scoring engine](https://github.com/kinouzero/scoretrackrr/wiki/Developer-Scoring-Engine).
