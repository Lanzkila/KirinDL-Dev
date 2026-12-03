# KirinDL Development Release Policy

## Repository roles

- Lanzkila/KirinDL is the Stable source and Stable release repository.
- Lanzkila/KirinDL-Dev is the development source and Pre-release repository.
- Do not use the Dev repository to publish a Stable release.
- Do not modify the Stable release pipeline to publish Dev APKs.

## Version sequence

The Dev release workflow reads `buildSrc/src/main/kotlin/Version.kt` from this repository's own checkout as its Dev base-version source. Keep this Dev-local copy aligned with the Stable base version at the start of a development cycle. Do not read or modify the Stable repository's source path to calculate Dev release numbers.

The Dev workflow reads its trigger only from this repository's `.github/triggers/prerelease.trigger`. It does not use the Stable repository's release trigger or Stable release-notes directory.

For Stable X.Y.Z, publish:

~~~text
vX.Y.Z-dev-1
vX.Y.Z-dev-2
...
vX.Y.Z-dev-12
~~~

The normal limit is 12 Dev releases per Stable base version. Continue past 12 only when a persistent bug still requires additional fixes and testing. Record the reason in .github/triggers/prerelease.trigger when enabling an extended sequence.

After testing is complete, incorporate the tested source changes into the Stable repository and release the next Stable version. The next development cycle starts from that new Stable version at dev-1.

## Android installation compatibility

Every Dev APK must retain:

- Application ID: com.kirin.downloader
- The exact same release keystore, key alias, store password and key password as Stable.
- The normal Release signing configuration.
- The same app data namespace and package identity as Stable.

Only the version name and version code distinguish Dev builds. Never add an application ID suffix, rename the package, or generate a separate Dev signing key.

The Dev build number is added to the current Stable versionCode. This makes each Dev build newer than the Stable baseline while ensuring the next patch Stable release can supersede the Dev series.

## Signing secrets

The Dev repository must contain the same four GitHub Actions secrets as the Stable repository:

- KIRIN_KEYSTORE_BASE64
- KIRIN_KEYSTORE_PASSWORD
- KIRIN_KEY_ALIAS
- KIRIN_KEY_PASSWORD

The release workflow independently verifies that the Dev signing certificate matches the latest published Stable APK. Missing secrets or a certificate mismatch must stop publication.

## Workflow and assets

- The Dev workflow only publishes GitHub Pre-releases.
- Push trigger: update .github/triggers/prerelease.trigger on the Dev repository's main branch.
- Manual workflow dispatch, when used, always means Pre-release; it has no Stable/Pre-release selector.
- Publish APKs and SHA-256 checksums directly to GitHub Releases.
- Never upload APKs to Actions Artifacts.
- Unit tests, package identity, version name/code and signing certificate checks must pass before publishing.
