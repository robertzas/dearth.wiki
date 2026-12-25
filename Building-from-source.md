# Building from source

You need **Flutter 3.50.3** (Dart 3.14), **Git LFS**, and Node.js 26 LTS with
Chrome for the end-to-end suite. Docker and the Android SDK are optional.

```bash
git lfs install && git clone https://github.com/robertzas/dearth && cd dearth
tool/check.sh                                  # pub get, codegen, analyze, every unit test
tool/dev_hub.sh                                # a local Hub with demo data
cd apps/dearth_app && flutter run -d chrome    # or -d linux, or an Android device
```

| Task | Command |
|---|---|
| Quality gate (must stay green) | `tool/check.sh` (`--fast` skips codegen) |
| Regenerate drift code after editing `tables.dart` | `tool/codegen.sh` |
| Web E2E: Playwright at 4 viewports against a test Hub | `tool/e2e.sh` (`SKIP_BUILD=1` reuses the web build) |
| Build every target this machine can | `tool/build_all.sh` (`--hub-image` also builds the Docker image) |
| Web app, as the Hub serves it | `tool/build_web.sh` |
| What the web app is built with (sqlite3.wasm, drift worker, emoji fonts) | `tool/web_assets.sh` (`build_web.sh` runs it) |
| App icons from the SVG source | `tool/icons/make_icons.sh` |
| Set up, check or update an Android wall display | `tool/deploy_frame.sh <ip>` (`--check` changes nothing) |
| Performance of a web build against a release, in a frame-like throttled Chrome (CI runs it on every push; the release waits for it) | `tool/web_perf.sh` (`--base <tag>`, `--base-dir <dir>`, `--new-dir <dir>`) |
| Performance on a real display, against its baseline (unattended: resets a display joined to a Hub and rejoins it, ends in a report) | `tool/perf_gate.sh <ip>` (`--update-baseline`, `--only <scenario>`, `--soak <min>`, `--no-reset`) |

Every push to `main` runs the gate and the E2E suite and builds every
platform: Android, web, Linux, Windows, Hub binaries and a multi-arch Hub
image on GHCR (macOS and iOS are switched off since 2026-12-22, when GitHub
had no runners free for them). It then publishes a release
`v<major>.<minor>.<run>`, a semantic version whose patch is the CI run
number; bump major or minor in `apps/dearth_app/pubspec.yaml`
([workflow](https://github.com/robertzas/dearth/blob/main/.github/workflows/build.yml)).
A push that changes only documentation (Markdown, `docs/`, `skills/`) runs
none of this and publishes nothing.

## Android signing

An Android app only updates in place when the new APK
is signed with the same key as the installed one. Without a release key,
each CI run signs with a throwaway debug key, so every release has to be
installed from scratch. To fix that, create one key and keep it, and its
password, outside the repository (back both up):

```bash
keytool -genkeypair -keystore ~/.config/dearth/android-release.jks -storetype PKCS12 \
  -alias dearth -keyalg RSA -keysize 4096 -validity 36500 -dname "CN=Dearth"
```

Local builds (release and profile, so `tool/perf_gate.sh` can install over
a release) read it from `apps/dearth_app/android/key.properties`, which
git ignores. Set `storeFile` (the keystore's path), `storePassword`,
`keyAlias=dearth` and `keyPassword`. CI reads four repository secrets:

| Secret | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | `base64 -w0 android-release.jks` |
| `ANDROID_KEYSTORE_PASSWORD` | the keystore password |
| `ANDROID_KEY_ALIAS` | `dearth` |
| `ANDROID_KEY_PASSWORD` | the key password |

Devices that have a differently signed Dearth installed need one last
`tool/deploy_frame.sh <ip> --replace`, which resets Dearth's data on them.

Read [`AGENTS.md`](https://github.com/robertzas/dearth/blob/main/AGENTS.md) before changing code. It covers the layout
and the rules that keep the codebase coherent.

## Architecture

```
            ┌──────────── Hub (Dart, Docker) ────────────┐
            │ sync authority · pairing · blobs · jobs    │
 Google ────┤ integrations: weather, calendars, photos   │
 Open-Meteo─┤ admin API · serves the web app             │
            └───────▲───────────────▲───────────────▲────┘
       WebSocket ops│               │               │
            ┌───────┴──────┐ ┌──────┴─────┐ ┌───────┴──────┐
            │ wall display │ │   tablet   │ │ phone / web  │
            │  (Android)   │ │            │ │              │
            │ SQLite + ops │ │SQLite + ops│ │ SQLite (wasm)│
            └──────────────┘ └────────────┘ └──────────────┘
```

Each device keeps the whole household in a local SQLite database, so
screens render from local data and keep working offline. Writes become
field-level operations stamped with a hybrid logical clock. The Hub orders
and relays them, and conflicts resolve as last-writer-wins per field
(SPEC §8).

| Package | Role |
|---|---|
| `packages/dearth_core` | Pure Dart: schema, sync engine, calendar, recipes, kids, weather and solar logic |
| `packages/dearth_integrations` | Provider adapters (weather, Google, ICS, photos, recipes, music) tested against fixtures |
| `packages/dearth_ui` | The design system: tokens, themes, display classes, scaling, components and charts |
| `hub/dearth_hub` | The Hub server |
| `apps/dearth_app` | The Flutter app for every platform |
| `e2e/` | The Playwright suite |
