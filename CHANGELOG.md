# Changelog

All notable changes to Freebeam. Versions follow [semantic versioning](https://semver.org/).

## [0.0.1] - unreleased

The first public beta.

### Works on a real Logitech Harmony Touch
- Connect over USB, auto-connect when you plug the remote in
- Backup of the complete configuration, read from the remote itself, as one checked ZIP file
- Sync of an edited configuration in about 20 seconds
- Changes made on the remote's own menus are taken over on connect and before every sync

### Ready, waiting for its first hardware test
- Restore a backup from the app
- Full Reset and setting up a reset remote without a backup
- Learning IR commands from the original remote
- Writing favorite channels, sequences, remote language and background pictures to the
  remote (the app keeps these changes pending until the test passes)
- Sync for all remotes other than the Logitech Harmony Touch

### Everything else
- Editors for activities, devices, keys, touch buttons, sequences, favorite channels and
  remote settings, with undo and redo
- The user interface in 13 languages
- Device lookup through your own Logitech sign-in, stored in a local database
