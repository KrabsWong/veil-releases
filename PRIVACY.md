# Privacy Policy

*Last updated: December 21, 2026*

Veil is designed to be privacy-first. **Veil does not collect, store, transmit, or sell any personal data.**

## 1. Zero Data Collection

Veil contains **no analytics, no telemetry, no crash reporters, no advertising SDKs, and no user accounts**. We do not collect:

- Screenshots, clipboard contents, or exported files
- Usage statistics, feature events, or keystrokes
- Device identifiers, IP addresses, or system profiles
- Personal or contact information

## 2. 100% Local Processing

All core features run strictly on your Mac:

- Screen capture, window detection, and vector annotations happen locally in memory.
- Anti-depix privacy redaction (`safemosaic-rs`) processes pixels locally using a cryptographically secure RNG (`ChaCha20`).
- Exports are written only to the destination folder you choose.

## 3. System Permissions

- **Screen Recording**: Required by macOS solely to capture screen regions and windows locally. Captured images are never uploaded anywhere.
- **Launch at Login** (optional): Managed by macOS `SMAppService` only when you enable it in Preferences.

## 4. Network Activity (Updates Only)

The **only** network request Veil ever makes is checking for app updates via [Sparkle](https://sparkle-project.org/):

- Requests `appcast.xml` and EdDSA-signed update archives from `https://github.com/KrabsWong/veil-releases`.
- Does not send any personal or device-identifying telemetry.
- You can disable automatic update checks at any time in **Preferences → About Veil**.
- Note: GitHub may process standard HTTP request metadata (such as your IP address) under [GitHub's Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement) when serving update files.

## 5. Local Storage

Your preferences, toolbar layout, and custom shortcuts are stored locally on your Mac in standard macOS `UserDefaults`. Uninstalling Veil removes the app; you may remove preferences manually if desired.
