# Security and contact

## Report a security problem

If you find a security problem in Freebeam, please don't open a public issue. Use
GitHub's private reporting instead: **Security → Report a vulnerability** on this repository.
I read every report and answer within 14 days.

Useful details: the app version (**Help → About**), your system, what you did and what an
attacker could do with it.

## What the app does with your data

- It stores everything on your computer: backups, the device database, settings and logs.
- It sends nothing to me. There is no telemetry and no update check.
- It contacts Logitech's servers only when you sign in with your Logitech account in Online
  mode. The app keeps the sign-in token encrypted in its data folder on your computer.
- The Donate button opens Ko-fi in your browser.

## Check your download

Each release lists the SHA-256 checksum of every file. On macOS:

```bash
shasum -a 256 Freebeam-*.dmg
```

On Windows (PowerShell):

```powershell
Get-FileHash .\Freebeam-*.zip -Algorithm SHA256
```

Only download the app from this repository's Releases page.

## Contact

Bugs, questions and everything else: [GitHub issues](https://github.com/freebeamremote/freebeam/issues).
