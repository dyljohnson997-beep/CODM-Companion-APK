# CODM Companion Overlay

A small, independent Android screen overlay with a draggable floating button and adjustable cyan crosshair. It does not modify Call of Duty: Mobile, read game memory, automate aiming, or change game data.

## Requirements

- Android Studio with Android SDK Platform 35, or
- Java 17, Gradle 8.9, and Android SDK Platform 35 / Build Tools 35.0.0.
- Minimum Android version: Android 8.0 (API 26).

## Build locally

Open this folder in Android Studio and let Gradle sync. Then choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

Or, with Gradle 8.9 and Android SDK installed:

```bash
gradle --no-daemon assembleDebug
```

The debug APK is written to:

`app/build/outputs/apk/debug/app-debug.apk`

## Build automatically in GitHub Actions

This project includes `.github/workflows/android.yml`.

1. Create a new GitHub repository.
2. Upload the contents of this project folder to the repository's `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build CODM Companion APK**, then **Run workflow** (a push to `main` also triggers a build).
5. When the run finishes, open it and download the `CODM-Companion-debug-APK` artifact.

GitHub Actions installs Java, Gradle, and the Android SDK build dependencies in its runner and builds the debug APK. The artifact is available for 14 days.

## Install and use

1. Install the APK on your Android phone.
2. Open CODM Companion Overlay.
3. Tap **Allow overlay permission** and enable display over other apps.
4. Return to the app and tap **Start floating crosshair**.
5. Drag the floating cyan plus button. Tap it to open the settings panel.
6. Adjust size, line thickness, and opacity, or hide the crosshair.

Android may show a persistent notification while the overlay service is running. Use **Stop overlay** in the app to remove the floating controls.

## Notes

- The overlay requires the Android "Display over other apps" permission.
- This is an unsigned debug build intended for personal testing. It is not a Play Store release.
- Some games or device manufacturers may restrict overlays. The overlay is visual only and does not provide aim assistance or interact with game controls.
