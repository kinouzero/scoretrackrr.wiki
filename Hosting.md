# Install and host the Scoretrackrr website

To install Scoretrackrr as a PWA on a phone, first host the website at an HTTPS address the phone can reach. This guide sets up the site; [phone installation](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update) comes afterward.

## Option 1: Docker Compose

You need Git, Docker Engine and Docker Compose on the computer or server that will host the app.

### Download and start

```sh
git clone --recurse-submodules https://github.com/kinouzero/scoretrackrr.git
cd scoretrackrr
docker compose up -d --build
```

On that computer, open **http://127.0.0.1:8090**. Check that the home page loads. Docker builds the app and serves its static files; there is no database service to configure.

The image includes its own health check, so Docker reports container health with either Compose or `docker run`. It checks the local web server every 30 seconds, with a five-second timeout and startup grace period, and marks the container unhealthy after three consecutive failures.

Useful commands:

```sh
docker compose ps
docker compose logs --tail=50 app
docker compose down
```

The last command stops this stack. It does not remove players or matches: those are stored in each user's browser, not in the container.

### Change the local port

The default port is 8090. To use 8095 instead:

```sh
SCORETRACKRR_PORT=8095 docker compose up -d --build
```

The site is bound to the server's loopback interface by default. This is suitable for a reverse proxy running on the same host. `SCORETRACKRR_BIND_ADDRESS` changes that interface when needed; changing it alone does not enable HTTPS.

### Make it accessible over HTTPS

Use your reverse proxy or hosting control panel to configure:

| Setting | Value |
| --- | --- |
| Public address | Your chosen HTTPS address, for example `https://scores.example.com` |
| Upstream on the Docker host | `http://127.0.0.1:8090` |
| Certificate | A valid certificate trusted by the phone's browser |
| Site path | `/`, at the root of that address |

If the proxy is another container, connect it to the Scoretrackrr Compose network and use `http://app:8080` as the upstream. Its own `127.0.0.1` does not point to the Scoretrackrr container.

Forward the whole site and preserve its cache headers. Do not add permanent caching for HTML, `service-worker.js` or `_app/version.json`; that can prevent update detection. The Compose file does not create DNS records, certificates or a public domain for you.

A purchased domain is not required if your host supplies a suitable HTTPS address. An address such as `http://192.168.x.x:8090` may open on the phone, but plain LAN HTTP does not provide the secure context needed for full PWA behavior.

### Update the hosted site

After a new version is available:

```sh
git pull --ff-only origin master
docker compose up -d --build
```

Use the same public address so existing browser data stays accessible. The single container may be briefly unavailable while it is replaced. Installed apps download new files from this host and ask the user before applying the update; publishing a GitHub release alone does not update your server.

## Option 2: Static hosting

You can use any static host that serves the app over HTTPS. Building from source requires **Node.js 26.13.0** and **pnpm 12.21.0**.

```sh
git clone --recurse-submodules https://github.com/kinouzero/scoretrackrr.git
cd scoretrackrr
pnpm install --frozen-lockfile
pnpm build
```

Publish the **contents of `build/`** at the root of the HTTPS site. Configure directory indexes so `/games/` serves `games/index.html`; no application server or SPA fallback is needed. Keep JavaScript, CSS and manifest MIME types correct, and revalidate the worker and version metadata. Hashed files under `_app/immutable/` can use long immutable caching.

The host serves files only. Users' players, teams and matches remain in their own browser. Keep the same hostname and port across updates; [export a backup](https://github.com/kinouzero/scoretrackrr/wiki/Backups) before changing that address.

## Check the installation

1. Open the public HTTPS address on the phone and wait for loading to finish.
2. Check that Games and Settings open correctly.
3. Follow [Install on iPhone or Android](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update).
4. Reopen the installed app in airplane mode and check a saved match.

If the phone cannot reach the HTTPS site, finish the hosting, DNS/certificate or proxy setup before attempting PWA installation.
