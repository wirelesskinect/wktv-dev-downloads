# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV Dev 0.28.0 (code 34).**

Enter the code in Downloader, choose Go, and install WKTV Dev.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.28.0/wktv-dev-0.28.0.apk
- Package: live.wktv.player.debug
- Version: 0.28.0-dev / code 34
- APK SHA-256: 38aa29a8b3febba27fac355660c78b82c2218b2a8a3cec262abe51d94a76ef81

This version has a larger phone sign-in code, a VPN option (WireGuard file), import from a TiviMate backup, and fuller copies and backups. Build, unit tests, lint and Android TV emulator tests passed with sample data. It has not been tried on a real ONN or with a real account yet.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/52401998203 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
