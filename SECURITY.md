# Security and contact

## Report a security problem

Security problems in Freebeam do not belong in a public issue. GitHub's private reporting is the
way: **Security → Report a vulnerability** on this repository. Every report gets an answer within
14 days.

Useful details: the app version (**Help → About**), the system, the steps taken and what an
attacker could do with it.

## What the app does with data

- It stores everything on the computer: backups, the device database, settings and logs.
- It sends nothing to the project. There is no telemetry. Once a day it asks GitHub for the
  newest version number (switch it off in Settings); that request carries nothing about the
  user or the remote.
- It contacts Logitech's servers only after a sign-in with one's own Logitech account, to fetch
  device data. The app keeps the sign-in token encrypted in its data folder on the computer.
  Reading a device's IR timing and inputs needs a few extra requests to the MyHarmony account;
  anything the app adds there is removed right away.
- Two exceptions without a sign-in, both only when the user asks:
  - "Load logos from Logitech" on the Favorites page loads the favorite channels' logos from
    Logitech's image server. Each request names one channel id of the provider's lineup.
  - Choosing a TV provider when adding a channel asks Logitech's channel service for the
    providers at the country and postal code the user types, then for the chosen provider's
    channels. Adding those channels loads their logos as above.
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
