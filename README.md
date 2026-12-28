# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV Dev 0.25.0 (code 31).**

Enter the code in Downloader, choose Go, and install WKTV Dev.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.25.0/wktv-dev-0.25.0.apk
- Package: live.wktv.player.debug
- Version: 0.25.0-dev / code 31
- APK SHA-256: 8c117484ecc47f0401396d02d67a608e4f03af7fae092230e12e48553bcd9bff

This version has steadier playback (large buffer, quick start, automatic reconnecting), a smaller left bar, a new first page and a shorter setup. Build, unit tests, lint and Android TV emulator tests passed with sample data. It has not been tried on a real ONN or with a real account yet.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/52354363972 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
