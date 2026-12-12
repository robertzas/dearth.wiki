# Hub configuration

The Hub reads its settings from the environment; with Docker that's the
`.env` file beside `compose.yml` (start from
[`.env.example`](https://github.com/robertzas/dearth/blob/main/.env.example)).
Restart the Hub after a change: `docker compose up -d`.

| Variable | Default | Purpose |
|---|---|---|
| `DEARTH_PUBLIC_URL` | (none) | Optional. The Hub's public HTTPS origin behind a reverse proxy or tunnel, for one-tap Google sign-in and instant Google Calendar updates. Google works without it (see [Google Calendar](Google-Calendar)). Placeholder addresses such as `https://dearth.example.com` are ignored. |
| `DEARTH_LAN_URLS` | (none) | Extra origins allowed to call the API, e.g. `http://10.0.1.20:8080`. |
| `DEARTH_ADMIN_PASSWORD` | generated | If unset, a password is generated and printed once in the log. `dearth_hub reset-admin` prints a new one. |
| `TZ` | `UTC` | The household time zone on first start. You can change it later in the app. |
| `DEARTH_PHOTO_DIRS`, `DEARTH_MUSIC_DIRS` | (none) | Folders the Hub may read. Compose mounts `DEARTH_PHOTO_FOLDER` and `DEARTH_MUSIC_FOLDER` there read-only. |
| `DEARTH_SECRET_KEY_FILE` | `<data>/secret.key` | The key that encrypts integration secrets. |
| `DEARTH_DATA_DIR` | `./data` (`/data` in Docker) | The database, blobs and backups. |
| `DEARTH_BACKUP_COPY_DIR` | (none) | A folder on another machine (a mounted NAS share) that gets a copy of every nightly backup and of the photos and recordings. See [Backups](Backups). |
| `DEARTH_PORT`, `DEARTH_HOST` | `8080`, `0.0.0.0` | Where the Hub listens. |
| `DEARTH_CONTACT` | `dearth-hub` | The contact sent in the NWS User-Agent (their API asks for one). |
| `DEARTH_LOG_LEVEL` | `info` | `fine`, `info`, `warning` or `severe`. |

Everything else (the household, its time zone and location, integrations
and their keys) is set in the app under **Settings**, from a display in
grown-up mode. Integration secrets are stored encrypted with the key in
`DEARTH_SECRET_KEY_FILE` (`dearth_key` in Docker): keep a copy of it
([Backups](Backups)).
