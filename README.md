# KClock — Android Clock APK

<p align="center">
  <img src="app_icon.png" width="120" alt="KClock app icon">
</p>

A lightweight Android wrapper around `KClock` (digital clock with progress bars for year/month/week/day/hour/minute). Loads `index.html` locally inside a full-screen WebView — no network needed.

## What it does

- Live clock (`HH:MM:SS`) + date (day, month, year)
- Progress bars + percentage:
  - Year, Month, Week, Day, Hour, Minute
- Immersive fullscreen (hides status + nav bars)
- OLED black theme
- Runs offline — HTML/CSS/JS bundled as `app/src/main/assets/index.html`

## Requirements

- Android Studio (latest stable)
- Android SDK 35 installed (`compileSdk`/`targetSdk`), minSdk 24
- JDK 17 (if building from command line — see below)

## Get the APK

### Option 1: Download from Releases

1. Go to the [Releases](https://github.com/Kahlz/KClock/releases) page
2. Download the latest `.apk` file
3. On Android, enable "Install from unknown sources" and tap the APK to install

### Option 2: Build from source

**Android Studio (recommended):**

1. Clone:
   ```bash
   git clone https://github.com/Kahlz/KClock.git
   cd KClock
   ```
2. Open Android Studio → **File → Open** → select this folder
3. Wait for Gradle sync to finish
4. **Build → Make Project** (or **Build → Build Bundle(s)/APK(s) → Build APK(s)**)
5. Debug APK lands at:
   ```
   app/build/outputs/apk/debug/app-debug.apk
   ```

**Command line (requires JDK 17 + Gradle 8.11+ + Android SDK 35):**

```bash
gradle assembleDebug --no-daemon
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.

Release build:

```bash
gradle assembleRelease --no-daemon
```

→ `app/build/outputs/apk/release/app-release.apk`.

## Customize

| What | Where |
|------|-------|
| Clock HTML | `app/src/main/assets/index.html` (source of truth: root `index.html`, copy after edits) |
| App name | `app/src/main/AndroidManifest.xml` → `android:label` |
| Package name | `app/build.gradle` → `namespace` + `applicationId` (`com.kc.clock`) |
| App icon | `app/src/main/res/mipmap-*/ic_launcher.png` (mdpi…xxxhdpi) |
| Theme color | `app/src/main/res/values/styles.xml` → `windowBackground` etc. |

## GitHub Pages

The `index.html` is also deployed to GitHub Pages via `.github/workflows/pages.yml` (auto-deploys on push to `main`). Enable Pages in repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
