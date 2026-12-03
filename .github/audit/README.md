# KirinDL Dev CI and Release Workflow

Repository: `Lanzkila/KirinDL-Dev`

Android CI workflow: `.github/workflows/android_ci.yml`

Dev release workflow: `.github/workflows/kirindl-dev-release.yml`

Dev release trigger: `.github/triggers/prerelease.trigger`

## Repository boundaries

- `Lanzkila/KirinDL-Dev` owns Dev source, Dev version sequencing, Dev release notes, Dev APK builds, and GitHub Pre-releases.
- `Lanzkila/KirinDL` owns Stable source and Stable releases.
- Do not place the Dev trigger or Dev release workflow in the Stable repository.
- The Dev workflow reads `buildSrc/src/main/kotlin/Version.kt` from this Dev repository checkout. It does not fetch the Stable repository's source version file or Stable release-notes directory.
- The only intentional Stable-repository read during Dev publication is downloading the latest Stable Universal APK to compare signing-certificate fingerprints. The Dev release is blocked if the fingerprints differ.

## CI and release duties

- `android_ci.yml` checks the Dev source on pushes, pull requests, and manual runs. It runs tests and a Generic Debug compile; it does not publish APKs.
- `kirindl-dev-release.yml` is the only Dev APK publication workflow.
- The release workflow can run manually, or when this repository's `.github/triggers/prerelease.trigger` is deliberately updated on `main`.
- The Dev workflow publishes only `vX.Y.Z-dev-N` GitHub Pre-releases. It has no Stable channel selector.
- Dev versions normally run from `dev-1` through `dev-12`. Any extension beyond `dev-12` requires a persistent-bug reason recorded in the Dev trigger.

## Signing

The four Actions secrets in this repository must match the Stable repository exactly:
`KIRIN_KEYSTORE_BASE64`, `KIRIN_KEYSTORE_PASSWORD`, `KIRIN_KEY_ALIAS`, and `KIRIN_KEY_PASSWORD`.

The workflow compares the Dev APK signing certificate with the latest Stable APK before publishing. Missing secrets or a certificate mismatch must block publication.

## Safety

- Do not edit the Dev trigger unless the next Dev release is intended.
- Do not put APK binaries in Actions artifacts; signed APKs and checksums are attached directly to the Dev GitHub Pre-release.
- Do not let the Dev workflow publish or promote a Stable release.
