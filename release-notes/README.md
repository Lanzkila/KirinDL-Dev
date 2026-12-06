# KirinDL Dev Release Notes

This folder stores permanent, versioned release notes for Dev Pre-releases.

Each Dev version uses this naming convention:

```text
v3.2.6-dev-1 -> release-notes/v3.2.6-dev-1.md
v3.2.6-dev-2 -> release-notes/v3.2.6-dev-2.md
```

The Dev release workflow generates the matching note after unit tests and APK signing checks pass, commits it to this repository, and uses the same file as the GitHub Pre-release description.

Do not put Stable release notes in this folder. Never store keystores, passwords, Base64 secrets, or other signing material here.
