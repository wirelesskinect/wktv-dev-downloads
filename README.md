# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV 0.36.0 (code 43).**

Enter the code in Downloader, choose Go, and install WKTV.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.36.0/wktv-dev-0.36.0.apk
- Package: live.wktv.player.debug
- Version: 0.36.0 / code 43
- APK SHA-256: 48c8f3b43cc663b5be5f830979a0f98a29889800f56c214038fd8b28f37a9f78

New in this version: city and temperature on Home in plain text; Movies and Series open faster after the first visit; a smaller installer; Android 7.1 and later. Build, unit tests, lint and emulator tests passed with sample data. It has not been tried on a real ONN, Fire TV Stick, phone or account.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/53070541785 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
