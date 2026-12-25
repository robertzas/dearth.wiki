# Try Dearth

Every build has three ways to start on one device, with no server: the
demo, a child's offline Toybox, and a whole household running on that one
device. When you want every screen in the house in sync, [install the Hub](Install-the-Hub).

## The demo (no server needed)

Every build has **Explore the demo** on its welcome screen. It sets up a
sample household on that device alone. Download a build from the
[latest release](https://github.com/robertzas/dearth/releases/latest):

| Platform | File |
|---|---|
| Android tablets and phones | `dearth-…-android-arm64-v8a.apk` |
| 32-bit Android frames | `dearth-…-android-armeabi-v7a.apk` |
| Linux | `dearth-…-linux-x64.tar.gz` (run `./dearth`) |
| Windows | `dearth-…-windows-x64.zip` (run `dearth.exe`) |
| macOS | Not in releases since 2026-12-22. Older ones have `dearth-…-macos.zip` (unsigned: right-click → **Open** the first time) |
| Web | `dearth-…-web.zip`. Serve the folder with any static server, e.g. `python3 -m http.server`, and open `/?demo=1`. |

## Just the Toybox (a kid's tablet, offline)

The welcome screen also offers **Just the Toybox**: enter the child's
name and age, what they call you, and a four-digit grown-up PIN, and the
device becomes that child's Toybox and nothing else. There is no
navigation and no Hub, nothing leaves the device, and it works with no
network at all. The PIN opens the Toybox settings (games, time limits,
levels), and **Settings → Hub & devices → Leave Toybox mode** clears it
for a Hub later. It's the same app and APK as above.

## On its own (no Hub)

**Run it on this device** on the welcome screen (Android, iOS, desktop;
not the web) asks for the household's name, your name and a four-digit
grown-up PIN. The app then runs the Hub itself, inside the app and
reachable only from that device, so calendars, weather, photo albums and
recipe search all work as they do with a Hub at home. Add where you live
in **Settings → Household** for the forecast.

When you set up a Hub later, **Settings → Hub & devices → Move to a Hub**
copies everything there (people, calendars, lists, meals, chores, stars,
photos and pictures) and switches the device over; it needs the Hub's
address and admin password. A display paired with a Hub can go the other
way with **Run this device on its own**, taking a copy. Integration keys
and Google sign-ins don't move: connect them again afterwards.
