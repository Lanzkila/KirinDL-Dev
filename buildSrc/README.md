# Dev version source

The Dev release base version is maintained in:

`src/main/kotlin/Version.kt`

The file is part of the Gradle build logic and provides the app's base version. Keep the Dev copy aligned with the Stable baseline.

Do not add `-dev-N` to `currentVersion`. The Dev release workflow calculates the sequence and applies the suffix through the `prerelease` build type.
