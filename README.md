# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV 0.37.0 (code 44).**

Enter the code in Downloader, choose Go, and install WKTV.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.37.0/wktv-dev-0.37.0.apk
- Package: live.wktv.player.debug
- Version: 0.37.0 / code 44
- APK SHA-256: 52a2ea089d0ba48888aad250382a32fe47f738a78c5805065e4733dde5d095a4

New in this version: phones, folds and tablets (channel list with what is on now, swipes, full-screen player); steadier on televisions with little memory; an optional "Fix volume" that may help when volume buttons do nothing. Build, unit tests, lint and emulator tests passed with sample data. It has not been tried on a real ONN, Fire TV, phone, fold or account.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/53240069205 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
