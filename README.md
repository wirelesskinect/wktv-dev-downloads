# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV 0.32.0 (code 38).**

Enter the code in Downloader, choose Go, and install WKTV.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.32.0/wktv-dev-0.32.0.apk
- Package: live.wktv.player.debug
- Version: 0.32.0 / code 38
- APK SHA-256: a2c4393898c9a70ccfb552b84ae230beeff28523810f2abc4588061f600625db

This version is named WKTV on the TV. It is otherwise the same as 0.31.0, which says why signing in fails. Build, unit tests, lint and the emulator tests for the name and logo passed with sample data; the full emulator suite last passed on 0.31.0. It has not been tried on a real ONN or with a real account yet.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/52676796524 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
