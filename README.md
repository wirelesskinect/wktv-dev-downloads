# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV Dev 0.5.3 (code 9).**

Enter the code in Downloader, choose Go, and install WKTV Dev.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.5.3/wktv-dev-0.5.3.apk
- Package: live.wktv.player.debug
- Version: 0.5.3-dev / code 9
- APK SHA-256: 95e6a63b3caa3b021276830337e2ddf79759cf0ae2d436deb3de3ccf85c7a7c2

This version addresses the observed Android HTTP media-policy error 2007 for the exact server reported on the owner's ONN. Build, unit tests, lint and all 14 Android emulator tests passed. Real ONN picture and sound still require verification. For the separate All channels size limit, choose a smaller category when testing.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/52187472848 . Earlier notes saying this code serves the initial build are superseded. The previous installer is retained as wktv-dev-previous-950955140.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Development signing is not yet stable: an earlier Dev install signed by another CI key can reject an update. Removing WKTV Dev deletes its saved account/lists; do not remove production WKTV or TiviMate.
