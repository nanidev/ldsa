# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
the project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.1] - 2026-12-14

### Fixed

- **Linux bridge FPS telemetry.** Server setup and access repair now give an existing bridge configuration to the LDSA service account with owner-only permissions and keep it that way during permission repairs. After upgrading an existing Linux install, run `sudo /opt/dayz-admin/setup-server.sh --repair-access --root <server-folder> --group <server-group>` once, then restart the game server. This repairs stale files without exposing the bridge secret to the shared server group.

## [0.4.0] - 2026-12-14

### Added

- **Daily LDSA updates.** Checks for signed app updates once a day by default, with a switch in Settings. Supported Windows and Linux service installations install updates without stopping DayZ.
- **DayZ server update controls.** See when an LDSA-managed server is behind and choose a manual or optional automatic update. Updates run only while the server is stopped and never interrupt a running game.

### Improved

- **Clearer server recovery.** The dashboard reports unexpected stops and recovery attempts, and distinguishes connection problems from a server that is still starting.
- **Safer server handover.** Setup warns when another service already manages a server and requires an explicit handover, helping avoid duplicate launches.
- **Linux server access.** Setup maintains access to the configured server's settings, saves and mod folders without changing their contents.

### Fixed

- **Mod removal during recovery.** A pending restart can be canceled before uninstalling, and managed mod folders remain accessible for removal when the game is stopped.

### Notes

- **DayZ server updates are a preview.** Update checks and installation have not yet been verified with a live Steam account and a real DayZ update. Back up your server before applying an update.

## [0.3.1] - 2026-12-12

### Fixed

- **Common-place shortcuts on custom server layouts.** Mission and mod folders are now found under the configured DayZ working directory, not only directly under the server root.

## [0.3.0] - 2026-12-07

### Added

- **A new look, with light and dark themes.** The whole app has been redesigned: cleaner layouts, clearer text, refreshed buttons, badges, tables and dialogs. A switch at the bottom of the sidebar picks Match system (the new default), Light or Dark, and remembers your choice. Maps stay dark in both themes, Mods has its own icon, and small screens fit better.
- **Workshop mods.** Connect your Steam account in the app, then install and update Steam Workshop mods without leaving LDSA. Downloads can finish while the server is running and are installed when it is stopped. You can also turn on automatic update checks, off by default. LDSA never restarts your server by itself, and a downloaded mod is not turned on until you tick it.
- **One Mods page.** Mods, the Steam account and Workshop now share a single page. Mods are grouped into those loading at the next start and those installed but not loading, each labelled as Workshop managed or not. You can uninstall a mod from the page, and the Steam card shows who is signed in.

### Fixed

- **Buttons showed garbled characters while working.** Install now and Discard now show a proper ellipsis.
- **Removing or discarding a mod could fail on some Linux installs.** It now works as expected.

## [0.2.4] - 2026-12-07

### Fixed

- **Mod list could not be saved when the bridge was installed in `servermods`.** LDSA now recognizes that bridge path, no longer marks it as a missing mod, and avoids adding the bridge twice to the start command. Restart the game server to apply the corrected command.

## [0.2.3] - 2026-12-06

### Added

- **Start command and mods on the config page.** For a server LDSA starts, the config page shows the start command the next start uses, with sensitive values hidden, plus the mod list.
- **Bridge mod toggle.** For a server LDSA starts, "Turn on bridge mod" installs the bridge mod that ships with LDSA and connects it to LDSA automatically. "Turn off bridge mod" removes it. Nothing needs typing. A restart of the game server is needed after turning it on or off.
- **Mod list on the config page.** For a server LDSA starts, a Mods card lists the mods found in the server folder. Tick the mods the next start should load, and label each one Client and server (players download it) or Server only (players do not need it). Mods load in the order they were ticked. Mods in the start command but missing from the folder are marked Not found and can be unticked. The bridge mod keeps its own switch. Steam Workshop mods are not downloaded by LDSA.

### Fixed

- **RCON never started on servers LDSA set up.** BattlEye could not find its settings, so RCON timed out while the game ran. LDSA now points the game at them on each start when needed. Servers set up earlier get this on their next start; no re-adding needed. Restart the game server for the change to take effect.
- **Bridge connection failed when LDSA ran on a non-default port.** The bridge now connects to LDSA on the port it actually uses. Servers set up before this fix get it on their next start.
- **Server FPS missing because the bridge was out of date.** Every start now refreshes the bridge mod's settings and, when the game is not running, its files. A new release's bridge files reach the server on a full stop and start, not on Restart.
- **RCON kept reconnecting after Stop.** LDSA now keeps RCON connected only while the game is starting, running, or stopping. After Stop, it closes the connection and stops retrying until the server starts again. A server LDSA does not start itself has RCON off until it is started.
- **"Not allowed to write serverDZ.cfg" for a file the server has open.** While the game runs, it keeps the config file open, so LDSA could not save it and blamed permissions. The config page now says the file is open in another program, and the save is refused with that reason. Stop the server to edit it.
- **Bridge mod reported as missing while it was connected.** The Server FPS chart said to install the bridge mod even when the bridge was connected. It now says frame data is on its way, and the install hint appears only when the bridge is not connected.
- **Bridge files copied over a running game.** When LDSA restarted and took over a game that was already running, the start-time refresh tried to copy the bridge files while the game held them. It now checks for a running game before adoption and skips the copy.
- **A stuck server showed as Running.** The status only checked that the game process existed. A process that never answered RCON now shows "Starting" for up to five minutes after launch, then "Not responding", with a notice to check the server log and restart it. Restart stays available; nothing restarts automatically.

## [0.2.2] - 2026-12-06

### Fixed

- **Restart after adding a server (Windows service).** Choosing "Restart" after setting up a server stopped LDSA and left it stopped. It now starts again by itself a few seconds later.

## [0.2.1] - 2026-12-06

### Added

- **Copy buttons.** Copy a player's Steam64 id or BattlEye GUID with one click.
- **Page names in the browser tab.** The tab shows which page is open, so several LDSA tabs are easy to tell apart.
- **Sign-in hint.** The sign-in page now says where to find the one-time owner password on a new install.
- **Easier new-version notice.** It is still off by default, but now needs only one setting to turn on, Settings shows whether it is on, and the Windows installer has an unticked option for it.

### Fixed

- **Windows installer.** The "show the one-time owner password" option on the last page failed with a permission error. It now opens the file with administrator rights.
- **Windows installer without the service.** Starting LDSA from the Start menu could not write to its data folder. The account that ran the setup now has access to it.

## [0.2.0] - 2026-12-04

### Added

- **Delete files and folders.** Select items in the file manager, or everything shown, and delete them after a warning.
- **Recycle bin.** Deleted files can be restored for 30 days. You can also delete for good or empty the bin.
- **Chart readouts.** Hover or touch the Players and Server FPS charts on the Overview to see the exact value and time.
- **Server issues filter.** Hide issues from vanilla or unknown sources to focus on your mods.
- **Connecting to a VPS.** The install guide now explains how to open the web interface on a remote server.

### Fixed

- **Automations.** Unsaved changes are now clearly marked and kept when you switch pages.
- **Charts.** The start and end labels now show the date, and small scales no longer repeat a number.

## [0.1.0] - 2026-12-04

The first public release. LDSA is free for one server; supporter features are administration tools that need a license.

### Free edition

- **Live control.** Console over BattlEye RCON, log tailing, who is online, kick and ban with durations, messages, and scheduled restarts with a countdown players see.
- **Player profiles.** Name history, sessions, kills and deaths, weapons, where hits land, notes and tags.
- **Activity map.** Drawn from your own mission files: building density, infected territories, player spawns, heli crashes, gas zones and town names, with heat maps of kills, deaths and placements. No game assets are bundled; use the optional bridge mod for a terrain survey or your own map image.
- **Spawn zone editor.** Move player spawns, infected, animals, events such as heli crashes and convoys, and gas zones on the map. Drag, resize or type exact numbers, with undo and checks as you edit. A save with errors is refused, warnings never block, files are backed up before every save and nothing the editor does not know is lost.
- **Config and files.** A config editor with ranges and plain explanations, and a file manager confined to your server folder. Every save keeps a backup.
- **Stability tools.** Process control with a restart budget, verified database backups on a schedule, a script error monitor that groups what the engine and your mods complain about, and a performance advisor.
- **Roles and audit.** Owner, Admin, Moderator and Viewer, enforced by the service, and an audit log of every change.
- **DayZ server installer and guided tour.** Install, update and verify the DayZ server with Valve's SteamCMD from the setup wizard. It needs a Steam account that owns DayZ, signed in once in Steam's own window; LDSA never sees the password. A short, skippable tour shows where everything lives.
- **Installers.** A Windows setup wizard (`dayz-server-admin-<version>-win-x64-setup.exe`, service option, settings and data kept on update) and a Linux archive with `install.sh` for a systemd service.
- **Privacy.** The free edition sends nothing and has no telemetry. The update check and Discord alerts are off until you turn them on.

### Supporter edition

- **Automations.** Rules that run by themselves: remind players before a restart, greet each player who joins, tell your admins on Discord when the server fills up or goes quiet, or restart after a countdown when it has been empty for a while. Seven ready-made rules or your own from a trigger, up to four steps and optional conditions, with a pause between runs, a daily cap and a Preview. Everything is off until you switch it on.
- **Detections.** Patterns such as hits through walls, instant aim snaps or impossible vehicle speed, with the evidence and the legitimate play that can look the same. You review; nothing is banned automatically.
- **Replay and combat analytics.** Watch a fight back with positions, hits, distances and weapons, see where hits land, and compare a player with the server as a whole.
- **Economy health and weather director.** Spot a drifting loot economy, and run the weather you want with the optional bridge mod. An already running director can always be switched off.
- **Licenses and accounts.** A license covers the servers you bought. A key is emailed after purchase; paste it in Settings, License, press Apply and sign in with Discord once to link it. Renewals and extra servers arrive by themselves. A free trial key lasts at most 3 days, and a buyer gets one trial. An expired or withdrawn license switches the extras off and never touches your data.
- **License check.** A supporter installation checks in about once a day. It never sends server names, players or logs; the privacy notice lists exactly what it contains.

### Legal

- The license agreement, terms of sale and privacy notice are in `legal/`. They are drafts that a lawyer has not yet reviewed.
