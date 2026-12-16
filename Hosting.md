# Set up the Scoretrackrr website

**Do you already have a link from the person hosting the game?** Open it on your phone and [add the app to your Home Screen](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update). Only the person running the website needs this page.

The simplest installation uses Docker Compose. You'll need a computer running Docker with Compose, and a way to give the site an HTTPS address that your phone can reach. You can also [use a static website host](#option-2-static-hosting). The GranBoard relay is optional.

## Option 1: Docker Compose

### 1. Download and start the site

1. Open the [latest release](https://github.com/kinouzero/scoretrackrr/releases/latest). Under **Assets**, download the Compose archive. For v0.2.0 the file is `scoretrackrr-compose-v0.2.0.tar.gz`.
2. Extract it into an empty folder. Open a terminal in the folder containing `compose.yaml`.
3. Run these commands in order.

```sh
docker compose pull
docker compose up -d --no-build
docker compose ps
```

Open **http://127.0.0.1:8090** on that computer. You should see the home page and the `app` service should become healthy. The container includes its own health check. Scores stay in each browser, so there's no database to install.

| If you need to… | Use |
| --- | --- |
| Find out why the page won't load | `docker compose logs --tail=50 app` |
| Try a different port on this computer | `SCORETRACKRR_PORT=8095 docker compose up -d --no-build` |
| Keep the new port for later | Save `SCORETRACKRR_PORT=8095` in `.env` next to `compose.yaml` |
| Stop the web-only installation | `docker compose down` |

### 2. Give the site an HTTPS address

`127.0.0.1` always means the device you're using. On a phone it points back to the phone. Give players a working HTTPS address instead.

Use your hosting panel or a reverse proxy, a service that forwards requests from your website address to the container. Compose doesn't set up the address or certificate. You can use a domain supplied by your host.

| Setting | Value |
| --- | --- |
| Website address | For example, `https://scores.example.com`. Replace this with your own address. |
| Destination when the proxy runs directly on the host | `http://127.0.0.1:8090` or the port you chose |
| Destination when the proxy shares the Docker network | `http://app:8080` |
| Certificate | Valid and trusted by the phone |
| Path | `/` at the root of the site |

Keep the default local binding unless your network requires a different `SCORETRACKRR_BIND_ADDRESS`. Changing the binding doesn't enable HTTPS. Keep HTTPS active because the web container requests it for one day after a secure visit.

Preserve the site's cache headers. Permanent caching of HTML, `service-worker.js` or `_app/version.json` can prevent updates.

### 3. Check the installation

Open the HTTPS address on the phone and try **Games** and **Settings**. If the browser shows a certificate warning, fix the certificate before sharing the link. Then [install and test offline use](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update#test-it-before-leaving-home).

## Update the hosted site

Download the new Compose archive and extract it in the same folder. Keep your `.env` file. If you manually pinned images, update their tags too. Run the two start commands again.

```sh
docker compose pull
docker compose up -d --no-build
```

If you use the relay, use the [two-file commands below](#start-both-services) instead. The site can be briefly unavailable. Keep its address unchanged so people can see their existing matches. Ask players to [make a backup](https://github.com/kinouzero/scoretrackrr/wiki/Backups) before changing addresses.

Publishing a release on GitHub doesn't update this computer. Once the new site is running, players can [install the update](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update#install-an-update).

## Optional GranBoard relay for iPhone

Chrome on Android can use Bluetooth directly. For iPhone or iPad, the relay connects a computer near the board to the phone over local Wi-Fi. Both methods can use the same site.

**Before you start**, use Linux or a Raspberry Pi with Bluetooth LE, BlueZ and the system D-Bus socket at `/run/dbus/system_bus_socket`. Docker Desktop on macOS and Windows doesn't provide this setup.

### Configure the relay

1. Turn on the board and disconnect other apps from it. On Linux, run `bluetoothctl scan on`, note the board's Bluetooth address and stop scanning.
2. Configure the HTTPS proxy to overwrite `X-Real-IP` with the connecting client's address. For an Nginx edge proxy, use `proxy_set_header X-Real-IP $remote_addr;`. Disable buffering and caching for `/api/granboard/`. Keep the app's HTTP port and the relay private. [Nginx client address handling](https://nginx.org/en/docs/http/ngx_http_realip_module.html)
3. Copy the settings from `docker/granboard/.env.example` into `.env` beside `compose.yaml`. Keep any existing local settings.

| Setting | What to enter |
| --- | --- |
| `GRANBOARD_ADDRESS` | Bluetooth address from step 1 |
| `GRANBOARD_TRUSTED_PROXY` | Proxy service name on the shared Docker network or exact source IP seen by the app |
| `GRANBOARD_LAN_CIDR` | Allowed local phone network, for example `192.168.1.0/24` |
| `GRANBOARD_UID` and `GRANBOARD_GID` | Only change if the Linux BlueZ account uses IDs other than 1000 |
| `GRANBOARD_HOST` | Only for a renamed relay. Use its Docker hostname or alias alone. The default is `granboard` on internal port 8081. |

Use a private network with trusted services. A proxy forwarding to a published host port may appear as the Docker gateway. If upgrading from a code-based installation, remove `GRANBOARD_PAIRING_CODE` and update both images.

### Start both services

```sh
docker compose -f compose.yaml -f compose.granboard.yaml pull
docker compose -f compose.yaml -f compose.granboard.yaml up -d --no-build
```

Join the allowed Wi-Fi network. Open **X01** or **Cricket**, start a match and [connect via relay](https://github.com/kinouzero/scoretrackrr/wiki/Darts#use-a-granboard-3s). The relay opens Bluetooth on demand and serves one browser at a time.

### Troubleshoot the connection

| Symptom | Check |
| --- | --- |
| No relay button or a 403 at `/api/granboard/status` | Verify the trusted proxy and allowed network in the app container. Check that the proxy sees the phone's local address. |
| A tunnel hides the phone's address | Use local DNS to send Wi-Fi users to the local HTTPS proxy for the same hostname. |
| The proxy moved | The app checks its service name every 10 seconds. Until it resolves again, new relay requests are denied. Allow time for DNS caches. |
| Relay available, board unavailable | Disconnect the other phone. Check the board address and run `docker compose -f compose.yaml -f compose.granboard.yaml logs --tail=50 granboard`. |

To remove the relay, stop the `granboard` service with both files and restart the app using only `compose.yaml`.

The release defaults to GitHub Container Registry. To use Docker Hub for v0.2.0, set `SCORETRACKRR_IMAGE=docker.io/kinouzero/scoretrackrr:0.2.0` and `GRANBOARD_IMAGE=docker.io/kinouzero/scoretrackrr:granboard-0.2.0`. Keep both versions aligned with the release.

## Option 2: Static hosting

You can use any static host that serves the app over HTTPS. Building from source requires **Node.js 26.13.0** and **pnpm 12.21.0**.

```sh
git clone --recurse-submodules https://github.com/kinouzero/scoretrackrr.git
cd scoretrackrr
pnpm install --frozen-lockfile
pnpm build
```

Publish the **contents of `build/`** at the root of the HTTPS site. Configure directory indexes so `/games/` serves `games/index.html`. No application server or SPA fallback is needed. Keep JavaScript, CSS and manifest MIME types correct, and revalidate the worker and version metadata. Hashed files under `_app/immutable/` can use long immutable caching.

The host serves files only. Users' players, teams and matches remain in their own browser. Keep the same hostname and port across updates. [Export a backup](https://github.com/kinouzero/scoretrackrr/wiki/Backups) before changing that address.

[Check the installation](#3-check-the-installation) · [Phone instructions](https://github.com/kinouzero/scoretrackrr/wiki/Install-and-Update)
