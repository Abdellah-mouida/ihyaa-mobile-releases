# Ihyaa Mobile — Public Releases

Official public Android APK distribution and update metadata repository for **Ihyaa Mobile** (`com.ihyaa.mobile`).

## Latest Release Download

- **Latest Release Page**: https://github.com/Abdellah-mouida/ihyaa-mobile-releases/releases/latest
- **Public Metadata Endpoint (HTTPS)**: `https://raw.githubusercontent.com/Abdellah-mouida/ihyaa-mobile-releases/main/release-metadata.json`

## Verifying the APK

Every release includes:
- `ihyaa-mobile-vX.Y.Z.apk` — Signed Android release APK
- `ihyaa-mobile-vX.Y.Z.apk.sha256` — SHA-256 checksum
- `release-metadata.json` — Structured release metadata and bilingual (`en` / `ar`) release notes

To verify a downloaded APK checksum locally:

```bash
sha256sum -c ihyaa-mobile-vX.Y.Z.apk.sha256
```

To verify the Android signing certificate (`CN=Abdellah Mouida`, SHA-1 `26:75:E5:DA:98:7B:FA:B3:30:DF:81:AA:30:82:D2:3A:52:15:A5:64`):

```bash
apksigner verify --print-certs ihyaa-mobile-vX.Y.Z.apk
```

## Installing on Android

1. Download `ihyaa-mobile-vX.Y.Z.apk` directly on your Android device (or use Ihyaa Mobile's built-in automatic updater).
2. If prompted, enable **Install unknown apps** for your browser or Ihyaa Mobile in Android Settings.
3. Confirm the Android package installer prompt to upgrade while keeping your signed-in data intact.

> **Note:** Source code for Ihyaa Mobile is maintained in a separate private repository. This repository distributes signed binary releases and public update metadata only.
