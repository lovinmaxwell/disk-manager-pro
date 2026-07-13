# DiskManager Releases

This repository hosts **built release artifacts only** for [DiskManager](https://diskmanager.pro), a macOS disk-cleanup and system-optimizer app.

It is deliberately public and deliberately empty of source code — DiskManager's actual source lives in a separate, private repository. This split exists so the app's auto-updater (`electron-updater`) can check for and download new releases without embedding any GitHub credential in the shipped app: public release metadata needs no authentication, so nothing here can be extracted from an installed copy of the app.

## What's here

Nothing yet — this repo is registered as a git submodule of the main app repo and will receive built artifacts (`.dmg`, `.zip`, `latest-mac.yml`) via `npm run release` (`electron-builder --publish always`) once a signed build exists.

## Contact

Bugs or feedback about DiskManager itself: [feedback@diskmanager.pro](mailto:feedback@diskmanager.pro).
