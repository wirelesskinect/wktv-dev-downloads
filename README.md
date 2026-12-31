# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV 0.34.0 (code 40).**

Enter the code in Downloader, choose Go, and install WKTV.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.34.0/wktv-dev-0.34.0.apk
- Package: live.wktv.player.debug
- Version: 0.34.0 / code 40
- APK SHA-256: ac5bf0206d4cf018c19a4e5a3da4ab66cc70f3e1e3244bd71434854d8b179c2b

New in this version: a new Home with your name, channel, movie and series counts, days left and a playlist update button; series and movie pages that fill the screen, with episodes as pictures or a list; Live TV with a suggested show and its artwork; coming back to the same place; three buffer sizes; catch-up; locks for movies and series. Build, unit tests, lint and emulator tests passed with sample data. It has not been tried on a real ONN, phone or account.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/53036530353 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Remove a WKTV Dev older than 0.24.0 before installing: it has a different signing key. Removing it deletes its saved account and lists. From 0.24.0 on, test versions install over each other. Do not remove production WKTV or TiviMate.
