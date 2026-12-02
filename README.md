<div align="center">

<img src="app/src/main/res/drawable/splash_logo.png" width="142" alt="KirinDL Logo">

# KirinDL Dev

### Development • Preview • Testing

Development builds of **KirinDL**, maintained separately from the Stable repository.

[![Stable repository](https://img.shields.io/badge/Stable-KirinDL-06599d?style=flat-square)](https://github.com/Lanzkila/KirinDL)
[![Pre-release](https://img.shields.io/github/v/release/Lanzkila/KirinDL-Dev?include_prereleases&sort=date&filter=*dev-*&style=flat-square&label=Pre-release&labelColor=2c2c47&color=1c1c39)](https://github.com/Lanzkila/KirinDL-Dev/releases)

</div>

## Development releases

This repository is dedicated to KirinDL Pre-release builds. Stable releases remain in [Lanzkila/KirinDL](https://github.com/Lanzkila/KirinDL).

- Release tags follow vX.Y.Z-dev-N, starting from the current Stable version.
- The normal series is limited to dev-1 through dev-12.
- Builds beyond dev-12 are reserved for persistent bugs that still need testing.
- Each Dev build uses the same Android application ID and release signing certificate as Stable.
- Dev APKs are published directly to GitHub Pre-releases. APKs are not uploaded as Actions artifacts.

## Important: signing compatibility

To allow a Dev APK to update the Stable app, this repository must use the **exact same signing keystore** as the Stable repository.

Before the first build, add these four Actions repository secrets under **Settings → Secrets and variables → Actions**. Copy the values from the Stable repository without generating a new key:

- KIRIN_KEYSTORE_BASE64
- KIRIN_KEYSTORE_PASSWORD
- KIRIN_KEY_ALIAS
- KIRIN_KEY_PASSWORD

The release workflow downloads the latest Stable APK and compares its signing certificate digest with the Dev APK before publishing. A mismatch stops the release.

## Install and update

- Dev builds use package com.kirin.downloader, the same as Stable.
- Install a Dev build over Stable to test it.
- When testing is complete, install the next Stable version. Stable versionCode must be higher than the latest Dev versionCode.
- Do not publish a Dev APK with a different package ID or signing certificate.

## Releases

[Download the latest Pre-release](https://github.com/Lanzkila/KirinDL-Dev/releases/latest)

Supported APK variants:

- Universal
- arm64-v8a
- armeabi-v7a
- x86
- x86_64

Each release includes SHA-256 checksums.

## Build

~~~bash
./gradlew testGenericReleaseUnitTest --stacktrace --no-daemon --no-configuration-cache
./gradlew assembleGenericPrerelease \
  -PkirinPrereleaseNumber=1 \
  -PkirinPrereleaseSuffix=-dev-1 \
  --stacktrace --no-daemon --no-configuration-cache
~~~

## Source and license

KirinDL Dev follows the same source lineage and license as [KirinDL](https://github.com/Lanzkila/KirinDL). See LICENSE for the full license text.
