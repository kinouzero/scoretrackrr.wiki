# Save and restore your data

Your players, teams and matches are kept on the device and browser you use. There is no account or automatic cloud copy. Keep a backup if you want to preserve them.

## Make a backup

1. Open **Settings**.
2. Choose **Export JSON**.
3. Save the downloaded file somewhere outside the browser, such as your files folder or a location you back up.

The JSON file includes saved players, teams, match settings and score histories. It may contain names, optional email addresses and cached profile pictures. Share it carefully.

![Backup and restore controls](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/json-backup.png)

## Restore a backup

1. Open Scoretrackrr in the destination browser.
2. Open **Settings → Import JSON**.
3. Select a compatible backup file and wait for the result.
4. Check your players and matches after the import.

Import adds missing data and accepts identical records without duplicating them. If a saved record conflicts with a different version already on the destination, the app refuses it rather than overwriting it silently. A rejected import leaves your existing data in place.

Do not edit score totals in the backup by hand. The app checks the recorded match history when restoring it.

## What does not transfer

Language, device identity, favorite setups, display preferences and unfinished input remain local preferences. A backup is not live synchronization: changes made later on another device do not appear automatically.

## When to back up

- Before clearing browser or website data.
- Before uninstalling or changing browsers.
- Before moving to a different website address.
- After games you want to keep.

App updates preserve saved data, but the browser or operating system can clear its own storage. Using another hostname, port or browser profile can also open a separate set of records.

The current import limit is **20 MiB per file**. There is no CSV export, individual-match export or separate game-import feature. A complete JSON backup is the supported way to move saved application data.
