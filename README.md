# Orpheus AI

Flutter wrapper app for a local Gradio / AI web interface (default: `http://127.0.0.1:7860`).

Gold + dark theme, AdMob banner support, and basic error handling.

## Features
- Full-screen WebView of your local AI engine
- Banner image + branded AppBar
- Google Mobile Ads (test unit included)
- Loading indicator + friendly error screen when the server is unreachable
- Reload button

## Quick Start

1. Make sure you have Flutter installed (`flutter doctor`).

2. From the project root:
```bash
flutter pub get
```

3. (Optional) Generate launcher icons:
```bash
flutter pub run flutter_launcher_icons
```

4. Start your Gradio / local server on port 7860.

5. Run the app:
```bash
# Android emulator / connected device
flutter run

# Chrome (web)
flutter run -d chrome
```

### Important notes about the URL

- `127.0.0.1:7860` only works on the same machine (desktop / emulator with port forwarding).
- On a **physical Android device**, change the URL in `lib/main.dart` to your computer’s local IP, e.g. `http://192.168.1.42:7860`.
- You can also use `adb reverse tcp:7860 tcp:7860` to forward the port from the device to the host.

## Configuration

| Item | Location | Notes |
|------|----------|-------|
| Server URL | `lib/main.dart` → `defaultUrl` | Change to your Gradio address |
| AdMob Banner | `lib/main.dart` → `adUnitId` | Replace test ID for production |
| AdMob App ID | `android/.../AndroidManifest.xml` | Replace test ID for production |
| Banner image | `assets/banner.jpg` | 1200×300 recommended |
| App icon | `assets/icon.jpg` | 1024×1024 recommended |

## Assets

Placeholder images are included. Replace them with your own:

- `assets/banner.jpg`
- `assets/icon.jpg`

Then re-run the launcher icon generator if needed.

## Build for release

```bash
flutter build apk --release
# or
flutter build appbundle --release
```

Remember to replace the test AdMob IDs before publishing.

