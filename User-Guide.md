# User guide

## Install and choose your preferences

Open Scoretrackrr over HTTPS while online. Let the first download finish, then add it to your Home Screen using Safari’s Share menu on iPhone or your browser’s installation menu on Android. Try opening **Games** and **Settings** offline before relying on the app away from a connection.

Language and theme follow your device by default. Supported languages are French and English; unsupported device languages fall back to English. Select a manual language or appearance in **Settings**, or return to **Follow device** at any time.

![Scoretrackrr home screen](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/home-desktop.png)

## Save players and teams

In **Players**, choose **Add player**, enter a nickname and pick an avatar/color. A guest needs no email. For a saved profile, an optional email can fetch a Gravatar on save; the downloaded photo is stored locally for offline use. It is not fetched every time a player appears.

![Saved players and profile actions](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/players-desktop.png)

Use selection mode to choose several players, create teams or delete profiles together. Deleting a profile removes it from future selections; prior matches keep their historical roster. There is no archive state.

Teams are always reusable. Create a team in **Teams**, choose its members and save it. Editing a team affects future matches, not rosters already frozen into earlier matches. Pétanque, darts, Mölkky and Time’s Up! support teams; the other games use individual players.

![Reusable teams](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/teams-desktop.png)

## Create a match

1. Open **Games**, search for a game or use the favorites toggle.
2. Choose **Play** and configure the available switches and fields.
3. Select participants, or enable team play where supported.
4. Create the match, check its options, then start it.

![Game catalog](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/games-desktop.png)

Settings belong to the saved match. Changing catalog defaults, profiles or teams later does not change a match already created.

![Match configuration on a phone](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/match-setup-mobile.png)

For X01 darts, choose the **Starting score** from 101, 201, 301, 401, 501, 601 or 701; the default is 301. An older match with another saved starting score stays readable; preparing a new match from those rules defaults the selector to 301. The value is retained when switching to Cricket and back, and each series leg starts from the saved score.

For darts, the optional **Start with a cork** switch asks you to select the observed winner after the real bull throws. Tied sides rethrow in reverse order. The selected side starts the first leg; subsequent legs use the configured alternating/loser-start policy. Cork throws add no scoring points.

## Reuse a setup and choose playing order

Open **Favorite setups** while preparing a game with configurable rules or playing modes. Games without options, such as 421 and Flip 7, omit this section. Give the current settings and selected participants a name, then choose **Save setup**. Up to 40 named setups are kept on this browser. To reuse one, choose it and **Apply**, check the participants and starting options, then create the match normally. **Delete** removes only that saved setup.

Presets reference current player/team records; a deleted participant makes the preset unavailable. Updated teams use their current membership for the new match. Existing matches keep their original participants. Cork results are never reused: play the real cork again. Favorite setups are not included in JSON backups.

The **Playing order** list offers keyboard-accessible up/down buttons and **Shuffle playing order**. It determines turn order for the saved match. Explicit first-throw and cork rules still take priority. Pétanque continues to leave individual team-member order to the players.

![A named favorite setup](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/favorite-setup-mobile.png)

## During play

The title identifies the game; badges show saved options and status. Scores and the current player/team are followed by game-specific controls. For team darts, Mölkky and Time’s Up!, the app indicates the member whose turn it is. Pétanque does not assign individual team-member turns.

**Game rules** is a separate section, closed by default. Open it for steps, scoring tables, the match’s chosen options, tie/end conditions and publisher/federation sources. House settings and multi-side extensions are labeled explicitly.

- **Pause** saves the pause and returns to the match list. **Resume** continues immediately.
- **Undo input** reverses the last saved input after confirmation. Corrections are retained in the action timeline and scores are recalculated.
- **Cancel match** returns to the list. A cancelled match can be reviewed, but cannot be resumed.
- A finished match offers a **Rematch** with the same same rules and participants and a losing player or team starting. Fully tied/cooperative results preserve prior order.

A running-match indicator appears in the navigation. The **Matches** navigation entry returns to the running game. Pause or cancel that game to return to the list.

## Table mode and unsubmitted input

Choose **Table mode** in a match for larger scores, a more prominent active player and larger entry controls. The display preference survives reloads; the desktop navigation becomes compact while keeping accessible names. Turn it off from the same button.

**Keep screen awake** asks a supported device to keep the display on while the active match is visible. It releases the screen when you pause, leave the page or hide the app. Your browser or device can refuse the request; this does not block scoring or guarantee background timer sound.

![Table mode with enlarged scores](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/table-mode-desktop.png)

If you reload while entering a score, the app tries to restore the unfinished values. Review them before saving: recovery never adds points automatically. A saved score, correction, pause or other match change can clear older unfinished input. These temporary values are not included in JSON backups.

**Before saving** previews the result of a valid entry. It can show a darts bust, a Mölkky reset or a card bonus before you confirm. A preview alone never changes the saved score.

## Read the game situation

The score-entry area groups live context in a **Match situation** banner: active side/team member, round or leg, and relevant progress or timer. Skull King and6 qui prend! retain group-entry context rather than implying a single active player. The banner distinguishes ready-to-start, playable, paused, final-result and read-only states; finished/cancelled matches do not present an active turn. Pétanque identifies the side throwing next without assigning individual team-member turns.

## Game-specific entry

| Game         | Enter during play                                                             |
| ------------ | ----------------------------------------------------------------------------- |
| Pétanque     | Scoring side and points for an end; explicit void/dead-jack choices           |
| Yams         | A category in the active player’s column; inactive columns are locked         |
| 421          | Physical dice/throw results using the implemented Charge21 scoring            |
| 5000 / 10000 | Six dice, kept scoring dice, then continue or bank                            |
| Darts        | Each dart or a visit total; checkout combinations appear when possible        |
| Skull King   | All players’ bids together, then results and each player’s expandable bonuses |
| Flip 7       | Final hand values/modifiers, or Bust for zero; at most seven number cards     |
| Mölkky       | The throw result; team member rotation is shown                               |
| 6 qui prend! | All players’ bull-head totals together for the round                          |
| Time’s Up!   | Start/pause the timer and record the team’s guessed cards                     |

Detailed scoring limits and edition choices are in the [game guides](https://github.com/kinouzero/scoretrackrr/wiki/Games).

![Pétanque scores and entry on a phone](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/petanque-mobile.png)

![Yams active and locked columns](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/yams-desktop.png)

![Darts series and checkout suggestions](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/darts-desktop.png)

![Round entries for all players in 6 qui prend](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/six-nimmt-desktop.png)

<details>
<summary>More scoring screens</summary>

![Skull King bids](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/skull-king-mobile.png)

![Flip 7 hand entry](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/flip7-mobile.png)

![Farkle dice and banking](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/farkle-desktop.png)

![Time’s Up timer and teams](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/times-up-mobile.png)

</details>

## Find an earlier match

The match list has one search field for the game, players or teams, plus a status filter. Saved option badges distinguish configurations such as 301/501 darts or 5000/10000. Use **Resume** for resumable matches and **View** for completed/cancelled results. Deleting a match requires confirmation and removes its local history.

## Back up and restore

In **Settings**, choose **Export JSON** to download a complete backup. Keep a copy outside the browser. Choose **Import JSON** to restore a compatible file. Restore validates references and replays match histories; identical data is idempotent, while conflicting records are refused rather than overwritten.

![Complete JSON backup actions](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/json-backup.png)

Backups can contain nicknames, optional emails and cached avatars. Share them deliberately. Language/device identity stay local to the destination; the backup is not an account or cloud synchronization. See [data and backups](https://github.com/kinouzero/scoretrackrr/wiki/Backups).

## Apply an update

A downloaded update displays **An update is ready**. Choose **Later** to keep playing, or save unfinished input and open **Settings → App updates**.

1. Pause or finish running games and let any JSON transfer finish.
2. Close other Scoretrackrr tabs/windows.
3. Choose **Install and reload**. Saved local data remains available.

![A downloaded PWA update ready to install](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/pwa-update-mobile.png)

Checking/downloading requires the hosting site; an already downloaded update can be installed offline. GitHub release checks in **About** are separate information and do not install the app. An older version without this update interface may initially require closing and reopening all app windows.
