# IBRAHIM Releases

This is the **public binary-release channel** for the IBRAHIM desktop application.

The canonical source repository is private: [nwabjd/IBRAHIM](https://github.com/nwabjd/IBRAHIM). Do not mirror application source code here.

## What belongs here

Each production GitHub Release may contain only:
- A signed and notarized macOS Apple Silicon (arm64) disk image: `IBRAHIM-<version>-arm64.dmg`
- The electron-builder macOS update manifest: `latest-mac.yml`
- Any update blockmap assets referenced by that manifest
- Release notes describing user-visible changes, fixes, and upgrade notes

The updater will be configured to check this repository's GitHub Releases. It must never require a GitHub token embedded in the installed application.

## Release requirements

Do not publish a production release until all of the following are true:

1. The source commit has passed the private repository's CI checks and release validation.
2. The macOS app is built for Apple Silicon and signed with the approved Developer ID Application identity.
3. The app is notarized by Apple and the stapled result is verified.
4. The update manifest and all referenced assets are attached to the same GitHub Release.
5. The installed app's updater validates the macOS code signature before applying an update.
6. A clean-install and in-place-update test has passed on a supported macOS device.

## Current status

This repository is a release-channel scaffold only. No installable app, signed DMG, update manifest, or production release has been published yet.

## Security

Repository write access is equivalent to permission to publish application updates. Protect the GitHub account with strong MFA/passkeys, keep write access restricted, and review release workflow changes. Never upload source archives, environment files, API keys, database files, signing private keys, or provisioning credentials.
