# WKTV Dev downloads

Development test build for ONN / Android TV and compatible Android devices.

**Downloader code: 9374720 — now serves WKTV Dev 0.5.4 (code 10).**

Enter the code in Downloader, choose Go, and install WKTV Dev.

- Short link: https://aftv.news/9374720
- Current installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-20261227/wktv-dev.apk
- Versioned installer: https://github.com/wirelesskinect/wktv-dev-downloads/releases/download/dev-0.5.4/wktv-dev-0.5.4.apk
- Package: live.wktv.player.debug
- Version: 0.5.4-dev / code 10
- APK SHA-256: 60a32553534789775810255ae7236b8c1c569178cf65b248795c02393fe7d1ea

This version lets you type any Xtream server address and allows HTTP video from any host when the provider address itself is HTTP. An HTTPS provider never falls back to HTTP. Build, unit tests, lint and Android TV emulator tests passed. Real ONN picture and sound still require verification. For the separate All channels size limit, choose a smaller category when testing.

The versioned download and current-installer alias were downloaded and checksum-verified, and the Downloader code destination was verified in https://github.com/wirelesskinect/wktv-dev-downloads/actions/runs/52197618182 . Earlier notes saying this code serves the initial build are superseded. Previous installers are retained as wktv-dev-previous-*.apk in the original release.

This is a separate development application. Enter your own authorized account on-device; no credentials are bundled. Optional remembered sign-in uses Android Keystore storage. Development signing is not yet stable: 0.5.4 has a different signing key from 0.5.3, so remove the earlier WKTV Dev before installing it. Removing WKTV Dev deletes its saved account/lists; do not remove production WKTV or TiviMate.
