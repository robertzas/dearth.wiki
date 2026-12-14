# Updating

Every push to Dearth's `main` branch that passes its checks becomes a
[release](https://github.com/robertzas/dearth/releases) named
`v<major>.<minor>.<run>`. The Hub and the apps update themselves from there.

## The Hub

The Hub looks for a new release every hour.
**Settings → Updates** shows its version, and a grown-up taps **Update the
Hub**, or picks **Nightly** (3–5 am) or **Right away**. The compose file
runs a [Watchtower](https://github.com/nicholas-fedor/watchtower) beside
the Hub that does nothing until the Hub asks it. Then it pulls the image
and recreates the Hub's container with the same settings and data, and
displays reconnect by themselves. A Hub set up from an older
`compose.yml` can't update itself yet. Bring it up to date once:

```bash
curl -fsSLO https://raw.githubusercontent.com/robertzas/dearth/main/compose.yml
openssl rand -hex 32 > dearth_update_token
docker compose pull && docker compose up -d
```

A Hub without Docker reports new releases but can't install them: unpack the
new archive over the old one ([Install the Hub](Install-the-Hub#without-docker)).

## The Android app

The Android app updates itself from the
[latest release](https://github.com/robertzas/dearth/releases/latest).
It looks every four hours, and **Settings → Updates** shows a newer build
with an **Install** button (grown-ups only). A frame whose own network ADB
is open (the JT215M) installs without asking and comes back by itself a
few seconds later; there you can also choose **Nightly** (during the night
hours) or **When idle** (while the photo frame or the night clock is up). Every release has passed
the tests, the end-to-end suite and a web performance check against the
release before it, so a display that installs by itself takes the newest.
It never installs while a kitchen timer is counting down. Other devices
show Android's "install this update?" screen; the first time, Android asks
you to allow Dearth to install apps.

Running [`tool/deploy_frame.sh`](Wall-display) again also updates Dearth. An APK can only update the
installed Dearth if both are signed with the same key (see [Android signing](Building-from-source#android-signing)). When they aren't, `--replace` uninstalls Dearth first. That resets
Dearth's data on the device, so pair it again afterwards. A `--build`
keeps the installed build's number, so it replaces a newer release in
place; being a local build, it doesn't update itself until a grown-up
installs a release from Settings.

## Other platforms

The web app comes from the Hub, so it updates with the Hub (reload the
page). Desktop builds (Linux, Windows, macOS) and iOS don't update
themselves yet: download the new build from the
[latest release](https://github.com/robertzas/dearth/releases/latest).
