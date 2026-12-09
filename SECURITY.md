# Security Policy

## Release-channel security

This public repository distributes IBRAHIM desktop binaries. A malicious or compromised release could affect every user who installs it.

- Keep repository write access limited to trusted maintainers.
- Protect the GitHub account with phishing-resistant MFA/passkeys.
- Use protected release workflows and review changes to signing or publishing logic.
- Store Apple signing and notarization credentials only as encrypted GitHub Actions secrets in the private source repository.
- Never embed GitHub tokens, Apple credentials, backend secrets, or marketplace credentials in the app or release assets.
- Publish only signed and notarized macOS builds.
- Verify the installed application's code-signing identity during updates.

## Reporting

Do not report vulnerabilities in a public issue. Contact the repository owner privately through GitHub.
