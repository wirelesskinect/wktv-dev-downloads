# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV 0.37.1 (code 45).**

Enter the code in Downloader, choose Go, and install WKTV.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.37.1/wktv-dev-0.37.1.apk
- Package: live.wktv.player.debug
- Version: 0.37.1 / code 45
- APK SHA-256: 13c7d034182d9414019c650a9df17ac670b0a5f600587f995ab53fc839cd1257

New in this version: in search, the keyboard's Search or Next key goes to the first result, and scrolling past the search box no longer opens the keyboard. Otherwise the same as 0.37.0. Build, unit tests, lint and emulator tests passed with sample data. It has not been tried on a real ONN, Fire TV, phone, fold or account.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/53268550770 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
