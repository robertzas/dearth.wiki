# Wall display (Android kiosk)

[`tool/deploy_frame.sh`](https://github.com/robertzas/dearth/blob/main/tool/deploy_frame.sh) turns an Android tablet or
photo frame into a Dearth wall display over the network. It also rebuilds
one after a factory reset. Your computer needs `adb` (Android
platform-tools), `curl` and `python3`.

```bash
tool/deploy_frame.sh 10.0.1.148 --check    # show what differs; change nothing
tool/deploy_frame.sh 10.0.1.148            # set it up, or bring it up to date
```

It sets up:

- **FreeKiosk** (a pinned release, checked against its SHA-256) as the
  device owner and home app, locked to Dearth. FreeKiosk starts Dearth on
  boot and brings it back if it closes.
- **The way out:** tap the **bottom-right corner 5 times** within 2
  seconds, then enter the PIN, **1234**. FreeKiosk's settings open, and you
  can leave the kiosk from there. Dearth keeps that corner free of
  controls. `--pin`, `--corner` and `--taps` change the gesture.
- **The volume buttons** change the volume. FreeKiosk's "Volume Up 5 times"
  shortcut stays off, because it swallowed every Volume Up press.
- **The display:**
  - Auto-rotate and adaptive brightness are on. Once Dearth runs, it sets
    the brightness itself from the light sensor (Settings → Screen &
    sound).
- **FreeKiosk's REST API**, with a key Dearth gets too: Dearth turns the
  screen off at night through it (Photo frame & night → At night → Screen
  off) and can restart the frame. The key is kept in
  `~/.config/dearth/freekiosk-<ip>.key`. If FreeKiosk already had a key,
  the script tells you to type the new one into FreeKiosk's settings once
  (Advanced → REST API).
  - The screen never sleeps, and there's no lock screen.
  - Android's own screensaver is off (Dearth has its own).
  - Wi-Fi stays on, and Dearth and FreeKiosk are exempt from battery
    optimization.
- **HeliBoard** (a pinned release, checked against its SHA-256; offline,
  with no network permission) as the only keyboard, about a third of the
  screen tall in landscape, with auto-correct and next-word guesses off
  and no toolbar. The stock keyboard replaced typed words with dictionary
  ones and covered half the screen. Its settings need the frame's root
  shell; without one the script says what to set by hand.
- **Dearth**, built for the device's CPU. By default it's the latest
  release; `--apk FILE` installs a particular build, and `--build` builds
  one on your computer.
- **On a Joyhong JT215M frame**, the display density, the system animation
  speed and the vendor apps to disable.

Each step reads the device first and changes only what differs, so you can
run the script again at any time. `--reboot` restarts the device at the
end and checks that Dearth comes back by itself.

**After a factory reset:**

1. On the tablet, join Wi-Fi. Don't add a Google account: Android won't
   take a device owner while any account is signed in.
2. Turn on network debugging. The JT215M does this by itself on port 5555.
   On other tablets, turn on **Developer options → USB debugging**, connect
   a USB cable and run `adb tcpip 5555`.
3. Run `tool/deploy_frame.sh <tablet-ip> --reboot`.
4. On the tablet, pair Dearth with your Hub from its welcome screen.

**Updating Dearth** on a wall display happens by itself: see [Updating](Updating#the-android-app).
Running the script again also brings it up to date.

Vendor frames ship an old System WebView (Chromium 74). Add `--webview` to
upgrade it to Chromium 124; Dearth will need that for YouTube in the music
box.

## Without FreeKiosk: Dearth as the Home app

On a ROM you control (LineageOS, say), you can skip FreeKiosk and make
Dearth itself the Home app. Android then starts Dearth on boot and brings
it back after a crash or an update. There's no lock task and no magic
corner: a grown-up leaves Dearth through **Settings → Screen & sound →
Android settings** (behind the PIN).

With the script, add `--no-kiosk` (it does everything above except
FreeKiosk and its REST API; FreeKiosk must not be installed). The script
also takes a USB serial from `adb devices` instead of an address:

```bash
tool/deploy_frame.sh <tablet-ip or USB serial> --no-kiosk
```

By hand: on the tablet, open Android's **Settings → Apps → Default apps →
Home app** and pick **Dearth**, or press Home once and choose
**Dearth → Always**. Over adb:

```bash
adb shell cmd role add-role-holder android.app.role.HOME app.dearth
```

Without FreeKiosk's REST API, "At night: Screen off" shows a black screen
at the lowest brightness instead of turning the panel off, and Dearth
can't restart the frame.
