# Security and contact

## Report a security problem

Security problems in Freebeam do not belong in a public issue. GitHub's private reporting is the
way: **Security → Report a vulnerability** on this repository. Every report gets an answer within
14 days.

Useful details: the app version (**Help → About**), the system, the steps taken and what an
attacker could do with it.

## What the app does with data

- It stores everything on the computer: backups, the device database, settings and logs.
- It sends nothing to the project. There is no telemetry and no update check.
- It contacts Logitech's servers only after a sign-in with one's own Logitech account, to fetch
  device data. The app keeps the sign-in token encrypted in its data folder on the computer.
- The Donate button opens Ko-fi in the browser.

## Check a download

Each release lists the SHA-256 checksum of every file. On macOS:

```bash
shasum -a 256 Freebeam-*.dmg
```

On Windows (PowerShell):

```powershell
Get-FileHash .\Freebeam-*.zip -Algorithm SHA256
```

The app is published only on this repository's Releases page and on
[freebeamremote.github.io](https://freebeamremote.github.io), which links there.

## Contact

Bugs, questions and everything else: [GitHub issues](https://github.com/freebeamremote/freebeam/issues).
