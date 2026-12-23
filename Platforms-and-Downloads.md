# Platforms and Downloads

Download EVP Media from the [Releases page](https://github.com/Arfat9715/evp-media/releases) or the [official website](https://evp-media.pages.dev/). Only download from these official places.

## Downloads by device

| Your device | File | How to install |
|---|---|---|
| **Windows** | `EVP-Media-Setup.exe` | Double-click. Installs for your user only (no admin needed); creates Desktop and Start Menu shortcuts. SmartScreen: **More info → Run anyway**. |
| **macOS** (Apple Silicon) | `EVP-Media-macOS.zip` | Unzip, drag **EVP Media.app** into Applications. First open: right-click → **Open**. (A zip of the app, not a `.dmg`.) |
| **Linux** (any distro) | `EVP-Media-Linux.AppImage` | `chmod +x EVP-Media-Linux.AppImage`, then run. No installation needed. |
| **Linux** (Ubuntu/Debian) | `EVP-Media-Linux.deb` | `sudo apt install ./EVP-Media-Linux.deb` |
| **Android** | `EVP-Media-Android.apk` | Open the file, allow installs from your browser/file manager once, then allow video permission on first open — your gallery loads automatically by folder. |
| **iPhone / iPad** | `EVP-Media-Web.html` | Open in Safari → **Share → Add to Home Screen**. It then opens like an app. There is no App Store version. |
| **Any device (web)** | `EVP-Media-Web.html` | Open in any modern browser. One single file, no server, no installation. |

Terminal install commands (winget/scoop/Homebrew/apt/dnf) are documented in the repository's `docs/INSTALL-COMMANDS.md`; some package-manager listings may still be pending review — if a command does not work yet, use the direct download above.

## How it works on each platform

The whole player is a single self-contained file (`web/index.html`). The Windows/macOS/Linux app (Electron), the Android app, and the iOS app are small "shells" that wrap that same file, so every platform gets the same features and the same fixes. Your device does the playing with its own decoders, which is why it stays fast.

## Honest limits and unverified items

EVP Media tells you plainly what it can and cannot do:

- **Codecs:** on most platforms playback uses your device/browser decoders. Some MKV/AVI/WMV files and AC3/DTS audio may not decode, even though the file opens and its tracks are listed. MP4 (H.264 + AAC) plays best.
- **Android engine — unverified in source:** the v0.02 release notes say the Android APK includes a real libmpv + FFmpeg engine (51 MB universal APK, GPL-3.0-or-later) for native MKV/MOV/AVI and more. However, the Android source currently published in the repository is a WebView shell without the libmpv dependency, so the APK's engine could not be verified from the published source at the time of writing. Treat the libmpv claim as **pending source publication/verification**.
- **iPhone/iPad:** no signed App Store build, and web apps cannot read your whole file system — use **Add my videos** to pick files. An unsigned IPA / AltStore route is mentioned in the project docs, but no IPA was present in the v0.02 release assets checked, and the IPA build workflow was failing — treat the native iPhone app as **unverified** for now; the web file + Add to Home Screen is the supported way.
- **Unsigned builds:** Windows, macOS and Android release files are not signed with paid certificates, hence first-open warnings. The Android APK is signed with the project release key for direct install.
- **macOS:** current download is a zip of `EVP Media.app` for Apple Silicon, not a `.dmg`; Intel Mac support is not confirmed.
- **HarmonyOS:** planned, not released. Older HarmonyOS phones may run the Android APK (needs testing); HarmonyOS NEXT would need a native version.
- **Performance:** 4K/8K and high-frame-rate smoothness depends on your device's GPU/decoder.
- **Background audio:** in a browser tab, some phones pause audio when the screen locks; installed apps behave better.

## Versions

- **v0.02** (2026-12-23): Android libmpv engine claim (see unverified note above), mobile glass design with folder gallery, 200% volume booster fix, official website.
- **v0.01:** first complete player — dual audio, Fix it, subtitle tools, dialogue boost, per-file memory, Basic/Advanced modes, gestures, 10 languages, privacy by design.

See the repository `CHANGELOG.md` for the full history and `ROADMAP.md` for what is planned next.
