# Ration Store — Android App

Native Android WebView app for the **Ration Store Stock Management System** (all 5 stores: Dhasambail, Kothalam, Murukalnatham, Gundankadu, Chinnavartampatti).

## Install the ready-made APK (no Android Studio needed)

1. Copy `ration-store.apk` (from `downloads/ration-store.apk` on the computer, or download it from `http://<computer-ip>:8000/download.html`) to the phone.
2. Tap the APK on the phone → allow **Install unknown apps** if asked → **Install**.
3. If Play Protect warns about an unknown developer, tap **More details → Install anyway**.
4. Open **Ration Store** from the home screen.

> Do **not** try to install `ration-store-android-project.zip` on the phone — it is source code, not an app. Android will show "There was a problem parsing the package" for it.

## Modes

- **Offline Mode (default):** Loads the bundled copy of the app inside `app/src/main/assets/www/` and saves data locally on the phone.
- **Live SQLite Backend Mode:** Tap the **⋮** menu → **Server URL** and enter your computer's server address (for example `http://192.168.1.10:8000`) started with:
  ```bash
  HOST=0.0.0.0 python3 server.py
  ```
- **Print / Save PDF:** Tap **⋮ → Print / PDF** from any screen (best on the Reports tab).

## Build from source

Requirements: JDK 17 and Android SDK Platform 34 + Build-Tools 34 (`ANDROID_HOME` or `android-app/local.properties` with `sdk.dir=...`).

```bash
cd android-app
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Or open the `android-app` folder in Android Studio and use **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
