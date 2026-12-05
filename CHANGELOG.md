# Changelog

All notable changes to Freebeam. Versions follow [semantic versioning](https://semver.org/).

## [0.0.3] - 2026-12-05

A bug-fix release for the second public beta.

### Added
- Freebeam tells you when a newer version is on the website: it shows both version numbers
  and a Download button that opens the website. It asks GitHub once a day for the newest
  version number and sends nothing about you or your remote. You can switch it off in
  Settings, or use Help > Check for Updates… at any time.

### Fixed
- macOS: signing in to Logitech for the device lookup no longer fails with a certificate
  error. The app now uses the system's certificates.
- Windows: backups, pictures and the session file are written as binary files. Before, line
  breaks inside them could be changed.
- Windows: only one Freebeam runs at a time, so two windows never talk to one remote.
- Windows: the remote's clock gets its time zone with the daylight saving rule, not only the
  current offset.
- A second remote that was never read shows an empty page with "Read now" instead of the first
  remote's configuration. The first remote keeps its pending changes.
- Closing the app or changing the language during a sync waits until the sync has finished.
- A second write during a running sync is refused.
- Full Reset: if the remote does not restart, the armed erase is cancelled, or the app says
  that it may still happen.
- A sync only writes to the remote it was prepared for.
- Reading a remote with favorite channels no longer stops half-way.
- No more cut-off text on buttons, tabs and lists, in all 13 languages.
- Editors: moving touch buttons, sequences on keys, removing devices from activities, IR codes
  and repeat counts behave correctly in many more cases.
- The log file hides account and remote numbers, serial numbers and e-mail addresses.
- Rows of buttons have even sizes, sidebar entries fit on one line, and list pages always fit
  the window.
- An "&" in an activity tab's name shows correctly.

### Still waiting for a hardware test
- Learning IR commands from the original remote
- Writing favorite channels, sequences, remote language and background pictures
- Sync for all remotes other than the Logitech Harmony Touch

## [0.0.2] - 2026-12-04

The second public beta. This version adds restoring a backup, Full Reset and setting up an
erased remote, all tested on a real Logitech Harmony Touch.

### Works on a real Logitech Harmony Touch
- Connect over USB; the app connects by itself when you plug the remote in
- Backup of the complete configuration, read from the remote itself, as one checked ZIP file
- Sync of an edited configuration in about 20 seconds
- Changes you make in the remote's own menus are taken over on connect and before every sync
- Restore a backup from the app
- Full Reset, optionally followed by setting the remote up again
- Setting up an erased remote, from a backup or with an empty configuration

### New in 0.0.2
- A remote that is not set up is recognized on connect, and the app offers to set it up
  instead of showing an old configuration
- Country and time zone are picked from lists that follow the remote's language
- Devices read from a connected remote are added to the local device database
- The repeats slider keeps every value from 0 to 3; sliders have larger handles
- Buttons wrap their text instead of cutting it off, in all 13 languages
- The buttons in the top bar stay in place when you switch pages

### Waiting for a hardware test
- Learning IR commands from the original remote
- Writing favorite channels, sequences, remote language and background pictures (the app
  keeps these changes pending until the test passes)
- Sync for all remotes other than the Logitech Harmony Touch

### Known issue
- On macOS, connections to Logitech over HTTPS can fail with a certificate error, because the
  package does not find the system's certificates. This affects signing in to Logitech for the
  device lookup. Version 0.0.3 fixes it.

## [0.0.1] - 2026-12-05

The first public beta, replaced by 0.0.2.

### Works on a real Logitech Harmony Touch
- Connect over USB; the app connects by itself when you plug the remote in
- Backup of the complete configuration, read from the remote itself, as one checked ZIP file
- Sync of an edited configuration in about 20 seconds
- Changes you make in the remote's own menus are taken over on connect and before every sync

### Waiting for a hardware test
- Restore a backup from the app
- Full Reset, and setting up a reset remote without a backup
- Learning IR commands from the original remote
- Writing favorite channels, sequences, remote language and background pictures (the app
  keeps these changes pending until the test passes)
- Sync for all remotes other than the Logitech Harmony Touch

### Also in the app
- Editors for activities, devices, keys, touch buttons, sequences, favorite channels and
  remote settings, with undo and redo
- The user interface in 13 languages
- Device lookup through your own Logitech sign-in, stored in a local database

### Known issue
- On macOS, connections to Logitech over HTTPS can fail with a certificate error, because the
  package does not find the system's certificates. This affects signing in to Logitech for the
  device lookup. Version 0.0.3 fixes it.
