# Who can see my information?

Anyone who opens the same copy of Scoretrackrr on your device can see its players and matches. You can play with nicknames alone. No email or account is required.

## What stays on the device?

Your browser stores profiles, teams, scores, match history and preferences. The website doesn't keep a second copy of your scores. A person using another phone won't see them unless you give them a [backup](https://github.com/kinouzero/scoretrackrr/wiki/Backups).

Deleting a profile removes its current email and photo. Older matches can still show the name and picture saved when you played. Files you've already exported stay wherever you saved them.

## When does the app connect to another service?

| Action | What happens |
| --- | --- |
| Open or update the app | Your device requests the app's files from the website. |
| Save or refresh a profile with an email | Gravatar, a profile photo service, receives a code calculated from the address to look up a photo. Leave the address blank to skip this. |
| Show a saved photo | The app uses the copy already on the device. |
| Check releases in **About** | The app asks GitHub about public releases. It doesn't send your match history. |
| Tap a rulebook link | Your browser opens the publisher's website. The rules inside a match also work offline. |
| Connect a GranBoard | The browser communicates directly with the board or uses your site's [local relay](https://github.com/kinouzero/scoretrackrr/wiki/Darts#use-a-granboard-3s) for hits and lights. |

## Sharing a backup or asking for help

A JSON backup can include emails, names and photos. Keep the file somewhere private. When [reporting a problem](https://github.com/kinouzero/scoretrackrr/issues), use made-up names and hide any personal details in screenshots. Never attach a real backup or a password to a public report.
