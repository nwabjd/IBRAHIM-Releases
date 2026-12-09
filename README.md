# IBRAHIM Releases

This public repository is the binary-release channel for the IBRAHIM desktop application. The canonical source repository remains private: [nwabjd/IBRAHIM](https://github.com/nwabjd/IBRAHIM). Do not mirror application source code here.

## Current distribution model
- Initial target: unsigned, non-notarized macOS Apple Silicon (arm64) DMG. No paid Apple Developer Program membership or Developer ID Application certificate is available for this project.
- macOS Gatekeeper may block first launch. Users must use a per-app approval flow if they choose to proceed. Never disable Gatekeeper globally.
- The app checks the public `manifest.json` at this repository's root. The schema is [releases/manifest.schema.json](releases/manifest.schema.json).
- The installed app downloads only from the official GitHub Releases URL and verifies the DMG SHA-256 before revealing it in Finder. Installation remains a manual replacement; there is no silent unsigned updater.
- The Lenovo Ubuntu host remains the private backend/database source of truth. No backend URL, API token, database or credentials belong in this public repository.

## Publishing a release
Do not publish until the private source commit has passed CI, the Apple Silicon DMG has been built and mounted/verified, and a clean-install test has passed against the private backend.

Attach the unsigned DMG and a SHA-256 checksum to a GitHub Release. Then publish a root-level `manifest.json` with exactly these fields:
```json
{
  "version": "0.1.0",
  "channel": "stable",
  "platform": "darwin",
  "architecture": "arm64",
  "minimumMacOS": "13.0",
  "releasePage": "https://github.com/nwabjd/IBRAHIM-Releases/releases/tag/v0.1.0",
  "downloadUrl": "https://github.com/nwabjd/IBRAHIM-Releases/releases/download/v0.1.0/IBRAHIM-0.1.0-mac-arm64-unsigned.dmg",
  "sha256": "REPLACE_WITH_THE_ACTUAL_64_CHARACTER_SHA256",
  "releaseNotesUrl": "https://github.com/nwabjd/IBRAHIM-Releases/releases/tag/v0.1.0"
}
```

The example is documentation only, not a live manifest. Never publish placeholder hashes or URLs. The manifest must point to the exact uploaded file and its independently checked SHA-256.

## Security
Repository write access is equivalent to permission to publish application updates. Protect the GitHub account with strong MFA/passkeys, restrict write access, and review release changes. Never upload source archives, environment files, API keys, database files, signing private keys or provisioning credentials.
