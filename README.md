# JamesTerm

Android ARM64 test build based on [Horus 1.2.2](https://github.com/scarif-labs/horus/tree/02d6fdd495c3d1959054ac4f9200a7fe5ce6edaa). This repository contains the build recipe. It fetches the pinned source and native submodules on the GitHub runner.

- Package ID `app.jamesterm.mobile` with its own launcher icon and name.
- Android 7 or newer, ARM64. On first launch, set a password and allow the Alpine environment to download. No separate Termux installation is required.
- The Alpine shell and agent integrations come from Horus. Some screens retain upstream naming. This build does not add Debian.

## Get the APK

Open [Actions](https://github.com/jameshazra31-dev/JamesTerm/actions), select a successful **JamesTerm APK** run and download **JamesTerm-arm64**. Extract the ZIP. The installable file is `JamesTerm-arm64.apk`. The archive includes its SHA-256 checksum and the Horus license.

Each test build uses a temporary signing key. A later build cannot update an installation signed by an earlier key. Back up important terminal files before uninstalling an older build. Use a persistent signing key before distributing production updates.

## Source and notices

Horus is copyright 2026 0x1379, MIT licensed. See the [license](https://github.com/scarif-labs/horus/blob/02d6fdd495c3d1959054ac4f9200a7fe5ce6edaa/LICENSE) and [third-party source and licenses](https://github.com/scarif-labs/horus/tree/02d6fdd495c3d1959054ac4f9200a7fe5ce6edaa#readme). The upstream runtime, including PRoot, retains its own licenses.
