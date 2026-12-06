<div align="center">

<img src="app/src/main/res/drawable/splash_logo.png" width="132" alt="KirinDL Dev logo">

# KirinDL Dev

**Development · Preview · Pre-release**

A separate testing channel for upcoming KirinDL changes. Dev builds are published independently from Stable and are intended for testing before changes are considered for a Stable release.

<p>
  <a href="https://github.com/Lanzkila/KirinDL-Dev/releases"><img src="https://img.shields.io/github/v/release/Lanzkila/KirinDL-Dev?include_prereleases&sort=date&filter=*dev-*&style=for-the-badge&label=Latest%20Dev" alt="Latest Dev release"></a>
  <a href="https://github.com/Lanzkila/KirinDL-Dev/actions/workflows/android_ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Lanzkila/KirinDL-Dev/android_ci.yml?branch=main&style=for-the-badge&label=Android%20CI" alt="Android CI status"></a>
  <a href="https://github.com/Lanzkila/KirinDL"><img src="https://img.shields.io/badge/Stable-KirinDL-0969da?style=for-the-badge" alt="Stable repository"></a>
</p>

[Download Dev builds](https://github.com/Lanzkila/KirinDL-Dev/releases) · [Stable repository](https://github.com/Lanzkila/KirinDL)

</div>

---

## About this repository

`Lanzkila/KirinDL-Dev` is the development and Pre-release repository for KirinDL. It is kept separate from the Stable repository so experimental builds can be installed and tested without replacing the Stable app.

| Channel | Repository | Purpose |
| --- | --- | --- |
| **Stable** | [KirinDL](https://github.com/Lanzkila/KirinDL) | Normal releases for everyday use |
| **Dev** | [KirinDL-Dev](https://github.com/Lanzkila/KirinDL-Dev) | Preview builds, validation and bug testing |

Dev is not a Stable mirror. Changes are tested here first, then selected changes can be carried into the Stable repository.

## Download and install

**[Open the latest Dev Pre-release](https://github.com/Lanzkila/KirinDL-Dev/releases/latest)**

Every successful Dev release is published directly to GitHub Releases. It includes the available APK variants and a `SHA256SUMS.txt` checksum file.

| APK | Intended device |
| --- | --- |
| `universal` | General compatibility; includes supported ABIs |
| `arm64-v8a` | Most modern 64-bit ARM Android devices |
| `armeabi-v7a` | 32-bit ARM Android devices |
| `x86` | 32-bit x86 Android devices and compatible emulators |
| `x86_64` | 64-bit x86 Android devices and compatible emulators |

Choose the matching ABI when known. The Universal APK is the simplest choice when the device architecture is unknown.

### Stable and Dev can be installed together

Dev uses its own Android application identity:

- **Stable package ID:** `com.kirin.downloader`
- **Dev package ID:** `com.kirin.downloader.dev`
- **Dev app label:** `KirinDL Dev`

Stable and Dev are separate apps with separate app data. A Dev APK updates only an existing Dev installation signed with the Dev signing key. It does not replace or update Stable.

## Versioning

The Dev version follows the Stable baseline:

```text
Stable baseline: 3.2.6
Dev releases:    3.2.6-dev-1
                 3.2.6-dev-2
                 3.2.6-dev-3
                 ...
                 3.2.6-dev-12
```

The normal sequence is limited to 12 Dev releases for each Stable baseline. Going beyond `dev-12` is reserved for a persistent bug that still needs additional fixes and testing; the reason must be recorded in `.github/triggers/prerelease.trigger`.

The Dev workflow reads the baseline from this repository's own Gradle version source:

[`buildSrc/src/main/kotlin/Version.kt`](buildSrc/src/main/kotlin/Version.kt)

Keep this Dev copy aligned with the Stable baseline when a new development cycle starts. Do not use the Stable repository's file path as the Dev workflow's version source.

## Release notes

Versioned Dev release notes are stored in:

[`release-notes/`](release-notes/)

Each release uses its own file, for example:

```text
release-notes/
├── README.md
├── v3.2.6-dev-1.md
└── v3.2.6-dev-2.md
```

The release workflow generates the matching note after tests and APK verification, commits it to this repository, and uses it as the GitHub Pre-release description. Stable release notes belong in the Stable repository, not here.

## Build from source

### Requirements

- JDK 21
- Android SDK and the required Android build tools
- Python 3.11
- Git

### Run tests and build Dev APKs

From the repository root:

```bash
# Run the unit tests used by the Android CI workflow.
./gradlew :app:testGenericDebugUnitTest \
  --stacktrace --no-daemon --no-configuration-cache

# Build the Dev Pre-release variant.
./gradlew :app:assembleGenericPrerelease \
  -PkirinPrereleaseNumber=1 \
  -PkirinPrereleaseSuffix=-dev-1 \
  --stacktrace --no-daemon --no-configuration-cache
```

The unit-test task uses the Generic Debug variant because that is the unit-test task registered and verified by this project’s Android CI. The APK itself is built from the separate Generic Pre-release variant.

The release workflow performs the full sequence: tests, Dev APK build, package/version checks, signature verification for all five APK variants, SHA-256 generation, release-note persistence and GitHub Pre-release publication. A failed validation step stops publication.

## Dev signing

The Dev repository uses a dedicated signing keystore. It is independent from the Stable signing key.

Only these two GitHub Actions repository secrets are required:

| Secret | Purpose |
| --- | --- |
| `KIRIN_DEV_KEYSTORE_BASE64` | Base64-encoded Dev JKS keystore |
| `KIRIN_DEV_KEYSTORE_PASSWORD` | Keystore password; also used as the key password |

The alias is fixed as `kirindl-dev` in the workflow. Separate alias and key-password secrets are not required.

The workflow validates the keystore before building and checks that all APK variants use the same Dev signing certificate. Never commit the JKS file, Base64 content, passwords or generated signing properties to this repository.

## Repository map

| Path | Responsibility |
| --- | --- |
| `.github/workflows/android_ci.yml` | Debug unit tests and CI compilation |
| `.github/workflows/kirindl-dev-release.yml` | Dev Pre-release build, verification and publication |
| `.github/triggers/prerelease.trigger` | Intentional push trigger for a Dev Pre-release |
| `buildSrc/src/main/kotlin/Version.kt` | Dev-local base version |
| `release-notes/` | Permanent, versioned Dev release notes |
| `DEV-RELEASES.md` | Dev versioning, signing and release policy |
| `roadmap.txt` | Work status and release checklist |

## Project links

- [Latest Dev Pre-release](https://github.com/Lanzkila/KirinDL-Dev/releases/latest)
- [All Dev releases](https://github.com/Lanzkila/KirinDL-Dev/releases)
- [GitHub Actions](https://github.com/Lanzkila/KirinDL-Dev/actions)
- [Issue tracker](https://github.com/Lanzkila/KirinDL-Dev/issues)
- [Stable source repository](https://github.com/Lanzkila/KirinDL)

## License

KirinDL Dev follows the source lineage and license of the Stable project. See [LICENSE](LICENSE) for the applicable license text.
