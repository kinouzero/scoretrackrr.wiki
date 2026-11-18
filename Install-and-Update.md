# Install and update Scoretrackrr

Before installing the PWA, the website must be reachable over HTTPS from your phone. If the site is not hosted yet, start with [website installation](https://github.com/kinouzero/scoretrackrr/wiki/Hosting). If someone hosts it for you, use the HTTPS address they provide.

## Install on iPhone or iPad

1. Open the Scoretrackrr website in **Safari** while connected to the internet.
2. Wait for the app to finish loading.
3. Open **Share**, then choose **Add to Home Screen**.
4. Confirm the name and add the icon.
5. Open Scoretrackrr from the new icon.

## Install on Android

1. Open the Scoretrackrr website in a browser that supports installation, such as Chrome.
2. Wait for the app to finish loading.
3. Tap **Install app** in the Scoretrackrr header, then confirm in the browser prompt. If the button is unavailable, use **Install app** or **Add to Home screen** in the browser menu.
4. Open the new icon.

Menu wording can vary by browser and device. The app needs a secure HTTPS address for installation. A plain HTTP address on another computer's local network may open as a page without providing full offline-app behavior.

## Play without a connection

Before taking the app somewhere offline, open it once while connected. Then try opening **Games**, **Settings** and a saved match in airplane mode.

Scoring, players, teams, match history and JSON backups work offline after the files have downloaded. Gravatar refreshes, release checks and publisher rule links still need a connection.

## Install an update

When new files are ready, Scoretrackrr shows an update notice. Choose **Later** if you want to keep playing.

To install it:

1. Save unfinished input and pause or finish your running game.
2. Let any backup import/export finish.
3. Close other Scoretrackrr tabs and windows.
4. Open **Settings → App updates** and choose **Install and reload**.

Saved matches, players and teams remain on the device. Downloading an update needs a connection; an update already downloaded can be installed offline. Checking a GitHub release in **About** is informational and does not install the app.

![Update ready to install](https://raw.githubusercontent.com/wiki/kinouzero/scoretrackrr/images/pwa-update-mobile.png)

## If installation or updates do not work

- Check that the website address begins with `https://` and that the browser accepts its certificate.
- Reopen the app online and allow the download to finish.
- Close other tabs using Scoretrackrr, then check again in Settings.
- An older version without the update screen may need all app windows closed and reopened once.
- Export a [backup](https://github.com/kinouzero/scoretrackrr/wiki/Backups) before clearing browser data or reinstalling. Those actions can remove local games.

Installation, background behavior and browser storage limits depend on the actual phone and browser. The app does not guarantee sound or continuous activity while the screen is locked.
