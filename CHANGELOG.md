# Changelog

All notable changes to Freebeam. Versions follow [semantic versioning](https://semver.org/).

## [0.2.1] - 2027-01-01

### Fixed
- "Add It as My Own Device" adds the device. Freebeam stopped with "This change is not possible"
  before, whatever you chose in the wizard.

### Changed
- The Harmony Touch Plus is listed as Harmony Ultimate, the name Logitech sells it under. Setups
  saved for it still open.

## [0.2.0] - 2026-12-23

### Added
- Harmony 600, 650, 665 and 700: backup, restore and Sync. The remote's own screen texts come in
  12 of Freebeam's 13 languages; Russian stays English.
- Harmony 510, 515, 520, 522, 525, 550, 552 and 555: backup, restore and Sync, with an editor for
  the device pages on the screen, and learning of IR commands.
- Setups and backups move between all remotes Freebeam syncs. Load a Touch backup into a 555, or a
  One's into a 650: devices, activities, keys, sequences and delays come along. Gestures and long
  presses the new remote lacks turn into screen buttons, and Freebeam lists what it had to drop.
- Demo mode: the switch at the top right adds pretend remotes of each supported model. You can edit
  and sync them; Freebeam sends nothing over USB.
- The start page offers the remotes you used before while none is connected.
- A remote whose configuration broke during an interrupted write can be repaired. Freebeam keeps
  what it can read, asks, and writes a complete configuration.
- The page for teaching commands links to a public collection of IR files.
- Harmony One: the brightness slider for background pictures goes up to 250 per cent.
- A Harmony 5xx can light up when you pick it up. You choose in Settings how long it must lie
  unused before that, from the moment its light goes out up to two hours. A button beside it sets
  the two hours again.

### Changed
- Freebeam no longer refuses to write to a Harmony 600, 650, 665 or 700 with unknown firmware. It
  asks once per connection.
- Harmony 300 and 350: the wait after a device switches on is part of the activity. These remotes
  keep no pause between two devices; Freebeam names the pauses it leaves out.
- Harmony One and 5xx: the first device of an activity reacts as soon as you press the key. A
  device waits only when another device got a command before it, as on the Touch.
- Harmony One: a device you set to stay on gets no power command. The One switched it on and off.
- The remote's screens take the language you set in Freebeam. You can pick another one for a remote
  under Settings.
- Freebeam moves a function the remote has no key for, or a long press, without a message. The
  report after a Sync names what is missing on the remote, and names it once.
- Freebeam repeats a USB transfer the computer refused, and says when the cable is the problem.
- The light of a Harmony 5xx stays on for 2 to 120 seconds, as you set it. The slider ended at 30
  seconds before. A button beside it sets the default again.

### Fixed
- The button for a device's screen buttons on a Harmony 5xx opens its editor. It stopped with an
  error before. The editor speaks your language, and saving keeps the number pad and the icons.
- Windows: Sync works for the Harmony One. Freebeam could not read its own letter tables there and
  stopped with an error.
- Freebeam reads the inputs of devices that switch through an on-screen menu from more remotes. It
  left them out when the remote also stored a step for staying on the same input.
- A Harmony 5xx lists its activities and devices in the order the remote had before the read.
- A move from a Harmony One to a 5xx keeps the waits around a switched socket. The socket goes
  on first and off last.
- A Harmony 5xx keeps the pause between the key presses that pick an input in a TV's menu, and "No"
  in Help moves on by one input.
- A move between Touch, One and 5xx keeps the wait after a switched socket in each direction.
- Half seconds in an imported sequence round up instead of down.
- The One, the 5xx and the 6xx dial a favourite channel the way you set it for the device, with
  leading zeros and extra presses. The One and the 6xx sent the digits and Select.
- Favourite channels on the Harmony 300 and 350 come back when Freebeam reads the remote. With
  channels of two devices, the remote keeps those of one and Freebeam names the others.
- A Harmony One and a 6xx leave devices alone that you set to stay on or to switch by hand. Freebeam
  switched them with the activity.
- The start wait for a TV's apps works with inputs picked from a menu or by stepping, on the One,
  the 5xx and the 6xx.
- Sync for the One, the 6xx, the 300 and the 350 no longer stops when a device mixes protocols that
  ask for different command repeats, or has its repeats set to 0.
- A setup read from a 5xx, a 300 or a 350 keeps the kind of its activities, such as watching a film
  or playing a game. Freebeam takes it from the name.
- Freebeam names the commands it reads from a remote after the button on the screen, and keeps
  umlauts and other letters in them.
- A 5xx read into Freebeam no longer adds a device to an activity that does not use it.
- Favourite channels you enter on the Favorites page reach the One, the 5xx, the 6xx, the 300 and
  the 350. Sync sent the channels Freebeam had read from the remote, or none.
- The One and the 6xx switch devices off in the order you set, and Freebeam reads that order back
  from the One, the 5xx and the 6xx. These remotes keep one order for all activities; Freebeam names
  an activity that asks for another.
- Sync for the One and the 6xx no longer stops after you change a device from an input menu to one
  command per input, or set a delay that is not a multiple of 0.1 seconds.
- The One and the 6xx know the input a device switches on with, and leave out inputs you marked as
  unused. The 5xx leaves out unused inputs too.
- Command repeats set to 0 send a command once. The One, the 5xx, the 6xx, the 300 and the 350 sent
  it three times.
- The settings page no longer offers a time zone or a language to remotes that ignore them.
- Harmony One: a key on the remote sends its own command again. With your own power-on steps for a
  device, a key such as Exit sent the whole switching-on sequence if one of the steps used the same
  command.
- The 300 and the 350 switch devices on in the order you set, and their player and volume keys
  control the devices you chose for the activity.
- Commands and sequences on the favourite keys of a 300 or a 350 come back when Freebeam reads the
  remote.
- Sync for the One and the 6xx no longer stops when a device has all its commands on keys, or has a
  wait before an input that is shorter than the pause between keys.
- The 5xx sends the codes of devices whose protocols use four or sixteen steps per digit, such as
  Motorola, Cisco, Pace, Daewoo and Dreambox receivers. Freebeam left those commands out.
- The 5xx waits before and after an input for the time you set. It added the pause between keys to
  it.
- You can save your own sound and picture pages for a 5xx, and Freebeam reads them back.
- Pauses of more than 10 seconds at the end of an activity's start keep their length when Freebeam
  reads the remote.
- Freebeam reads back a channel number of fixed length as the number you entered, and keeps the
  setting for the device.
- Labels read from a Harmony One start with a capital I where they should. Freebeam showed "lnput"
  for "Input".
- Devices with an unusual carrier frequency, such as Bang & Olufsen, Revox and Kenwood at 455 kHz,
  keep their commands when Freebeam reads the remote. The import of infrared files takes them too.
- A DVD recorder with a VCR, or another player with inputs, comes back with its commands when
  Freebeam reads the remote. Freebeam dropped the whole device.
- Sync for the One and the 6xx no longer stops when none of a device's commands sits on a key, as
  with many air conditioners and AV switches.
- The One, the 6xx, the 300 and the 350 send the codes of the Hager 24 Bit protocol. Freebeam left
  them out without telling you.
- Commands that a device takes over the network or Bluetooth stay out of remotes that only send
  infrared, and Freebeam gives you one note per device.
- Command names with a space or a tab at the end no longer stop a Sync, and Freebeam finds a
  protocol that the catalogue spells in another way.
- Sync for the 300 and the 350 no longer stops at codes that end in a closing part, as Grundig,
  Nokia, Finlux, Pace and Dreambox devices use. Power and input steps on the One and the 6xx send
  that part as well.
- A device whose commands all travel over the network or Bluetooth no longer takes one of the
  places of a Harmony 600, 650, 700 or One.
- Sync for a Harmony 600, 650 or 700 no longer stops when a device shows three commands on its
  screen, as a Sagemcom recorder with DVR and Teletext does.
- Sync works with devices of more than 250 commands. The One stopped, and a Harmony 650 lost the
  names of the commands. Freebeam now keeps the commands on keys, in activities and in power steps
  first, and tells you how many it leaves out.
- Sync for the One no longer stops when an activity has more than nine pages of buttons.
- The Harmony 5xx shows all the commands of a device on its screen. Freebeam stopped at 128.
- The Harmony 5xx sends the commands of some Sagem and Mark Levinson devices whose codes the
  catalogue states with too large a number. Power was among them.
- The assistant for new activities forgets the devices you chose when you go back and pick another
  kind of activity.
- Freebeam names the inputs, long presses and favourite channels a remote cannot keep.
- Sync for the One no longer stops at device names with Polish letters or œ, such as Głośnik, and
  these devices keep their own icon.
- Sync for the One no longer stops when a name is wider than its line, needs four lines or holds
  two spaces in a row.
- Sync for the One and the 6xx no longer stops when a device wants a key held down to change its
  input, as some Grundig, Panasonic, Toshiba and Vizio TVs do. The remotes hold the key for the
  time you set.
- Some devices want the command of an input only when another input is active. The One, the 5xx
  and the 6xx follow that now. Freebeam sent the command each time, and a TV could change its
  channel.
- The One, the 5xx and the 6xx switch inputs that a device reaches through several settings of its
  own, and Freebeam reads them back.
- A pause at the end of a device's power-on steps holds back the next command to that device on
  the One and the 5xx.
- Input menus with several key presses per step, with a key to step back or with a fixed first
  input come back when Freebeam reads the remote.
- Favourite channels with a key before the number, such as +100, stay favourites when Freebeam
  reads a 5xx or a 6xx.
- The power keys of a device on the One and the 6xx send their own command, as in Logitech's setups.
  They ran the steps that switch the device on or off.
- Sync for the 300 and the 350 no longer stops when a device lacks one of the ten digits.
- Freebeam writes a plain letter or sign for one the remote cannot draw, such as the Turkish ı or
  a curved apostrophe. The remote showed a question mark.
- Sync for the One and the 6xx no longer stops when a TV needs more than 36 key presses to reach
  an input.
- Sync for the One no longer stops at commands whose names hold a sign such as № or ↔. The remote
  shows No and <> instead.
- The 300 and the 350 hold a key for the time you set when an activity picks an input.
- Freebeam reads the number keys of a 300 or a 350 back for devices whose codes end in a closing
  part, such as Grundig TVs. It kept ten extra commands named Code and a number.
- The 300 and the 350 keep your favourite channels when the TV has a Home command, lacks a digit,
  or needs a key before or several keys after the number. Channel 0 works as well.
- Sync for the 300 and the 350 no longer stops at a wait of more than 25 seconds after switching
  on, or at TVs that press their power key twice.
- Freebeam reads a favourite channel of one digit back as a channel when the TV gives another name
  to the same code.
- A favourite channel stays a favourite when the device has another command with the code of a
  digit.

## [0.1.0] - 2026-12-14

### Added
- Harmony One: its screens on a background picture. Under "On a background picture" the look
  overview offers each of the 20 background pictures; activities and devices show as glowing
  icons without boxes, and the picture runs behind every page, status strip included. "Your own
  picture" adds a picture of your own, as on the Touch. A slider sets how bright the picture
  shows. Freebeam puts the picture into the build at Sync.
- The ways to the looks: a click on the remote's display on Home opens the Harmony One's looks
  (the background pictures on the Touch family), in Settings a click on the look's preview
  does, and the icon pickers have a button for them.
- Harmony One: the icon picker works like the Touch's: an icon pack on top, its icons below,
  and the pack goes to every activity on OK.
- Harmony Touch: with the Logitech classic look, Freebeam draws the remote's built-in
  activity icons in the remote's thin line style; Freebeam's looks keep the rendered style.
- An activity's group (Watch TV, Play a Game, ...) can be changed on its Overview, apart
  from its icon, for every remote.
- Harmony One: four screen looks: Logitech classic, Freebeam Flat, Freebeam Glossy and
  Freebeam Neon. Before the first Sync a dialog shows them with previews; the look can be
  changed any time in Settings and where activity symbols are picked. A new look counts as a
  pending change until it is synced.
- Harmony One: eight more looks: VFD, Amber LCD, Teletext, Colour tiles, Arcade, Blueprint,
  Circuit board and Hi-Fi aluminium. The look choice groups them.
- Harmony One: looks of your own. "Make my own copy" copies a look into the data folder,
  where its pictures can be edited; Freebeam checks a look before it uses it and falls back
  to Logitech classic if it does not fit.
- Harmony One: seven colourful, glossy looks: Modern Classic, Aqua, Candy, Sunset, Jelly,
  Chrome and Pearl. The group with Logitech's own pictures is now called "Original".
- Harmony One: the look overview shows all looks side by side with a large preview of both
  screens.
- Harmony Touch: an activity icon pack for every One look (19 packs, 20 icons each), plus
  Glossy tiles. The icon picker offers the remote's
  own icons or a pack, and a pack can give every other activity the matching icon for its
  type. The Touch fetches pack icons during Sync.
- Harmony One: in the Freebeam looks, names start a little further left and a long activity
  name wraps to two lines instead of being shortened; nothing touches the boxes' rims.

### Changed
- Harmony One: listed as fully supported on the About page and the website; its Sync runs on
  a real remote.
- The icon pickers open larger, so a whole pack fits without resizing the window.
- Harmony One: the waits for other devices after a device switches on are built into each
  activity's start, as Logitech builds them, and only run when that device was off.
- Backups: one click on a backup's name edits it. A double-click no longer restores a
  backup; Restore does.
- The Sync button's progress follows a Harmony One's blocks as they are written and read
  back, instead of crawling at 95 %, and fills to 100 % before it says Synced.
- Harmony One: an activity keeps the kind it was stored with, as MyHarmony does; Freebeam no
  longer guesses it from the name. Click an activity's picture to pick its kind (TV, film,
  game, music, Smart TV or other).

### Fixed
- Harmony Touch: when the remote stopped in the middle of a request during Sync, Freebeam
  counted the Sync as done although the remote hung, and the next Sync failed. It now reports
  the Sync as failed and keeps the changes for the next one.
- Icon picker: switching to another icon pack selects the same icon there, or the one for the
  activity's kind, so OK and "every other activity" include the activity being edited.
- Website: the page no longer runs wider than a narrow phone's screen.
- Harmony One: copying or importing a setup sends each power and input step as the original
  did. Some steps lost the held part of their code, and others gained one.

## [0.0.10] - 2026-12-13

### Added
- Harmony One: Backups > Load into Freebeam makes a backup the setup in Freebeam without
  touching the remote; the next Sync builds it with today's pictures and letters.
- Backups take a note: double-click the Note column to write what a backup is for. It is
  kept beside the backup.
- Harmony One: Freebeam takes over a One that was set up elsewhere. When an unknown One is
  connected, or when you press Read, Freebeam backs it up and reads its devices, commands,
  inputs and activities into a setup you can edit and sync. Each device's and activity's
  hard keys come along as the remote binds them, and a device that waits for its built-in
  app after switching on keeps that wait. Activities keep their kind (TV, film, game,
  music), read off the picture each one shows. Favourite channels are not read yet.

- Harmony One: a second screen look, "Freebeam": dark blue screens, activities with a blue
  glow, devices with orange rims, white titles. Choose it under Settings > Remote settings;
  "Logitech classic" stays the default.
- Harmony One: a pause inside a device's power sequence (for example Power on, 2 s, HDMI 1)
  and an activity's wait for a device to switch on before the next one starts ("Start & end"
  tab). Both work as on the Harmony Touch and are read back from the remote.

### Changed
- Harmony One: on the charging base the screen shows Logitech's three photographs again, as
  the original configuration does (about 30 s more per Sync).
- Harmony One: a Sync binds the hard keys as the setup's key maps say, for each device and
  activity, instead of by the commands' names and the activities' roles alone. A key the
  maps leave empty still gets the usual command.
- Harmony One: the Keys tab of devices and activities is back, with the One's own keys
  (number pad, skip, the arrows beside the D-pad included). Unassign empties a key, so it
  sends nothing even where the usual command would apply; a key not set shows "Default".
- Harmony One: reading a setup takes each device's delay between devices and its delay
  between keys as MyHarmony set them, and a Sync switches devices on and off with the same
  pause before and wait after each command as Logitech's own build, and switches inputs
  with the same pause before each command too.
- Harmony One: favourite channels. Reading a setup keeps an activity's favourite channels
  with their names, and a Sync builds them as MyHarmony does: "Favorites" on the activity's
  screen opens a page of the channels, and a touch sends the channel's digits and OK.
  A channel whose logo MyHarmony did not keep shows its number.
- Harmony One: reading a setup MyHarmony built keeps the commands on each activity's screen;
  they were all left out. A colour button Freebeam drew as a circle reads back as its colour.
- Harmony One: an activity's screen shows commands that sit on one of its device's hard keys,
  such as SkipForward or a game pad's Circle, under the label MyHarmony gave it; they were left
  off.
- Harmony One: reading a setup an older Freebeam built keeps its activities' kinds: the white
  icons those builds drew are recognised, and an activity whose picture says nothing takes its
  kind from its name (Fernsehen, Film, Konsole, Musik and their words in every app language)
  instead of becoming a custom activity.
- Harmony One: a Smart TV activity is read and built as a Smart TV activity, with its own
  picture, rather than as a custom one.
- Harmony One: reading a setup MyHarmony built spells q, ö, ü and German quotation marks right;
  "Square" came in as "S?uare" and "Musik hören" as "Musik h\ren".
- The Sync button shows the progress while a Harmony One's setup is read.
- While a remote is read or written, every page can still be looked at, but buttons, fields
  and the Edit and Remote menus wait.

- Harmony One: new setups use the delays MyHarmony gives the One. Copying a Touch setup
  carries its delays over as the Touch runs them: a pause at the end of a power toggle (a
  switched socket, say) holds the next devices, and such a socket goes off last, after
  that pause.
- Copying a setup to a One shortens activity names that do not fit its screen and says
  which ones.
- Device settings: shorter texts, and the delays grouped and explained as in MyHarmony.
- Settings: with a Harmony One, the Touch's remote settings are hidden; a note says which
  settings the One keeps on the remote itself.

### Fixed
- Harmony One: a Sync could stop with "checksum does not match" before writing, depending on
  the length of the build. The checksum now counts whole words only, as the remote does.
- Home: the pending changes tile says "Keine" in German.

## [0.0.9] - 2026-12-12

The Harmony One in twelve languages, settings that survive a Sync, and a working Backup button.

### Added
- Harmony One: the screens come in every language of the app except Russian: Danish,
  Dutch, Finnish, French, Italian, Norwegian, Polish, Portuguese, Spanish and Swedish, as
  well as English and German. The remote's language decides (Settings > Language and region).
- Harmony One: a Sync keeps Screen Sounds and Screen Sensitivity as they are set on the
  remote. Freebeam reads both from the running remote before it builds.

### Fixed
- Harmony One: the Backup button failed ("'OneSession' object has no attribute
  'read_file'"). It now reads the One's configuration.

## [0.0.8] - 2026-12-12

The Harmony One gets Logitech's own letters, German screens and a Help key that asks what
is still wrong.

### Added
- Harmony One: the screens are in German when the remote's language is German (Settings >
  Language and region > Remote language), otherwise in English.
- Harmony One: Help in an activity first sends again what is safe to repeat (discrete power,
  inputs, no toggles), then asks "Was the problem fixed?". On No it asks for each device
  whether it is on and on the right input, and sends that one command again.
- Harmony One: devices whose input is chosen in a menu (Source, Down as often as needed,
  OK) switch their input in activities.
- Harmony One: the clock shows 24 hours, except on a remote set to the United States.
- A window with the sync's log opens when a sync fails or leaves out something the remote
  cannot do.

### Changed
- Harmony One: text is drawn from Logitech's bitmap letters (Arial), pixel for pixel, no
  longer from a scaled outline font. A One build is about 5 seconds faster.
- Harmony One: a pause at the end of a device's power toggle becomes the wait after the
  device instead of being left out.
- The Sync button is 200 px wide in every language and only narrows in a small window.
- Every dropdown in Settings has the same width.
- Device settings keep the section chosen in "What settings do you want to change?" after a
  change and when another device is picked.

### Fixed
- Harmony Touch: own background pictures and favourite logos were sent in full on every sync.
  An unchanged picture is now answered as unchanged.
- Harmony One: a power-off question whose device name wraps onto two lines stopped the
  build of German screens.

## [0.0.7] - 2026-12-10

The Harmony One, tried on a real remote: its screens in Logitech's look, power that waits
for switched sockets, and a Help key that sends again what is safe to repeat.

### Added
- Harmony One: Remote > Copy Setup from Another Remote takes the devices and activities of a
  remote saved on this computer, for example a Harmony Touch. Restoring a Touch backup while
  a One is connected does the same.
- Harmony One: a backup of the One can be written back to it.
- Harmony One: an activity's screen shows the Touch activity's on-screen buttons, six to a
  page. Number buttons and commands on the One's own keys are left out.
- Harmony One: Help during an activity sends the power-on of every device that is not
  switched by a toggle and every input chosen by one command again.
- Harmony One: devices switched by a socket (device type 24) wait for it. The sockets
  switch on first; the other devices follow after the sockets' delay between devices. On
  power off the sockets switch last, 3 seconds after the others.

### Changed
- Harmony One screens use Logitech's pictures: status bar, battery, settings buttons,
  device boxes and device pictures, from a picture set that can be swapped. Text is set in
  Droid Sans; activity rows keep white icons.
- Harmony One: device and activity names keep their umlauts.
- Harmony One: a name that does not fit a row of the activity menu cannot be typed while a
  One is the remote, and an older one is cut to the row when built.
- Harmony One sync writes every block and reads them back once at the end, as Logitech's
  software did: about 1.5 minutes instead of 4. A block that does not read back is written
  again. One progress bar runs from building to the end.
- The setup guide names the connected remote instead of always the Harmony Touch.

### Fixed
- Harmony One: every One was keyed "EEEEEEEE-…", a field that is the same on all of them.
  Freebeam now uses the One's own ID and moves saved data on the first connection.
- Harmony One: what a Sync wrote stayed pending and was not saved for the remote.
- Harmony One: a device with a slash in its model name, a toggle device with empty power
  lists or an input chosen through a menu stopped the build.
- Harmony One: reading back after a Sync lost data now and then ("flash chunk out of
  sequence") and wrote blocks again. Freebeam now reads in pieces small enough that macOS
  keeps every report.

### Known issue
- Harmony One: right after the batteries go in or a Sync, the screen shows coloured stripes for
  2 to 3 seconds before the usual screen.

## [0.0.6] - 2026-12-09

A first sync for the Harmony One, new background pictures for the remote's screen, and IR
codes from Flipper Zero files.

### Added
- Harmony One: Freebeam connects to it over USB, saves its configuration as a backup on
  first contact, builds a new configuration on your computer with a bundled compiler and
  writes it over USB. This sync has not run on a real Harmony One yet. The One's keys
  follow each activity's devices and roles; single key changes are not written to it yet.
- Every Logitech Harmony remote is recognised on USB. The Harmony 800, 200, 300 and 350
  are named and drawn but cannot sync yet; the 600-700 is recognised but not supported
  yet.
- Settings: "Freebeam pictures" offers 20 background pictures made for Freebeam. They are
  dark enough for the remote's white text and work on every model with a background
  picture: Harmony Touch, Touch Plus, Ultimate, Ultimate One, Ultimate Home, Elite and
  950. A picture you already added is selected again, not added twice.
- Home: click the screen of the drawn remote to choose a background picture.
- Devices: "Import from IR File" adds commands from a Flipper Zero, IRDB or Bruce `.ir`
  file, for devices the Logitech catalog does not have or commands their code set lacks.
  It reads NEC, NECext, NEC42, Samsung32, RC5, RC5X, RC6, Sony SIRC 12/15/20, Kaseikyo,
  RCA, Pioneer and raw signals. You can rename each command before it is added, and the
  whole import is one change you can undo. The button is on the Commands tab and, for a
  device without codes, in "Commands to Teach".

### Changed
- Background pictures are dithered for the remote's 16-bit screen, so colour gradients no
  longer show steps. Pictures added before this version keep their steps; add them again.
- The Harmony Elite and 950 carry Logitech's own names. Freebeam called them "Elite Plus"
  and "Elite".
- The mouse wheel and two-finger swipe scroll the page. They no longer change a list box,
  number field or slider that happens to be under the pointer.
- Keys tab: the drawing and the key settings sit side by side and fit a small window.
  Short press, long press and both share one row, or two in a narrow window.
- Narrow windows: long names in the device and activity lists no longer run into the next
  row, and the Activities and Devices pages fit a window 960 pixels wide without scrolling
  sideways.
- The download is 17 to 20 MB larger: it carries the V8 engine the Harmony One's compiler
  runs on.

## [0.0.5] - 2026-12-07

Simpler to use, and favorite channels come straight from your TV provider.

### Added
- Favorites: "Add channel" can look up your TV provider, as MyHarmony did: country,
  postal code, provider. Pick any number of its channels; each arrives with its number,
  name and logo. No sign-in needed; only the country and postal code are sent to Logitech.
- Favorites: select several channels at once, right-click for every command, and remove
  with the Delete key.

### Changed
- Without Expert mode the app shows less: resetting the remote, storage, the model preview,
  Wi-Fi and rarely needed menu entries move to Expert mode. Device settings ask which
  settings you want to change and show only that part.
- Buttons no longer end in "…"; menus keep it.
- Website: the remote is "programmed", not "set up".

## [0.0.4] - 2026-12-06

The third public beta. Favorite channels, sequences and firmware updates now work on the
Logitech Harmony Touch, and devices fetched from Logitech arrive complete.

### Added
- Favorite channels: Sync writes them to the remote. Like MyHarmony, they belong to the
  Watch TV activity; "Create Watch TV activity…" sets one up if there is none. Own channel
  logos go to the remote too, and "Load logos from Logitech" fetches the station logos of
  favorites from a provider lineup.
- Firmware: "Install firmware file…" on the Home page updates or reinstalls the remote's
  firmware from a .hfw2 file. "Firmware folder…" shows where to put such a file.
- Devices: "Replace…" swaps a device for another model or another version. Activities,
  buttons, long and double presses, sequences and inputs move to the new device wherever it
  has the same command or input.
- Settings > Storage: "Open…" shows the device database by manufacturer or by search, and the
  devices added last. For each device it says whether its inputs and IR timing are complete.
- Settings: own background pictures show as thumbnails, with a preview of the chosen one.
- Fetching from Logitech can be allowed for good, when signing in or when Freebeam asks. It
  stays allowed until you sign out.

### Changed
- Sync writes everything you changed: favorites, logos, sequences, the remote's language and
  region, and own pictures. Nothing is held back any more.
- Sync is open for every USB remote, not only the Logitech Harmony Touch. The other models are
  not tested on hardware yet, so make a backup first.
- Full Reset restores the favorite channels too.

### Fixed
- A device fetched from Logitech came without its IR timing and inputs, so Sync refused it
  and the remote could not control it. Freebeam now fetches both.
- Favorite channels were lost from the saved configuration after every read and Sync.
- Sync checks the remote's answers more strictly: the clock write, the final "Finished"
  message and the full length of every file read.
- The sequences list names the touch button instead of showing its number.
- Fetching a device from Logitech shows each step with a progress bar, and Next stays locked
  until it is done. Before, nothing showed, and every click on Next started the fetch again.
- The "123" number pad button on the touch screen can be deleted, as on the remote itself.

### Still waiting for a hardware test
- Learning IR commands from the original remote
- Logos from Logitech, remote language and background pictures
- Sync for all remotes other than the Logitech Harmony Touch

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
