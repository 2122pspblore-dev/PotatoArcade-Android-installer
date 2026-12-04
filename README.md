# Potato Arcade

An offline-first Android arcade collection with 22 original mini-game implementations.

## Features
- 22 games in one app
- No network permission and no remote assets
- Touch-friendly controls
- Local score totals saved using browser localStorage inside Android WebView
- Android 8.0+ (API 26)

## Build an APK
Open this folder in Android Studio and let Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

Or use GitHub Actions:
1. Create a GitHub repository and upload this project.
2. Open the **Actions** tab.
3. Run **Build Potato Arcade APK** (or push to `main`).
4. Download the `PotatoArcade-debug-apk` artifact from the completed workflow.

The resulting debug APK is installable for testing. For public distribution, create a signed release APK in Android Studio.

## Notes
This is an initial playable build. Games are lightweight original recreations, not licensed copies of commercial releases. Scores and basic progress are stored locally on the device.
