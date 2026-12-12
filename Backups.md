# Backups

Every night at 3:30 (household time) the Hub backs up its database into
`backups/` in its data folder (the `dearth-data` volume in Docker). It
keeps the last 14 nights, plus one a week for the 8 weeks before that.
Once a week it restores the newest backup into a scratch database to
check that it opens and holds the household. **Settings → Hub → Backups**
shows the last backup, the copy, and the last test restore, and has
**Back up now** for before a big change.

**Keep a copy off the Hub's disk.** Backups on the same disk die with it.
Mount a folder from another machine (a NAS share) and point
`DEARTH_BACKUP_COPY_DIR` at it. Each nightly backup goes there, and so does
every photo, drawing and recording the database points at (the blobs):

```bash
# .env
DEARTH_BACKUP_COPY_DIR=/backup-copy
```

```yaml
# compose.yml, under services → dearth → volumes (the commented line there)
      - /mnt/nas/backups/dearth:/backup-copy
```

The Hub runs as user 10001 in its image, so that folder must be writable
for it (`sudo chown 10001 /mnt/nas/backups/dearth`). If the folder is
missing (the share isn't mounted), the Hub reports it and writes nothing.
To keep history elsewhere too (restic, rclone), back up that folder from
the host.

**Keep the key somewhere else.** Integration secrets in the database
(Google sign-in, API keys) are encrypted with `dearth_key`, and the
backups don't include it. Keep a copy in your password manager. Without
it, a restored Hub works, but its integrations need connecting again.

**Restoring** (Docker; the stamp is in the file name):

```bash
docker compose stop dearth
docker compose run --rm --no-deps --user root --entrypoint sh \
  -v /mnt/nas/backups/dearth:/copy dearth -c '
    cp /copy/dearth-nightly-<stamp>.db /data/dearth.db &&
    rm -f /data/dearth.db-wal /data/dearth.db-shm &&
    mkdir -p /data/blobs && cp -rn /copy/blobs/. /data/blobs/ &&
    chown -R 10001:10001 /data'
docker compose start dearth
```

From a backup on the Hub's own disk, copy `/data/backups/dearth-nightly-<stamp>.db`
instead and skip the blobs. Displays notice that the Hub went back and
reload from it. Changes made after the backup are gone. Before every schema
upgrade the Hub also keeps a `dearth-premigration-<stamp>.db`, restored
the same way.
