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

> **Public beta.** Connect, backup and sync are confirmed on a real Logitech Harmony Touch. Restore
> from the app, IR learning and Full Reset have not run on hardware yet. Other remotes open in
> the editor, but the app refuses to write to them until someone tests them. Make a backup
> first. Expect bugs, and tell me about them.

## Why this exists

Logitech still runs the servers for its Harmony remotes. The software that talks to them is the problem:

- **On a Mac** the official app is an Intel build from January 2022. On Apple Silicon it runs
  only through Rosetta 2, and Apple has announced that macOS 27 is the last release with full
  Rosetta support.
- **On Windows** the official app is a shell around Microsoft Silverlight, which lost all
  support on 12 October 2021.
- **Both** load their interface from Logitech's servers and need an online account. Every
  change goes through the cloud, it takes a while, and when the servers had outages, nobody
  could sync at all.

I own a Logitech Harmony Touch and wanted to keep using it. So I took the USB protocol and the
configuration format apart and wrote a replacement: native, current, and offline.
Freebeam builds the remote's configuration on your computer and writes it over USB.
No server sits in between.

## Features

**Edit everything the remote does**
- Activities: start and power-off order, inputs, device roles, keys on a picture of the remote,
  touch-screen buttons, sequences (macros), screen order, duplicate an activity
- Devices: power settings, inputs, delays, command repeats, channel numbers, device versions,
  learn commands from the original remote (IR learning, experimental)
- Favorite channels with your own logos, remote language, background pictures, country and time
  zone (some of these are held back from sync until they pass a hardware test, see below)
- Set up a remote step by step: connect, add devices, create activities, sync

**Sync and safety**
- Sync over USB in about 20 seconds, measured on a Logitech Harmony Touch
- The app writes only what changed. Undo and redo for every step, and a list of pending changes
  before you sync
- A consistency check refuses a configuration with broken references before anything reaches
  the remote
- Backups read the complete configuration from the remote itself. Each backup is one ZIP file
  with a SHA-256 checksum of every part; the app checks it before any restore
- Changes made on the remote's own menus are picked up on connect, so you don't lose them

**Comfort**
- 13 languages: English, German, French, Spanish, Dutch, Italian, Danish, Swedish, Finnish,
  Portuguese, Polish, Norwegian and Russian
- Drag and drop in every list, multi-select for touch buttons, a short "Undo" note instead of
  "Are you sure?" dialogs for anything Undo can bring back
- Auto-connect when you plug the remote in

## Supported remotes

| Remote | Status |
|---|---|
| **Logitech Harmony Touch** | **Full support, confirmed on hardware** |
| Logitech Harmony 600, 650, 665, 700, 800, One, Elite, Elite Plus, Touch Plus, Ultimate, Ultimate One, Ultimate Home, Touch with Hub, Ultimate One with Hub | Open and edit; sync locked until someone tests it |
| Logitech Harmony Home Control, Smart Control | View only: these sync through their hub, not over USB |

Do you own one of the locked models and want to help? Open an
[issue](https://github.com/freebeamremote/freebeam/issues) and tell me which one.

## Screenshots

| | |
|---|---|
| ![Keys of an activity](docs/screenshots/activity.png) | ![Device settings](docs/screenshots/device.png) |
| ![Touch buttons](docs/screenshots/touch.png) | ![Backups](docs/screenshots/backups.png) |

## Download

Get the latest build from the
[Releases page](https://github.com/freebeamremote/freebeam/releases/latest).

| System | File |
|---|---|
| macOS 12 or newer, Apple Silicon (M1 and later) | `Freebeam-<version>-macOS-arm64.dmg` |
| macOS 12 or newer, Intel | `Freebeam-<version>-macOS-x86_64.dmg` |
| Windows 10 or 11, 64-bit | `Freebeam-<version>-Windows-x64.zip` |

Each release lists the SHA-256 checksum of every file. You also need the USB cable of your
remote.

## Install

I don't pay for Apple and Microsoft code-signing certificates, so both systems warn you the
first time you open the app. The app is the same; only the warning differs.

### macOS

The easiest way: open the `.dmg` and double-click **Install Freebeam.command**. It copies
Freebeam into Applications, removes the quarantine flag from that copy and opens the app. It
uses no network and touches nothing but `Freebeam.app`. "Read me first.txt" in the same window
explains both ways.

To install by hand:

1. Open the `.dmg` and drag **Freebeam** into **Applications**.
2. Open it. macOS says it cannot check the app.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
   On macOS 12 to 14 you can also right-click the app, choose **Open**, then **Open** again.

Or remove the quarantine flag in Terminal:

```bash
xattr -dr com.apple.quarantine "/Applications/Freebeam.app"
```

Or download and install in Terminal. A file that `curl` downloads carries no quarantine flag,
so macOS opens the app without the warning. Set `V` to the version you want;
`$(uname -m)` picks the Apple Silicon or Intel build:

```bash
V=0.0.1
curl -fL -o /tmp/Freebeam.dmg \
  "https://github.com/freebeamremote/freebeam/releases/download/v$V/Freebeam-$V-macOS-$(uname -m).dmg" &&
hdiutil attach -nobrowse -quiet -mountpoint /tmp/freebeam-dmg /tmp/Freebeam.dmg &&
ditto /tmp/freebeam-dmg/Freebeam.app /Applications/Freebeam.app &&
hdiutil detach -quiet /tmp/freebeam-dmg &&
open /Applications/Freebeam.app
```

### Windows

1. Unzip the file to a folder of your choice, for example `C:\Program Files\Freebeam`.
2. Start `Freebeam.exe`.
3. SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.

## First steps

1. Plug in your remote. The app connects by itself.
2. Go to **Backup & Restore** and make a backup. It takes a minute and protects you.
3. Edit what you like. Your changes wait in the pending list.
4. Click **Sync**.

## FAQ

**Do I need a Logitech account?**
Not to edit and sync. You need your own Logitech sign-in only for one thing: looking up a device
model the app has never seen, because the device database lives on Logitech's servers. The app
stores what it fetches in a local database on your computer. Without a sign-in you can still
teach commands from your original remote.

**Are the Logitech servers shut down?**
No. Logitech still runs them. Freebeam just doesn't need them for editing and syncing.

**Can this break my remote?**
I run backup and sync on my own Logitech Harmony Touch all the time. The app checks every configuration
before it writes, and it refuses to write to models nobody has tested. Software can
still have bugs, so make a backup before your first sync. You use the app at your own risk.

**Can I go back to Logitech's software?**
Yes. Logitech's software keeps its own copy of your setup in your Logitech account and doesn't
know about changes you made here. If you sync from Logitech's software later, it may overwrite
those changes.

**Does the app ship Logitech firmware, pictures or device data?**
No. The download contains my own code and my own artwork. The device database stays on your
computer and holds only what you fetched with your own sign-in.

**Why isn't the source code public?**
I haven't decided on a license yet. For now I publish binaries only.

**Why is it free?**
I built it for my own remote and want other owners to keep theirs running. If it saves yours, a
[coffee on Ko-fi](https://ko-fi.com/knutwurst) helps me buy other Logitech Harmony models for testing.
Donating unlocks nothing extra; everyone gets the same app.

**Linux?**
Not yet.

**I found a bug.**
Open an [issue](https://github.com/freebeamremote/freebeam/issues) with your
remote model, your system and what happened. **Help → Show Log Folder** in the app opens the log
file; attach it, after a look for anything you don't want to share.

## Support the project

[![Support me on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/knutwurst)

## Legal

Freebeam is an independent project. It is not affiliated with, endorsed by or sponsored by
Logitech. The app names Logitech Harmony products only to say which remotes it works with.
Logitech, Logi, Harmony and their logos are trademarks or registered trademarks of Logitech Europe S.A. and/or its affiliates in the United States and/or other countries.

The app is free to use under the terms in [LICENSE](LICENSE). It comes without warranty.
It contains open-source components; [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists them
with their licenses.

Contact and security reports: see [SECURITY.md](SECURITY.md).
