# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV 0.35.0 (code 42).**

Enter the code in Downloader, choose Go, and install WKTV.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.35.0/wktv-dev-0.35.0.apk
- Package: live.wktv.player.debug
- Version: 0.35.0 / code 42
- APK SHA-256: 321223f67ed9039a54949d00b52fc0040033c44a949300c560060f0101ef38da

New in this version: channels without a guide are filled from the same channel under another name; "Fix guide" in Live TV; a TV guide section in Settings with time correction, a second guide link and an update button; finding subtitles online. Build, unit tests, lint and emulator tests passed with sample data. It has not been tried on a real ONN, phone or account, nor with a real provider's guide.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/53049900388 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
