# KirinDL Development Release Policy

## Repository roles

- Lanzkila/KirinDL is the Stable source and Stable release repository.
- Lanzkila/KirinDL-Dev is the development source and Pre-release repository.
- Do not use the Dev repository to publish a Stable release.
- Do not modify the Stable release pipeline to publish Dev APKs.

## Version sequence

The Dev release workflow reads `buildSrc/src/main/kotlin/Version.kt` from this repository's own checkout as its Dev base-version source. Keep this Dev-local copy aligned with the Stable base version at the start of a development cycle. Do not read or modify the Stable repository's source path to calculate Dev release numbers.

The Dev workflow reads its trigger only from this repository's `.github/triggers/prerelease.trigger`. It writes permanent versioned notes to this repository's `release-notes/vX.Y.Z-dev-N.md` files. It does not use the Stable repository's release trigger or Stable release-notes directory.

For Stable X.Y.Z, publish:

~~~text
vX.Y.Z-dev-1
vX.Y.Z-dev-2
...
vX.Y.Z-dev-12
~~~

The normal limit is 12 Dev releases per Stable base version. Continue past 12 only when a persistent bug still requires additional fixes and testing. Record the reason in .github/triggers/prerelease.trigger when enabling an extended sequence.

After testing is complete, incorporate the tested source changes into the Stable repository and release the next Stable version. The next development cycle starts from that new Stable version at dev-1.

## Android installation identity

Every Dev APK uses:

- Application ID: `com.kirin.downloader.dev`
- App label: `KirinDL Dev`
- A Dev-only signing keystore, independent from the Stable keystore.
- The normal Release signing configuration with the Dev keystore.

Stable and Dev are separate Android applications. They can be installed side by side and have separate app data. A Dev APK updates only a previously installed Dev APK signed with this same Dev key. It cannot replace or update the Stable application.

The Dev build number is added to the current Stable versionCode. This keeps the Dev sequence ordered while the application ID remains separate from Stable.

## Dev signing secrets

The Dev repository requires exactly two GitHub Actions secrets:

- `KIRIN_DEV_KEYSTORE_BASE64` — one-line Base64 encoding of the Dev JKS keystore.
- `KIRIN_DEV_KEYSTORE_PASSWORD` — the keystore password; the workflow uses the same value as the key password.

The key alias is fixed as `kirindl-dev` inside the workflow. Do not add separate alias or key-password secrets.

The Dev workflow verifies every APK signature and confirms that all ABI variants use the same Dev signing certificate. It does not download, depend on, or compare against the Stable signing certificate.

Keep the JKS private. Never commit the keystore, its Base64 content, or the password to either repository.

## Workflow and assets

- The Dev workflow only publishes GitHub Pre-releases.
- Push trigger: update .github/triggers/prerelease.trigger on the Dev repository's main branch.
- Manual workflow dispatch, when used, always means Pre-release; it has no Stable/Pre-release selector.
- Publish APKs and SHA-256 checksums directly to GitHub Releases.
- Never upload APKs to Actions Artifacts.
- Unit tests, package identity, version name/code and all Dev signing checks must pass before publishing.
