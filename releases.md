# Release desk

**Current status:** [v1.0.2](https://github.com/KotaExE/desktop-buddy/releases/tag/v1.0.2) is the latest published Windows package. It includes the GitHub Releases updater, but automatic replacement has not been verified end to end. The client queries this repository without a token, so it cannot see private releases. Its optional GitHub asset digest check is not publisher-signature verification.

## First real release

1. Set one explicit product version in the build and match the GitHub tag (`vMAJOR.MINOR.PATCH`). Keep the project slug stable even if the character is renamed.
2. Build and test the approved Windows package on a clean profile. Confirm startup, tray exit, update from the previous approved build, settings preservation and rollback. Code-sign the executable and produce signed update metadata before enabling unattended installation.
3. Prepare a **draft** GitHub release with the versioned package and release notes. Include minimum supported Windows version, behavior changes, known issues and a checksum. Keep the prior known-good signed build available for recovery.
4. Explicitly approve opening distribution before publishing. A private GitHub repository restricts its release assets too; never ship a GitHub token inside the desktop application. For a private beta use manual authenticated downloads or design an authenticated delivery service separately.

## Future updater contract

Use versioned release assets, not mutable URLs alone. Use HTTPS and verify a signed manifest anchored to a publisher public key in the application; then verify artifact hash and publisher signature before installing. Treat version, channel, architecture, size, URL and SHA-256 as signed manifest fields. Compare versions semantically, separate stable and prerelease, reject downgrades outside a deliberate recovery process, and test network failure, tampered asset and rollback. Stage and verify the new executable before replacing the old one. Preserve user data outside the install path. Do not fetch or enable an update until all gates above are met.

The checklist above describes what remains before the updater is ready to ship.
