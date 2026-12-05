<!--
Template for a GitHub release. Copy it into the release text and fill in the brackets.
Title: Freebeam [VERSION]
Tag:   v[VERSION]
Leave "Set as a pre-release" unticked for a normal release: the website is built from the
newest full release. Say "beta" in the text.
Attach the three files, each with the version in its name, and nothing else:
  Freebeam-[VERSION]-macOS-arm64.dmg
  Freebeam-[VERSION]-macOS-x86_64.dmg
  Freebeam-[VERSION]-Windows-x64.zip
After publishing, run site-src/build.py (it reads the new release and updates the site and the
README links), then copy site/ and public-release/README.md to the public repos.
-->

## Freebeam [VERSION]

[One or two sentences: what changed for the user in this release.]

### New
- [feature]

### Fixed
- [fix]

### Waiting for a hardware test
- [feature that is in the app but locked until it ran on a real remote]

### Downloads

| System | File |
|---|---|
| macOS 12+, Apple Silicon | `Freebeam-[VERSION]-macOS-arm64.dmg` |
| macOS 12+, Intel | `Freebeam-[VERSION]-macOS-x86_64.dmg` |
| Windows 10/11, 64-bit | `Freebeam-[VERSION]-Windows-x64.zip` |

The same files without the version in the name are attached as well; the checksums are the same.

Freebeam is not signed by Apple or Microsoft.
[How to open it the first time](https://github.com/freebeamremote/freebeam#install).

**Make a backup of your remote before your first sync.**

### SHA-256

```text
[checksum]  Freebeam-[VERSION]-macOS-arm64.dmg
[checksum]  Freebeam-[VERSION]-macOS-x86_64.dmg
[checksum]  Freebeam-[VERSION]-Windows-x64.zip
```

Donations on [Ko-fi](https://ko-fi.com/knutwurst) buy further Logitech Harmony models for testing.
Not affiliated with Logitech.
