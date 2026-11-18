# Security and privacy

## What stays on your device

Match scores, player profiles, teams and preferences are stored locally. Scoretrackrr has no gameplay backend, remote account or automatic cloud backup. Everyone using the same browser shares that local data; it is not a separate account for each player.

Your browser keeps this data locally; it is not an encrypted vault. JSON exports are not encrypted by the app and can contain names, optional emails and cached avatars. Store and share them deliberately. See [backups](https://github.com/kinouzero/scoretrackrr/wiki/Backups).

## When the app uses the network

| Destination | When | Information sent |
| --- | --- | --- |
| Your app host | First load and update checks/downloads | Requests for static files and version metadata |
| Gravatar | Explicit profile save or refresh with an email | An identifier calculated from your email, rather than your email as plain text |
| GitHub | Explicit release check in About | A fixed public repository request, without player or match data |
| Publisher/federation | You open a rule-source link | The normal external-page request, without a referrer |

Downloaded Gravatar photos are cached locally. Showing a player does not repeatedly fetch the image. Scoring and ordinary offline navigation make no remote gameplay request. Translations, icons and fonts do not require a runtime CDN.

## Checking imported files

When you import a backup, the app checks its contents and recorded score history before saving. Invalid or conflicting data is refused rather than silently replacing a saved match. A failed save must leave the previous saved score intact.

## Updates

Use trusted HTTPS hosting. An app update must finish downloading before it can be offered, and installation requires an explicit Settings action. Saved data is preserved. See [hosting and updates](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update).

Dependency updates are checked with the project's tests and advisory scan. Automated checks cannot guarantee that every vulnerability or browser failure has been discovered.

## Report a problem

Use [GitHub issues](https://github.com/kinouzero/scoretrackrr/issues) for ordinary defects, with reproducible steps and synthetic data. Do not post credentials or personal backups. A dedicated private vulnerability-reporting channel has not been configured in this repository; contact the maintainer before sharing sensitive details publicly.
