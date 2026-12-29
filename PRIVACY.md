# GameZ — Privacy

GameZ is designed as a local, offline-first gaming utility. Your data stays on your device.

## What GameZ does NOT collect

- No accounts and no sign-in.
- No analytics, tracking, crash reporting, or advertising SDKs.
- No collection or upload of personal data, identifiers, gameplay footage, recordings, screenshots, or device telemetry.
- No access to contacts, photos, camera, or location. Microphone audio is accessed only if you explicitly choose **MIC** or **BOTH** while using the local Screen Recorder.

## Data stored on your device

All settings, per-game profiles, session history, local engine caches, and any user-initiated screen recordings or screenshots are stored strictly on your device and never leave it.

## Network access

GameZ uses the internet only for:

- Checking for updates and verifying official app integrity against `version.json` and the public GitHub Releases page of `HM-dev3/GameZ`.
- Opening links that you explicitly tap (GitHub, social profiles, Buy Me a Coffee).

## Permissions explained

- **Display over other apps**: renders smooth frames, the overlay, HUD, crosshair, and edge beacon above games.
- **Notifications**: shows the active engine notification, update alerts, and the Wireless Debugging pairing helper.
- **Battery optimization exemption**: keeps your gaming session active while you play.
- **Microphone (optional)**: used strictly when you start a local screen recording with **MIC** or **BOTH** audio enabled.
- **Internet**: update checks, official APK integrity verification, and community links.
- **Wireless Debugging pairing (or Shizuku / PC ADB on Android 10)**: activates GameZ's built-in companion service for silent screen capture, display tuning, and background app cleanup without root. GameZ never patches game files.
- **Query installed apps**: lists launchable apps so you can choose games, booster targets, and hidden apps.

## Screen capture & local recording

- During normal gameplay, screen frames are processed in real time on the GPU exclusively to generate and display smooth frames. Nothing is stored or transmitted automatically.
- Local **screen recordings** and **clean screenshots** are **100% user-initiated** from the Command Dock and saved strictly to your device's local storage. GameZ never uploads recordings or screenshots anywhere.

## Contact

Questions: https://hasibm.com
