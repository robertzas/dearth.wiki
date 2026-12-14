# Install the Hub

The Hub is a small Dart server in a Docker container. It keeps the
household's data, pairs the displays, syncs them over one WebSocket, runs
the integrations (weather, calendars, photos, recipes) and serves the web
app. It needs no inbound access from the internet.

## With Docker

```bash
mkdir dearth && cd dearth
curl -fsSLO https://raw.githubusercontent.com/robertzas/dearth/main/compose.yml
curl -fsSL -o .env https://raw.githubusercontent.com/robertzas/dearth/main/.env.example
$EDITOR .env                          # admin password, time zone, folders
openssl rand -hex 32 > dearth_key     # encrypts stored integration secrets: back it up
openssl rand -hex 32 > dearth_update_token   # lets the Hub ask its updater for a new version
docker compose up -d
```

Open `http://<hub>:8080`. The Hub serves the web app itself, and computers
and phones can install it as an app of its own: **Settings → Screen & sound
→ Install Dearth** says how in each browser. Chrome and Edge install only
from an `https://` address (a reverse proxy or tunnel in front of the Hub,
see `DEARTH_PUBLIC_URL` in [Hub configuration](Hub-configuration)); Safari
adds it to the Dock or the Home Screen from any address. Each display pairs once:

1. Choose **Connect to a Hub** and enter the Hub's address.
2. Name the display and pick its role: kitchen, kid's room, entry or
   personal.
3. Approve the code it shows. Use another paired device (**Settings → Hub
   & devices**), the admin password, or `docker compose exec dearth
   /app/bin/dearth_hub approve <CODE>`.

To skip step 3, create a one-time enrollment code in **Settings → Hub &
devices → Add a display with a code**, or run `/app/bin/dearth_hub enroll`
in the container.

Next: [Hub configuration](Hub-configuration) for every setting in `.env`, and
[Backups](Backups) to give the nightly backups a home off the Hub's disk.
The Hub updates itself through the updater in `compose.yml` ([Updating](Updating)).

## Without Docker

The `dearth-hub-…-<os>-<arch>` archives in each release contain the Hub
binary and the web app:

```bash
tar -xzf dearth-hub-…-linux-x64.tar.gz -C /opt/dearth
DEARTH_DATA_DIR=/var/lib/dearth DEARTH_ADMIN_PASSWORD=… /opt/dearth/bin/dearth_hub serve
```

This Hub can tell you about new releases but can't install them: update
it by unpacking the new archive the same way.
