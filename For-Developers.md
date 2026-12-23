# For Developers

EVP Media is free and open source. Developers are invited to fix problems, add features, improve translations, and keep it open source and free for everyone.

## Architecture in one paragraph

The whole player is **one self-contained HTML file** (`web/index.html`, about 1.2 MB, ~9,800 lines). The desktop app (Electron), Android app, and iOS app are thin shells that embed the same file, so features stay identical everywhere. Playback uses the device/browser decoders; settings and per-file memory live in local storage; heavy libraries (HLS/DASH, Whisper auto-captions) lazy-load only when used. There is no analytics, no account, and no server.

## Project layout

```text
web/       single-file web version (the whole player UI)
desktop/   Electron shell + electron-builder config
android/   Android shell embedding the web player
ios/       SwiftUI WKWebView app embedding the web player
harmonyos/  planned native HarmonyOS version — see its README
docs/      user guide and documentation
assets/    logo, banner and social preview image
packaging/ winget / scoop / Homebrew manifests
bucket/    Scoop bucket manifest
```

## Build from source

### Desktop (Windows / macOS / Linux)

```bash
cd desktop
npm install
npm start            # run in development
npm run dist:win     # Windows NSIS installer
npm run dist:linux   # Linux AppImage + deb
npm run dist:mac     # macOS build (run on a Mac)
```

### Android

Open `android/` in Android Studio, or:

```bash
cd android
./gradlew assembleDebug
```

Requires JDK 17 and the Android SDK (API 34).

### iOS

Open `ios/EVPMedia/EVPMedia.xcodeproj` in Xcode on a Mac, select your team (a free personal team works), and run on your iPhone. Details in `ios/README.md`.

## Known issues / honest state of the source

These were found by auditing the published source; fixing them is a great first contribution:

- **Android libmpv source missing:** release notes describe a libmpv+FFmpeg APK (GPL-3.0-or-later), but the published Android source is a WebView shell with no libmpv dependency or `NOTICES.txt`. Either publish the real Android engine source (GPL obligation if the binary ships) or correct the claims.
- **CI build workflow:** the README references `.github/workflows/build.yml`, but only manual DMG/IPA repackaging workflows were found in the audited tree; the iPhone IPA workflow was failing and no IPA shipped in v0.02.
- **Missing build inputs:** Android Gradle wrapper, desktop icons (`icon.png/.ico/.icns`), iOS `AppIcon-1024.png` are absent from the main tree (some exist only in the nested old zip).
- **Version skew:** docs/packaging say 0.02 while player/shells say 1.0/1.0.0 in places.
- **Broken references:** `altstore-source.json`, `build-ios-ipa.yml`, `social-preview.png`, `NOTICES.txt` referenced but not in the audited tree; Android VIEW intent declared but not handled, so "Open with" likely does not work.
- **HarmonyOS:** planned native version; the older HarmonyOS devices may run the Android APK.
- **Nested `EVP-Media-github.zip`** bloats the repo and risks editing the wrong copy.
- Real UI screenshots are still needed for README/website (no fake screenshots).

## Roadmap highlights

- Finish first release files for all platforms; add real screenshots after device testing.
- Android: proper release signing. macOS: proper `.dmg`. iPhone: native app with photo-library permission. HarmonyOS NEXT: native version.
- Better codec support, more translations, better library tools, more accessibility (larger text, easier controls).

See `ROADMAP.md`, `CONTRIBUTING.md`, `TESTING.md`, `SUPPORT.md` and `SECURITY.md` in the repository.

## Help test

The creator, Mohammad Arafat, only has a Windows computer and earns nothing from this free app, so volunteer testers make a real difference. Try EVP Media on Windows, macOS, Linux, Android, iPhone or HarmonyOS and report: device, system version, which file you downloaded, what worked, what failed, and a screenshot if you can. Please do not upload private videos.

## License

MIT — Copyright (c) 2026 Mohammad Arafat. The Android binary includes libmpv + FFmpeg and is distributed under GPL-3.0-or-later; all other builds remain MIT.
