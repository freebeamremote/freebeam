<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/lockup-dark-tile@2x.png">
    <img src="docs/lockup-light@2x.png" width="340" alt="Freebeam">
  </picture>
</h1>

<p align="center">
  <b>Program your Logitech Harmony® offline</b><br>
  Edit activities, devices and buttons on a Mac or PC and sync over USB, without a Logitech account.
</p>

<p align="center">
  <a href="https://github.com/freebeamremote/freebeam/releases/latest"><b>Download</b></a> ·
  <a href="https://freebeamremote.github.io">Website</a> ·
  <a href="#install">Install</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="https://ko-fi.com/knutwurst">Donate</a>
</p>

<p align="center">
  <img src="docs/screenshots/overview.png" width="860" alt="Freebeam: the overview page of a demo setup">
</p>

> **Freebeam is still in beta.** Make a backup before your first sync and report bugs in the
> [issues](https://github.com/freebeamremote/freebeam/issues).

## New in 0.2.0

- Twelve more models: Harmony 510 to 555, 600, 650, 665 and 700
- Move your setup to a different remote, for example from a Touch to a 555 or from a One to a 650
- Demo mode for every supported model, no remote needed
- Syncing the Harmony One now works on Windows
- Repair for a remote whose cable came out while Freebeam was writing

All changes are in the [changelog](CHANGELOG.md).

## Features

**Activities and devices**
- Activities: power-on and power-off order, inputs, roles, order on the screen, duplicating
- Buttons, assigned on a drawing of the remote, including the ones on the touchscreen
- Sequences of up to 25 commands and delays on one button
- Devices: power, inputs, delays, command repeats, channel numbers, replacing a device without
  losing its setup
- Commands learned from the original remote (experimental)
- Favorite channels with your own logos

**Syncing and backups**
- About 20 seconds for a full sync, measured on a Harmony Touch
- Undo and redo for every change, plus a list of pending changes
- A configuration with broken references isn't synced
- Backups as a ZIP file with checksums
- Changes made on the remote itself are picked up when you connect it
- Set up a new or erased remote, from scratch or from a backup
- Firmware updates from a file

**Looks**
- Harmony One: 18 looks, 20 background pictures, your own photos
- Touch, Ultimate, Ultimate One, Ultimate Home, Elite and 950: 19 icon packs

The app comes in 13 languages: English, German, French, Spanish, Dutch, Italian, Danish, Swedish,
Finnish, Portuguese, Polish, Norwegian and Russian.

## Supported remotes

| Logitech Harmony | Status |
|---|---|
| Touch, Ultimate, Ultimate One, Ultimate Home, Elite, 950 | Supported |
| One, One+ | Supported |
| 600, 650, 665, 700 | Supported |
| 510, 515, 520, 522, 525, 550, 552, 555, Harmony for Xbox 360 | Supported |
| 300, 350 | Supported |
| 200 | Recognized, no sync yet |
| Home Control, Smart Control | View only, syncing goes through the hub |

Supported means backup, restore and sync. Something not working on your model?
[Tell me](https://github.com/freebeamremote/freebeam/issues) which one you have and I'll look into it.

## Screenshots

| | |
|---|---|
| ![Buttons of an activity](docs/screenshots/activity.png) | ![Device settings](docs/screenshots/device.png) |
| ![Screen buttons](docs/screenshots/touch.png) | ![Backups](docs/screenshots/backups.png) |

## Download

| System | File |
|---|---|
| macOS 12 or later, Apple Silicon (M1 and later) | [Freebeam-0.2.0-macOS-arm64.dmg](https://github.com/freebeamremote/freebeam/releases/download/v0.2.0/Freebeam-0.2.0-macOS-arm64.dmg) |
| macOS 12 or later, Intel | [Freebeam-0.2.0-macOS-x86_64.dmg](https://github.com/freebeamremote/freebeam/releases/download/v0.2.0/Freebeam-0.2.0-macOS-x86_64.dmg) |
| Windows 10 or 11, 64-bit | [Freebeam-0.2.0-Windows-x64.zip](https://github.com/freebeamremote/freebeam/releases/download/v0.2.0/Freebeam-0.2.0-Windows-x64.zip) |

Older versions and SHA-256 checksums are on the
[releases page](https://github.com/freebeamremote/freebeam/releases). You also need a USB cable for
the remote.

## Install

Freebeam isn't signed with Apple or Microsoft, so your system will warn you the first time you open it.

### macOS

Open the `.dmg` and double-click **Install Freebeam.command**. The script copies Freebeam to the
Applications folder, removes the quarantine flag and starts the app. If macOS blocks the script,
click **Open Anyway** under **System Settings > Privacy & Security**, or use the `xattr` command below.

To do it by hand:

1. Open the `.dmg` and drag Freebeam to the Applications folder.
2. Open Freebeam. macOS says it can't verify the app.
3. Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. Up to
   macOS 14 you can also right-click the app and choose **Open**.

Or remove the quarantine flag in Terminal:

```bash
xattr -dr com.apple.quarantine "/Applications/Freebeam.app"
```

Or download and install everything in Terminal. Files downloaded with `curl` don't get a quarantine
flag. Quit Freebeam first, because the command replaces the installed version:

```bash
hdiutil detach -quiet /tmp/freebeam-dmg 2>/dev/null
curl -fL -o /tmp/Freebeam.dmg \
  "https://github.com/freebeamremote/freebeam/releases/download/v0.2.0/Freebeam-0.2.0-macOS-$(uname -m).dmg" &&
hdiutil attach -nobrowse -quiet -mountpoint /tmp/freebeam-dmg /tmp/Freebeam.dmg &&
rm -rf /Applications/Freebeam.app &&
ditto /tmp/freebeam-dmg/Freebeam.app /Applications/Freebeam.app &&
hdiutil detach -quiet /tmp/freebeam-dmg &&
open /Applications/Freebeam.app
```

### Windows

1. Unzip the file.
2. Start `Freebeam.exe`.
3. If SmartScreen says "Windows protected your PC", click **More info** and then **Run anyway**.

## First steps

1. Plug in the remote. Freebeam connects by itself.
2. Open **Backups** in the sidebar and click **Create backup**. It takes about a minute.
3. Make your changes.
4. Click **Sync**.

## FAQ

**Do I need a Logitech account?**
Not for editing and syncing. You only need one if you want Freebeam to download a new device from
Logitech's database. After that, the device is stored on your computer. Without an account, you can
use an `.ir` file (Flipper Zero, IRDB) or learn the commands from the original remote (experimental).

**Why not use Logitech's software?**
The Mac app is an Intel build from January 2022 and needs Rosetta 2 on Apple Silicon. Apple says
macOS 27 is the last version with full Rosetta support. The Windows app runs on Microsoft
Silverlight, which has been out of support since 12 October 2021. Both need an online account and
send every change through the cloud. Logitech's servers are still running, but when they have an
outage you can't sync.

**Can this break my remote?**
Freebeam checks every configuration before writing it, and it can restore a backup. I still can't
rule out bugs, so make a backup before your first sync. Use it at your own risk.

**Can I go back to Logitech's software later?**
Yes. But Logitech's software doesn't know about the changes you made in Freebeam. If you sync with
it, it can overwrite them.

**Are any Logitech files included?**
No, the download contains no Logitech firmware, images or device data. The app only downloads device
data after you sign in to Logitech, and stores it on your computer.

**Is Freebeam open source?**
Not so far. I haven't decided on a license yet.

**Is there a Linux version?**
No, not yet.

**How do I report a bug?**
Open an [issue](https://github.com/freebeamremote/freebeam/issues) with your remote model, your
system and what happened. The log file helps too: **Help > Show Log Folder**. Check it for anything
private before you attach it.

## Donate

Everyone gets the same app, whether they donate or not. I use the money to buy more Harmony models
for testing.

[![Donate on Ko-fi](https://img.shields.io/badge/Ko--fi-Donate-22c55e?logo=ko-fi&logoColor=white&labelColor=0b1424)](https://ko-fi.com/knutwurst)

## Legal

Freebeam is an independent project. It is not affiliated with, endorsed by or sponsored by
Logitech. The app names Logitech Harmony products only to say which remotes it works with.
Logitech, Logi, Harmony and their logos are trademarks or registered trademarks of Logitech Europe S.A. and/or its affiliates in the United States and/or other countries.

The terms of use are in [LICENSE](LICENSE). The app comes without warranty.
It contains open-source components; [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists them
with their licenses.

Contact and security reports: see [SECURITY.md](SECURITY.md).
