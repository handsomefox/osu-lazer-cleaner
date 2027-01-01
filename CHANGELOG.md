# Changelog

## 1.8.4

- Use the app's Windows manifest, which earlier builds stored under a name that Windows ignores. It
  lets the app open paths longer than 260 characters on systems that allow them.
- Update the libraries that draw the window, list folders, and call Windows, along with smaller
  dependencies. A folder that is swapped for a link while the app scans it is no longer followed.

## 1.8.3

- **Unreferenced files** says that most of them go away on their own the next time osu!lazer starts.
- Update the libraries that read JSON, check file hashes, and handle dates, along with smaller
  dependencies. The JSON library update clears three security advisories: RUSTSEC-2026-0649,
  RUSTSEC-2026-0650, and RUSTSEC-2026-0659.

## 1.8.2

- Scan and clean libraries from osu!lazer 2026.1203.0 and later. Those versions moved the
  database to schema 53, and 1.8.1 refused to open it with "unsupported osu!lazer schema 53".
- Update the library that handles dates.

## 1.8.1

- Update the libraries that list folders, handle dates, unpack app updates, and read web
  addresses, along with smaller dependencies. The web address library update clears a security
  advisory, RUSTSEC-2026-0592.
- Build with Rust 1.100.1.

## 1.8.0

- On Windows, opening osu!lazer Cleaner while it is already open brings the open window to the
  front instead of starting a second copy.
- Cleaning, restoring, and compacting refuse to start while osu!lazer is running, and their
  buttons stay disabled until you close it. osu!lazer saves a new file into the library before it
  records the file in the database, so a clean in between could remove a file the game was still
  importing.
- **Unreferenced files** lists only files that have not changed for at least 10 minutes. A clean
  started from an older scan stops if one of those files changed since, and asks you to scan again.
- A file in `files/` whose name is a real file's name in uppercase is no longer listed under
  **Unreferenced files**. On Windows that name opens the same file osu!lazer uses, so cleaning it
  removed a file the game still needed. A snapshot an older version took of such a file can still
  be restored.
- Compacting keeps every older copy of `client.realm` when the database is not rewritten. It
  removed the oldest copy even then.
- The cleaner never upgrades `client.realm` to a newer Realm file format. A database in an older
  format fails to open instead.
- Running the Linux build under WSL to clean a Windows osu! install is no longer supported; use the
  Windows build.

## 1.7.7

- A snapshot keeps its own copy of a file that another beatmap set still used when it was cleaned.
  If you later deleted that other set in osu!lazer, the game removed the file and the snapshot could
  not be restored.
- Storyboards that name their art through `[Variables]`, such as `$sprite=star.png`, are read the
  way osu!lazer reads them, including a variable given a new value partway through. That art was
  listed under **Skin elements** and could be removed.
- A beatmap set whose difficulty or storyboard file cannot be read is left out of the scan, and the
  status line says how many. Its storyboard art could be listed as skin elements.
- A clean refuses a file that became a beatmap's background in the editor after the scan.
- **Keep all shown** and **Clean all shown** change only the 500 sets the list shows, not matches
  below the limit.
- After a clean, compaction, restore, or delete fails, the window stays locked until the snapshot
  list is read again. An operation started in that moment could look finished while it still ran.
- F5 does nothing while a question is open, and a question cannot start an operation while another
  runs. Pressing F5 under the clean question could make a running clean look finished.
- Closing the window during a clean, restore, or delete always asks first. Closing it from the
  taskbar while minimized brings it back with the question, and closing it again while the question
  is open no longer closes it.
- Updates installed from this version on are safer with two copies of the app open. A copy that
  starts while another installs an update no longer deletes that download, and a copy that finds
  another copy already installed an update asks you to restart instead of installing its own, which
  could be older. Files you keep beside the app, and logs you renamed to keep, are no longer deleted
  at startup.

## 1.7.6

- Keep a background that an old beatmap names in a video event, such as `1,0,"bg.jpg"`. osu!lazer
  shows it as the background, but the cleaner listed it under **Videos**, so cleaning videos could
  remove it.
- List storyboard art that has a skin element's name, such as `star.png`, under **Storyboards**.
  A set was not read when its only unexplained files had skin names, so cleaning skin elements
  could remove storyboard art.
- Compare filenames without regard to case on restore, the way osu!lazer looks files up.
  Restoring `BG.JPG` after the editor had added a different `bg.jpg` gave the set both files, and
  osu!lazer then could not open either. The same content under another case now counts as already
  restored, and different content keeps the snapshot.
- Write log lines to the console when today's log file cannot be opened, instead of dropping them.
- Opening a second copy of the app while the first has an update waiting no longer deletes the
  first copy's download.

## 1.7.5

- **Check for updates** in **About** checks GitHub right away as it opens the update window. It
  only opened the window.
- Cap each day's log file at 10 MiB, so a runaway log cannot fill the disk.
- Get the self-updater, the update window, logging, and the folder lookups from [handsomefox/app-internals](https://github.com/handsomefox/app-internals),
  which all five apps share, instead of a copy inside this app.

## 1.7.4

- Get the self-updater from its own repository, [handsomefox/app-update](https://github.com/handsomefox/app-update), instead of a copy
  inside this app. Checking for, downloading, and installing an update work as before.

## 1.7.3

- Remove the command-line interface. osu!lazer Cleaner now only opens its window, and ignores
  any arguments.
- Remove a snapshot from the list when it no longer exists, for example after its folder was
  deleted by hand. Clicking it failed every time.
- After a compaction, keep the controls locked until the new database copy is listed.
- Say so when the background worker stops unexpectedly. The window showed a spinner forever.
- Log how long a snapshot deletion took.
- Refuse an app update whose checksum on GitHub cannot be read, instead of skipping that check.
- Retry putting the current version back when installing an app update fails.

## 1.7.2

- New installs check for a new version each time the window opens. Existing installs keep their
  setting. To change it, open **About** > **App updates**.
- Keep a found update visible after a restart. With a check period of a day or longer, a restart
  hid the new version until the next check was due.
- Remove the line in **App updates** that said no check had run, which appeared beside the time
  of the last check.

## 1.7.1

- Give osu!lazer Cleaner a new icon.
- Update eframe and egui_extras to 0.37. The first launch after this update opens at the default
  window size and position. Later launches remember the window again.
- Update flate2 to 1.1.10, sha2 to 0.11.1, and zip to 9.2.0.

## 1.7.0

- osu!lazer Cleaner can now update itself from its GitHub releases, on Windows and Linux. It
  checks once a day, and when a new version is out, a chip in the header names it. Click the chip
  to read what changed since your version, then download the update, skip that version, or leave
  it for later. The download must match its published SHA-256 checksums before it replaces the
  app, and a restart finishes the install. A restart waits for a running scan, clean, restore, or
  snapshot delete. To check more or less often, or never, open **About** > **App updates**. The
  command line never checks.
- Getting 1.7.0 itself is still a manual download. Later versions install from inside the app.

## 1.6.5

- Retry the Linux release build's package install when a mirror stalls, which used to hang the
  build. The app is unchanged from 1.6.4.

## 1.6.4

- Replace the yanked clipboard-win 5.4.1 with 5.4.3.

## 1.6.3

- Update jiff to 0.2.38, serde_json to 1.0.154, and embed-resource to 3.0.12.

## 1.6.2

- Update thiserror to 2.0.21, and replace the yanked yoke-derive 0.8.3 with 0.8.4.

## 1.6.1

- Fix the **Project page** link in About, which did not open.

## 1.6.0

- Update egui to 0.36.2, along with smaller dependencies.

## 1.5.1

- Ship `osu-lazer-cleaner-<version>-windows-x86_64.zip` and
  `osu-lazer-cleaner-<version>-linux-x86_64.tar.gz`, beside a `SHA256SUMS` file. Each archive
  holds a folder of the same name with the executable, `README.md`, and `LICENSE` in it. The
  Windows executable used to be `osu!lazer Cleaner.exe`, and was also attached on its own. It
  is now `osu-lazer-cleaner.exe`, and Windows still shows it as osu!lazer Cleaner.

## 1.5.0

- Ship a Linux build, `osu-lazer-cleaner-linux-x86_64.tar.gz`, beside the Windows one. It runs
  on glibc 2.35 or later, which is Ubuntu 22.04 and anything newer, and opens its window on
  X11 or Wayland.
- Find a library under `$XDG_DATA_HOME/osu`, where osu!lazer puts it when that variable is set,
  and in the Flathub build's `~/.var/app/sh.ppy.osu/data/osu`, as well as in
  `~/.local/share/osu`.
- Write the log under `$XDG_DATA_HOME/osu-lazer-cleaner` on Linux, rather than always under
  `~/.local/share`.
- Keep the right-hand column of the snapshots screen inside the window. At 1024 pixels wide its
  paragraphs ran off the edge and lost the last words of each line.

## 1.4.0

- Keep the copies of `client.realm` taken before a compaction, each named for when it was taken,
  instead of one copy that the next compaction overwrote. The newest three are kept. The
  snapshots screen lists them and deletes them one at a time.
- Open the log folder from the About window through the shell. The button did nothing on
  Windows, and said so only in the log it was meant to open.
- Say what is under way on the clean screen while a clean runs, rather than falling back to
  "Nothing scanned yet" over a status line counting files into a snapshot.
- Say when a restore or a snapshot deletion finishes. The status line used to keep the last
  progress message, so a finished restore read as though it had stopped three files short.
- Drop the scan results after a restore, which puts back files the scan was taken without.
- Line the title up with the buttons beside it, and run the osu!lazer warning to the full width.

## 1.3.0

- Fix the totals blanking to zero when the beatmap-set list opens, and the tick that holds a set
  back doing nothing at all. The screen owns the plan while it draws, and the handlers that ran
  during the frame were reaching for a plan that was not there.
- Index each beatmap set's filenames once instead of folding the whole list on every lookup.
  A custom sample index re-ran that scan for every timing point and every hit object naming one,
  which on a set with a thousand files was hundreds of millions of comparisons. The scan log now
  reports the files opened and the bytes read.
- Move the button that starts a clean to a bar of its own above the status line, so a long
  category list cannot scroll it out of reach.
- Give the categories a larger name, and line their beatmap-set buttons up down the table.
- Centre the empty screen on the one thing there is to do.
- Split the snapshots screen: snapshots on the left, the database and its compaction on the
  right, which now says up front that compacting keeps a copy of `client.realm`.
- Stop labels rendering as selected text when a drag passes over them.

## 1.2.1

- Log every operation with its outcome, duration, and throughput: library discovery, scans with
  their phase timings, cleans, restores, snapshot deletions, and compaction.
- Log failures with the whole error chain. Every failure the window reported reached the screen
  and nothing else, so an attached log could not explain one.
- Write the command line's log to the same file as the window, at `info`, while stderr keeps
  showing warnings only.
- Add per-blob detail under `RUST_LOG=debug`.

## 1.2.0

- Give the executable and the window an icon.
- Set the interface in Inter, and put Phosphor glyphs on the screens, categories, and actions.
- Add an About window carrying the version, the font licences, the project link, and a button
  that opens the log folder.
- Write one dated log file per day and keep the last seven, instead of truncating a single file
  on every run. The files move into `%LOCALAPPDATA%\osu-lazer-cleaner\logs`.
- Ask Windows where `AppData` lives instead of reading the environment, so a redirected profile
  still finds osu!lazer's library and this tool's own data.
- Reopen on the screen the window was closed on.
- Declare `longPathAware` and per-monitor DPI awareness in the Windows manifest.

## 1.1.0

- Match background, storyboard, video, and hitsound references without regard to filename case.
  A background also used by a storyboard stays in the background category.
- Retain snapshot links until a restore commits. Hard-link restores need no second copy of the
  blob contents. Interrupted version 1.0 restores can verify and reuse files already moved.
- Refuse corrupt restore destinations and missing shared blobs before committing restored references.
- Refuse snapshot deletion when another retained snapshot depends on its files.
- Recheck file reference counts under the database write lock before removing library links.
  Serialize cleaner operations for each library.
- Flush recovery files and directory metadata before committing database changes. Use a
  write-through rename for snapshot publication on Windows.
- Return JSON for every command that accepts `--json`, including compact, restore, and delete.
  Keep the `scan --dump` status message off stdout.
- Rebuild Realm when its vendored implementation or build inputs change.

## 1.0.0

- Initial release with desktop and command-line interfaces, content categories, reversible
  snapshots, and database compaction.
