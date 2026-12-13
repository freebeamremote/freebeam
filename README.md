<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/lockup-dark-tile@2x.png">
    <img src="docs/lockup-light@2x.png" width="340" alt="Freebeam">
  </picture>
</h1>

<p align="center">
  <b>Offline sync for Logitech Harmony® remotes</b><br>
  Native desktop software for the Logitech Harmony Touch. No Logitech account needed to sync,
  a full sync in about 20 seconds.<br>
  macOS (Apple Silicon and Intel) and Windows 10/11.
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

> **Public beta.** Connect, backup, sync, restore and Full Reset are confirmed on a real Logitech
> Harmony Touch. IR learning has not run on hardware yet, and the app holds favorite channels,
> sequences, remote language and background pictures back from sync until they pass a hardware
> test. Other remotes open in the editor, but the app refuses to write to them until someone
> tests them. Make a backup first. Bug reports go to the [issues](https://github.com/freebeamremote/freebeam/issues).

## Why this exists

Logitech still runs the servers for its Logitech Harmony remotes. The software that talks to them got old:

- **On a Mac** the official app is an Intel build from January 2022. On Apple Silicon it runs
  only through Rosetta 2, and Apple has announced that macOS 27 is the last release with full
  Rosetta support.
- **On Windows** the official app is a shell around Microsoft Silverlight, which lost all
  support on 12 October 2021.
- **Both** load their interface from Logitech's servers and need an online account. Every
  change goes through the cloud, it takes a while, and during server outages no remote could
  sync at all.

Freebeam skips that round trip. It builds the remote's configuration on the computer and writes
it straight over USB, with its own implementation of the USB protocol and the configuration
format. No server sits in between.

## Features

**Edit everything the remote does**
- Activities: start and power-off order, inputs, device roles, keys on a picture of the remote,
  touch-screen buttons, sequences (macros), screen order, duplicate an activity
- Devices: power settings, inputs, delays, command repeats, channel numbers, device versions,
  replace a device and keep its setup, learn commands from the original remote (IR learning,
  experimental)
- Favorite channels with custom logos, remote language, background pictures, country and time
  zone
- Firmware updates from a firmware file
- Set up a remote step by step: connect, add devices, create activities, sync

**Sync and safety**
- Sync over USB in about 20 seconds, measured on a Logitech Harmony Touch
- The app writes only what changed. Undo and redo for every step, and a list of pending changes
  before every sync
- A consistency check refuses a configuration with broken references before anything reaches
  the remote
- Backups read the complete configuration from the remote itself. Each backup is one ZIP file
  with a SHA-256 checksum of every part; the app checks it before any restore
- Changes made in the remote's own menus are picked up on connect and kept

**Comfort**
- 13 languages: English, German, French, Spanish, Dutch, Italian, Danish, Swedish, Finnish,
  Portuguese, Polish, Norwegian and Russian
- Drag and drop in every list, multi-select for touch buttons, a short "Undo" note instead of
  "Are you sure?" dialogs for anything Undo can bring back
- Connects by itself when the remote is plugged in

## Supported remotes

| Remote | Status |
|---|---|
| **Logitech Harmony Touch** | **Full support, confirmed on hardware** |
| Logitech Harmony 600, 650, 665, 700, 800, One, Elite, Elite Plus, Touch Plus, Ultimate, Ultimate One, Ultimate Home, Touch with Hub, Ultimate One with Hub | Open, edit and sync; not tested on hardware yet |
| Logitech Harmony Home Control, Smart Control | View only: these sync through their hub, not over USB |

Sync is open for these models, but nobody has tried it yet. Owners of one: make a backup first,
then open an [issue](https://github.com/freebeamremote/freebeam/issues) with the model name and
how it went.

## Screenshots

| | |
|---|---|
| ![Keys of an activity](docs/screenshots/activity.png) | ![Device settings](docs/screenshots/device.png) |
| ![Touch buttons](docs/screenshots/touch.png) | ![Backups](docs/screenshots/backups.png) |

## Download

The [website](https://freebeamremote.github.io/#download) starts the download for each system
directly. All files and older versions are on the
[Releases page](https://github.com/freebeamremote/freebeam/releases).

| System | File |
|---|---|
| macOS 12 or newer, Apple Silicon (M1 and later) | [Freebeam-0.0.10-macOS-arm64.dmg](https://github.com/freebeamremote/freebeam/releases/download/v0.0.10/Freebeam-0.0.10-macOS-arm64.dmg) |
| macOS 12 or newer, Intel | [Freebeam-0.0.10-macOS-x86_64.dmg](https://github.com/freebeamremote/freebeam/releases/download/v0.0.10/Freebeam-0.0.10-macOS-x86_64.dmg) |
| Windows 10 or 11, 64-bit | [Freebeam-0.0.10-Windows-x64.zip](https://github.com/freebeamremote/freebeam/releases/download/v0.0.10/Freebeam-0.0.10-Windows-x64.zip) |

Every file name carries its version. Each release lists the SHA-256 checksum of every file.
Also needed: the USB cable of the remote.

## Install

Freebeam is not signed by Apple or Microsoft. To open it the first time:

### macOS

The easiest way: open the `.dmg` and double-click **Install Freebeam.command**. It copies
Freebeam into Applications, removes the quarantine flag from that copy and opens the app. It
uses no network and touches nothing but `Freebeam.app`. "Read me first.txt" in the same window
explains both ways. If macOS blocks **Install Freebeam.command** too, click **Open Anyway** in
**System Settings → Privacy & Security**, or use the `xattr` line below.

To install by hand:

1. Open the `.dmg` and drag **Freebeam** into **Applications**.
2. Open it. macOS says it cannot check the app.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
   On macOS 12 to 14, a right-click on the app, **Open**, then **Open** again works as well.

Or remove the quarantine flag in Terminal:

```bash
xattr -dr com.apple.quarantine "/Applications/Freebeam.app"
```

Or download and install in Terminal. A file that `curl` downloads carries no quarantine flag,
so macOS opens the app without the warning. `$(uname -m)` picks the Apple Silicon or Intel
build. The website always shows this command for the newest version. Quit Freebeam first:
the command replaces the installed copy.

```bash
hdiutil detach -quiet /tmp/freebeam-dmg 2>/dev/null
curl -fL -o /tmp/Freebeam.dmg \
  "https://github.com/freebeamremote/freebeam/releases/download/v0.0.10/Freebeam-0.0.10-macOS-$(uname -m).dmg" &&
hdiutil attach -nobrowse -quiet -mountpoint /tmp/freebeam-dmg /tmp/Freebeam.dmg &&
rm -rf /Applications/Freebeam.app &&
ditto /tmp/freebeam-dmg/Freebeam.app /Applications/Freebeam.app &&
hdiutil detach -quiet /tmp/freebeam-dmg &&
open /Applications/Freebeam.app
```

### Windows

1. Unzip the file into a folder, for example `C:\Program Files\Freebeam`.
2. Start `Freebeam.exe`.
3. SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.

## First steps

1. Plug in the remote. The app connects by itself.
2. Open **Backups** in the sidebar and click **Create backup**. It takes about a minute and keeps a way back.
3. Edit the setup. Changes wait in the pending list.
4. Click **Sync**.

## FAQ

**Is a Logitech account needed?**
Not for editing and syncing. A Logitech sign-in is needed for one thing: looking up a device
model the app has not seen yet, because the device database lives on Logitech's servers. The app
keeps what it fetched in a local database on the computer. Without a sign-in, commands can still
be learned from the original remote.

**Did Logitech shut down the servers?**
No. Logitech still runs them. Freebeam does not need them for editing and syncing.

**Can this break a remote?**
Backup and sync run on a Logitech Harmony Touch every day. The app checks every configuration
before it writes and refuses to write to models nobody has tested. Software can still have bugs,
so make a backup before the first sync. Use at your own risk.

**Can the remote go back to Logitech's software?**
Yes. Logitech's software keeps its own copy of the setup in the Logitech account and does not see
changes made in Freebeam. A later sync from Logitech's software can overwrite them.

**Does the app ship Logitech firmware, pictures or device data?**
No. The download contains Freebeam's own code and drawings. The device database stays on the
computer and holds only what the app fetched with the user's own sign-in.

**Why is the source code closed?**
The license is not decided yet. Until then, only the finished app is published.

**Does a donation unlock anything?**
No, everyone gets the same app. Donations on [Ko-fi](https://ko-fi.com/knutwurst) buy further
Logitech Harmony models for testing, so more of them are confirmed on hardware.

**Linux?**
Not yet.

**Where do bug reports go?**
To the [issues](https://github.com/freebeamremote/freebeam/issues), with the remote model, the
system and what happened. **Help → Show Log Folder** in the app opens the log file; it helps to
attach it after checking it for anything private.

## Support the project

[![Donate on Ko-fi](https://img.shields.io/badge/Ko--fi-Donate-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/knutwurst)

## Legal

Freebeam is an independent project. It is not affiliated with, endorsed by or sponsored by
Logitech. The app names Logitech Harmony products only to say which remotes it works with.
Logitech, Logi, Harmony and their logos are trademarks or registered trademarks of Logitech Europe S.A. and/or its affiliates in the United States and/or other countries.

The terms of use are in [LICENSE](LICENSE). The app comes without warranty.
It contains open-source components; [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists them
with their licenses.

Contact and security reports: see [SECURITY.md](SECURITY.md).
