# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
the project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- **A supporter key now needs a linked Discord account to switch features on.** Pasting a key alone is no longer enough: the license service must confirm it and the license must be linked to an account (automatic when the Discord email matches the purchase email, otherwise one sign-in in Settings > License). This ties every license to a person who can see and free its seats. With `Licensing:OnlineCheck=false` supporter features cannot be activated. An activated installation keeps working through a service outage for 30 days. See `docs/SUPPORTER.md`.
- **Renewals and upgrades arrive by themselves.** The license service sends back the newest key at each check-in, so a renewal or extra servers need no pasting. Quantity changes are made in the Stripe customer portal (new "Add servers / manage billing" link in Settings > License, on the account page and on the thanks page); the seats equal the quantity bought.
- **Supporter edition now includes the insights tools.** Cheat detection and risk scores, moment replay and fight history, hit zones and per-player combat analytics, economy health and the weather director need a supporter license . Recording is unaffected, so history appears when a license is added. The free edition keeps everything else: console, players, bans, roles, audit log, backups, config and file editors, map, crash monitor, performance advisor and restarts.

### Fixed

- **The weather director is now a supporter feature, as documented.** Without a license it can no longer be turned on or changed (an already running director can still be switched off).
- The locked-feature message is the same on every page, with a link to the supporter page.
- The License card in Settings is now a compact two-column panel, and several pages no longer scroll sideways on narrow screens.
- A stop or restart that the browser gave up on could leave the supervisor half way; controls now finish.
- Alerts dropped by a full queue were remembered as duplicates and never re-sent.
- Cancelling a DayZ download could hang when steamcmd left a child running.
- Windows device names (`CON`, `NUL`, `COM1`...) are refused in file paths.
- A DayZ install that stopped at the Steam sign-in could not be retried because Steam's own folder was left behind.
- `--version` and `--help` print and exit instead of starting a daemon.
- A missing `/assets/...` file now answers 404 instead of the page.
- Vulnerability reports and all other contact go to support@ldsa.site.
- The bridge mod refuses an endpoint that is not on this machine.
- **Supporters can now find how to buy and activate.** Settings now opens with the License card, which for the free edition shows a "Become a supporter" panel: buy a license, then sign in with Discord to link it, or paste the key. The guided tour's Settings step says where it is. See `docs/SUPPORTER.md`.

### Added

- **Automations (supporter).** New Automations page: rules that run by themselves on a server. Remind players before a restart, greet each player who joins by name, tell your admins on Discord when the server fills up or goes quiet or comes back, or restart it after a countdown when it has been empty for a while. Start from one of seven ready-made rules or build your own from a trigger (times of day, every N minutes, server online, stopped or crashed, uptime, player count held for a while, player joins), up to four steps and optional conditions (days, time window, player range, uptime). Each rule has a pause between runs and a daily cap; everything is off until you switch it on, and Preview and Run now let you try a rule first. Rules can only talk to players, send a Discord message or start the normal restart countdown.
- **Spawn zone editor (free).** New Spawn zones page: move where new players spawn (fresh, hop, travel, groups and the game's distance settings), where infected and each animal species live, where events such as heli crashes and convoys may appear, and where the gas zones are. Drag markers on the map, resize territories, type exact numbers, undo, and see checks as you edit (a save with errors is refused, warnings do not block). Files are backed up before every save, nothing the editor does not know is lost, and the server reads them on its next start.
- **DayZ server installer and guided tour.** Install, update and verify the DayZ server from the app with Valve's SteamCMD (Setup wizard: "Install one for me", and Settings > DayZ server installations). It needs a Steam account that owns DayZ, signed in once in Steam's own window or terminal; LDSA never sees the password and stores only the account name. Valve is contacted only when you click. After an install the wizard continues straight into adding the server, then a short skippable guided tour opens (reopen it with "Take the tour" on the Dashboard). Installations can be updated, verified, added to LDSA or removed from the list; files are never deleted.
- **Supporter accounts and activation.** Sign in with Discord to link a supporter key, see which servers it runs on and remove one you no longer use; the app can also link a key through a short code (Settings > License). A supporter installation checks in about once a day (never server names, players or logs; the free edition sends nothing; `Licensing:OnlineCheck=false` turns it off). See `docs/SUPPORTER.md` and the privacy notice.
- **Legal texts.** `legal/EULA.txt` (shown in the Windows installer and shipped in every archive), `TERMS-OF-SALE.md` and `PRIVACY.md`. Drafts, not yet lawyer reviewed.
- **Supporter licenses.** A license covers a number of servers; the free edition is one server. A key is emailed after purchase. A license that has been withdrawn or has expired switches supporter features off, never your data. A free trial key lasts at most 3 days and ends without a grace period.

- **Windows setup wizard.** `dayz-server-admin-<version>-win-x64-setup.exe` installs LDSA as a service with a chosen data folder and port, keeps settings and data on update, and uninstalls cleanly.

- **Weather.** New Weather page: live cloud cover, rain, fog and wind from the bridge mod (0.7.0), presets for the mission's `cfgweather.xml` (new Weather group in the config editor), and an opt-in weather director in the mod that cycles seven kinds of weather with smooth transitions, a climate preset, intensity, pace, thunderstorm and morning-mist options. Off by default; stands down when the mission controls the weather; turning it off returns the game's own weather.

- **Economy health.** Bridge mod 0.6.0 counts live items, infected, animals and vehicles; the new Economy page compares them with the mission's types.xml and globals.xml (missing, below minimum, far above nominal, loot fill, infected and animal limits) and the Dashboard gets a one-line card. Read only.

### Changed

- **Smaller first load.** Pages other than sign-in, Dashboard and Players now load the first time they are opened. The code a browser needs before the first screen dropped from 148.9 kB to 100.7 kB gzip, and Vite's 500 kB chunk warning is gone. The bundle budget is now two numbers (first load 110 kB, all scripts 190 kB).
- **Player sessions track the bridge mod.** When the bridge reports a player the log never announced (for example a join while the daemon restarted), they are listed as online after two heartbeats; a session the mod no longer sees is closed after two heartbeats once it is 90 seconds old. Nothing changes while the log and the mod agree.
- Finished player sessions older than `Persistence:SessionRetentionDays` (default 365, `0` keeps them) are pruned with the other retention jobs. The audit trail stays append-only and is never pruned.
- The Linux service unit now uses `Restart=always` so an unexpected clean exit also brings LDSA back; `systemctl stop` still stops it.
- Activity map: zoom up to 10x (scroll wheel, pinch, the + and - buttons or double-click), drag to move, a live coordinate readout with the nearest town, and place labels that grow denser as you zoom in. The grid and scale bar follow the zoom. Hot spots are numbered pins on the map; hovering one in the list highlights its pin and clicking it zooms there.
- Map look: buildings are crisp blocks sized by density instead of blurred squares, infected territory is one merged region with a clean outline, contaminated zones are toxic-yellow with a warning icon, and kills, deaths and building markers are glowing dots instead of flat squares.

- Activity map visuals: contour lines on the terrain (stronger every fifth, faded on flat ground), a smooth shallow-to-deep sea, a larger map with a stronger frame, a scale bar and a north arrow. Overlay colours are clearer (infected pink, heli crashes orange squares, spawns blue diamonds).
- Hot spots now say which town they are near.
- UI polish: stacked cards on Config, Files, Player and Detections now have the same 16 px spacing as the other pages; the Dashboard's Live events moved under Online now so both columns end level and its text wraps instead of being cut; on phones the detection lines keep their Replay link and wrap, and log rows show the full text as a tooltip.

### Fixed

- The overlay toggles on the activity map did not show whether they were on: the chips had lost their state classes. On chips now have a filled swatch, a tinted background and bold text; off chips are hollow and muted.

### Added

- **Per-address rate limits for writes and heavy calls.** Besides the overall and sign-in budgets, each client now has a budget for requests that change something (`Security:RateLimit:WritePermitLimit`, 120 per minute) and for uploads, backups and exports (`HeavyPermitLimit`, 20). IPv6 clients are counted by /64 prefix. The first refusal in a window is logged.
- **Server issues page.** Script errors and warnings are read from each server's engine log and counted by message (one line for a message that repeats a thousand times), with the mod named when the message carries a script path, a "New since earlier runs" count, and per-run vs all-time totals. Crash logs are parsed into a readable report (cause, mod, detail). Discord can announce a new crash log and the first new script error of a run. A card on the Dashboard shows the state at a glance. New options `Logs:RptPattern`, `Logs:CrashPattern`, `Logs:MonitorIssues`, `Alerts:Discord:NotifyScriptErrors`; new `GET /servers/{id}/issues`, `/issues/summary`, `/crashes`.
- Place names on the activity map. Bridge mod 0.5.1 reads the world's own `CfgWorlds Names` list (306 places on Chernarus+) into `places.txt`; the map has Towns and Landmarks toggles, collision-free labels, and an Original names switch for worlds whose names are not Latin (Chernarus+ stores them in Cyrillic; they are shown in Latin letters by default).
- **Real coastline and relief on the activity map.** Bridge mod 0.5.0 surveys the ground once per world (160 x 160 samples of terrain height, sea and lakes, read only, spread over a few seconds after boot) into `terrain.txt` in the mod's profile folder; the map draws it as shaded relief under the buildings, with **Terrain** and **Buildings** toggles. Turn it off with `TerrainSurvey: false` in the mod's `Config.json`. Needs the updated mod and one server restart; without it the map looks as before. New `GET /servers/{id}/map/terrain`.
- **Staff are skipped by detections.** Give a player the `staff` tag (Profile card, **Skip detections**) and no rule raises, stores, shows or alerts anything for that account; their play is still recorded and old detections stay. The player API can filter by the tag (`?tag=staff`).
- **Places on the activity map.** Toggle infected territories, contaminated areas, fresh spawns and heli crash sites, read from the active mission's own files (`env/zombie_territories.xml`, `cfgeffectarea.json`, `cfgplayerspawnpoints.xml`, `cfgeventspawns.xml`). Buildings are drawn softer so towns read as areas. A broken or missing file just shows nothing for that kind.
- The activity map now sits on the server's real map: the buildings of the active mission, read from its own `mapgrouppos.xml`
  (so it follows `template` and works for vanilla and modded maps), a kilometre grid, and the world size taken from the mission
  instead of a fixed Chernarus+ size. Owners can upload their own map image (PNG, JPEG or WebP, up to 10 MB) to show behind the
  activity; LDSA does not ship the game's satellite imagery. New `GET /servers/{id}/map` and `GET/PUT/DELETE /servers/{id}/map/image`.- Logs and other text files (`.log`, `.RPT`, `.ADM`, scripts) open read only in the file manager, a big log from its end, with a
  find box and an errors-only filter; a sort by newest or largest and a Logs filter were added.
- Replays: a Back button, Previous/Next hit buttons, the player's name in the title, and a per-player **All fights** page
  (`GET /servers/{id}/replay/moments`) listing every fight with result, counts, opponents, weapons and a Replay link.
- File manager (Owner, permission `files.manage`): a Files page to browse the server folder, edit cfg, xml, json, c, txt, ini,
  csv and md files, upload text files and `.bikey` keys, and restore earlier versions. Common places (serverDZ.cfg, BattlEye
  config, mission files, profiles, mod settings, `@mod` folders) are suggested when they exist, with filters by type, name and
  age. Every save is backed up first (10 kept per file, outside the game folder), read back and audited without content; JSON
  and XML must be well formed; stale saves are refused. Programs, scripts and `.pbo` files cannot be uploaded and nothing can be
  deleted. `GET/PUT /servers/{id}/files...` endpoints; `enable-file-manager.sh` (Linux, root, `--undo`) lets LDSA write inside
  the server folder.
- Restarts and messages have their own page; the Dashboard only shows a frozen-server alert and a countdown note.
- Zombie hits are counted per body part next to player hits (Players/Zombies toggle on the hit map), and the player page shows
  "Hits through buildings: X of Y".
- Bridge mod 0.4.1.
- LDSA runs the game server out of the box. A new install has no server configured; the Dashboard offers a setup wizard
  (Owner, permission `servers.setup`) that finds the server, works out the start command, logs and RCON from what is installed,
  shows it, and stores it in `servers.json` after a confirmation. `GET /setup/discover`, `POST /setup/servers`, `POST
  /setup/restart` (the daemon exits with code 75 and the service manager starts it again), and a `setup` command for machines
  without the UI. `setup-server.sh` (Linux, root) shares the server folders, writes the systemd drop-in, hands over from the
  old unit with `--take-over`, and `--undo` reverses it.
- Restart schedule editor on the Dashboard and `PUT /servers/{id}/schedule`: presets, time zone, warning minutes and messages,
  applied at once without a restart and audited (`server.schedule`).
- Recovery: LDSA remembers the wanted state and starts the server after a reboot or power loss (`AutoStart` now defaults to
  true), takes over a server that is already running instead of starting a second one, and stops the server with `#shutdown`
  when systemd shuts the host down. Restarting or upgrading LDSA no longer stops the game server (`KillMode=process`); `TimeoutStopSec` is 75.

- Server config: the editor now also changes the performance settings. `dayzsetting.xml` job system (`maxcores`,
  `reservedcores`), `ZombieMaxCount` and `AnimalMaxCount` in `globals.xml`, and the `log_*` switches in `cfgeconomycore.xml`.
  XML files only have an existing value replaced (never an element added), with a backup and a read-back check per file.
  Suggestions from the Performance page now fill these settings too. **Breaking for API clients:** `GET /servers/{id}/config`
  returns `files[]` instead of `file`.
- Startup flags card (`GET/PUT /servers/{id}/launch`): `-adminLog`, `-freezeCheck`, `-doLogs`, `-netLog`, `-cpuCount` and
  `-limitFPS`, each labelled documented or community with a risk level. For a server LDSA starts, the choice is applied at every
  start without rewriting the configured command. For a server started elsewhere the card shows the state and the steps to
  apply in the start script. Audit action `launch.update`.
- `enable-config-editor.sh` also enables `dayzsetting.xml`, `globals.xml` and `cfgeconomycore.xml` of the server, and `--undo`
  restores them. Run it again after upgrading to make them writable.

- Config editor setup: `enable-config-editor.sh` (installed next to the program, `sudo` once) finds the running game server (or
  the `ServerRoot` LDSA is configured with), gives LDSA write access to just its `serverDZ.cfg`, restarts LDSA and verifies the
  write from inside the sandbox. Several servers (`--all`), a chosen group, and refusal of over-broad groups are supported.
  `--undo` restores each file's original mode and group. `install.sh --enable-config-editor` runs it. When editing is off, the page says why (permission or sandbox) and shows the
  exact command, and warns when the file was changed outside LDSA after a save.

- **Weather.** New Weather page: live cloud cover, rain, fog and wind from the bridge mod (0.7.0), presets for the mission's `cfgweather.xml` (new Weather group in the config editor), and an opt-in weather director in the mod that cycles seven kinds of weather with smooth transitions, a climate preset, intensity, pace, thunderstorm and morning-mist options. Off by default; stands down when the mission controls the weather; turning it off returns the game's own weather.

- **Economy health.** Bridge mod 0.6.0 counts live items, infected, animals and vehicles; the new Economy page compares them with the mission's types.xml and globals.xml (missing, below minimum, far above nominal, loot fill, infected and animal limits) and the Dashboard gets a one-line card. Read only.

### Changed

- Visual overhaul. The sidebar is grouped (Monitor, Protect, Server, Admin) with icons, a live server status chip and an account
  block with a role badge. Pages have a one-line description under the title. The dashboard now starts with the server (state,
  players, uptime, Start/Restart/Stop), then the overview, then a two-column layout of Security and live events beside who is
  online and the daemon. Colour carries meaning everywhere: event types, audit actions, roles, K/D, FPS and ping tiles, detection
  severity stripes and a gradient risk meter. Badges are soft-filled, tables highlight the row under the pointer, focus rings are
  consistent, and small labels are at least 12 px. Fixed a sideways scroll on narrow screens caused by hidden table labels.
- The Launch flags card compares each flag with the command line the running server was really started with: a flag shows
  "In use by the running server" once it is applied, instead of "Applies at next start" for ever. `-cpuCount` was always passed;
  the badge was misleading.
- Statistics: "Where hits land" is full width and shows players and zombies side by side. On the player page the hit views are
  named "Landed on players", "Taken from players" and "Taken from zombies" with a sentence for each, a column header says that
  the grey figure is all players on the server, and percentages keep one decimal everywhere (10.5 % no longer shows as 11 %).
- The Performance page no longer cites vykix.com. The `-limitFPS` advice now rests on Bohemia's patch notes and community
  reports only.
- Performance advisor: `-freezeCheck` is no longer listed as a finding (it is a stability option, not a performance gain).
  The Performance page's "What was checked" and "Sources" lists wrap long file names instead of overflowing.
- Suspects on the Detections overview use the player's current name, so a duplicate-name suffix such as "Survivor (2)" no
  longer shows up twice.
- Bridge mod 0.4.1: `item_spawn` ignores items created inside a player's inventory (a returning player's saved gear), and
  player-built structures count as blockers for the through-walls check.
- The hit map was redrawn and the Statistics "Where hits land" card is a normal card.
- Performance advisor: a `-limitFPS` cap is no longer offered as a documented fix. Bohemia documents it only for lowering CPU use
  on low-population servers, and owners report laggy driving with a cap, with no documented fix. It is now an optional,
  community-labelled note that tells you to test driving and remove the cap if it feels worse. A cap that is already set gets a
  note. A very low cap is a suggestion. Two claims the wiki does not make (a value of 0 switches the periodic logs off, and
  how login-queue values behave) were removed.

## [0.5.0] - unreleased

Cheat signals and moment replay. Bridge mod 0.4.0.

### Added

- **Per-address rate limits for writes and heavy calls.** Besides the overall and sign-in budgets, each client now has a budget for requests that change something (`Security:RateLimit:WritePermitLimit`, 120 per minute) and for uploads, backups and exports (`HeavyPermitLimit`, 20). IPv6 clients are counted by /64 prefix. The first refusal in a window is logged.
- **Server issues page.** Script errors and warnings are read from each server's engine log and counted by message (one line for a message that repeats a thousand times), with the mod named when the message carries a script path, a "New since earlier runs" count, and per-run vs all-time totals. Crash logs are parsed into a readable report (cause, mod, detail). Discord can announce a new crash log and the first new script error of a run. A card on the Dashboard shows the state at a glance. New options `Logs:RptPattern`, `Logs:CrashPattern`, `Logs:MonitorIssues`, `Alerts:Discord:NotifyScriptErrors`; new `GET /servers/{id}/issues`, `/issues/summary`, `/crashes`.
- Place names on the activity map. Bridge mod 0.5.1 reads the world's own `CfgWorlds Names` list (306 places on Chernarus+) into `places.txt`; the map has Towns and Landmarks toggles, collision-free labels, and an Original names switch for worlds whose names are not Latin (Chernarus+ stores them in Cyrillic; they are shown in Latin letters by default).

### Fixed

- The overlay toggles on the activity map did not show whether they were on: the chips had lost their state classes. On chips now have a filled swatch, a tinted background and bold text; off chips are hollow and muted.

- Server config editor (`GET/PUT /servers/{id}/config`, `POST /servers/{id}/config/restore`, new `config.edit` permission
  for Admin and Owner). It changes a fixed list of about 50 `serverDZ.cfg` settings with type and range checks, shows
  which ranges Bohemia documents and which are LDSA limits, offers the Performance page's suggestions with a Use button, and
  never touches passwords, ports, the mission or launch parameters. A save is refused if the file changed since it was
  opened, backs the old file up first (newest 20 kept, in LDSA's data folder), rewrites the file in place, reads it back
  (and rolls back if it differs) and is audited. See `docs/CONFIG-EDITOR.md` for the write access it needs.
- Performance page (`GET /servers/{id}/performance`, `settings.view`). It reads the game server's `serverDZ.cfg`,
  `dayzsetting.xml`, the mission's `globals.xml` and `cfgeconomycore.xml`, the BattlEye RCon password length and the launch
  parameters, adds the frame rate, player counts and uptime LDSA already stores, and the machine's cores, memory and load.
  It returns prioritised findings, each with what it is now, what to try, where to change it, a risk label, an evidence label
  (documented, official default, measured, community) and a link to its source, plus a count of checks that passed. It is
  read only, never returns a password (only its length) and never changes a file. Sources and caveats are in
  `docs/PERFORMANCE.md`. LDSA needs read access to `serverDZ.cfg` for the configuration checks.
- Kill and death tracking. A player's page has a Kills and deaths card (kills, deaths, K/D and PvP-only K/D, best and
  current streak, longest and average kill, range buckets, weapons with average and longest range, causes of death, the
  players they killed most and were killed by most, and a filterable log with weapon, range and position). Statistics gets
  a Recent deaths card for the whole server. Deaths are classified as player, infected, animal, fall, explosion, bled out,
  thirst, hunger, suicide or environment. New API: `GET /players/{id}/combat` and `GET /servers/{id}/deaths`
  (`players.view`). Migration 9 `CombatLogIndexes` adds three partial indexes that hold only kill and death rows. Weapon
  and range exist only for player kills; the game does not log them for anything else. Deaths logged before this version
  have no stored detail, so their cause is read from the raw log line.
- Admin UI overviews. Detections gets a summary (open, high, confirmed, dismissed), a per-day chart by severity,
  "Players to look at" ranked by a risk score, a by-rule breakdown that filters the list, and a Rules tab that
  explains every rule with its source, what else can cause it and how often it fired. The Dashboard gets a Security
  card and an Online now card, the player page opens with a Risk card, and the Statistics map has a hot-spot list.
  New API: `GET /detections/summary` and a `rule` filter on `GET /detections`. The detection rule catalog reports
  its `source` and minimum mod version, and the live metrics report the bridge `modVersion`.
- Seven detection rules: `through_walls`, `loot_reach`, `vehicle_speed`, `codelock_guessing`, `rpc_flood`,
  `duplicate_item` and `item_spawn` (20 rules in total), each with thresholds under `Analytics:Detection` and its innocent
  causes in the Detections catalog. They need bridge mod 0.4.0, which reports the signals as optional heartbeat fields
  (older mods keep working) and can switch each one off in its `Config.json`.
- Moment replay: `GET /servers/{id}/replay` and a Replay page (map, trails, hits and kills, play/pause, speed, scrubber),
  linked from every detection and the player page. Positions are heartbeat samples and are interpolated. Migration 8
  `PlayerTrack`, `Analytics:TrackRetentionHours` (48, `0` stops recording).

- **Weather.** New Weather page: live cloud cover, rain, fog and wind from the bridge mod (0.7.0), presets for the mission's `cfgweather.xml` (new Weather group in the config editor), and an opt-in weather director in the mod that cycles seven kinds of weather with smooth transitions, a climate preset, intensity, pace, thunderstorm and morning-mist options. Off by default; stands down when the mission controls the weather; turning it off returns the game's own weather.

- **Economy health.** Bridge mod 0.6.0 counts live items, infected, animals and vehicles; the new Economy page compares them with the mission's types.xml and globals.xml (missing, below minimum, far above nominal, loot fill, infected and animal limits) and the Dashboard gets a one-line card. Read only.

### Changed

- `through_walls` now judges the share of tested hits that went through a building (`WallHitPercent`, default 15 %) instead of
  a plain count, requires the head and pelvis rays to be blocked as well, and ignores clipping at a frame edge. The mod
  reports the number of tested hits (`wallChecks`). High severity from a 50 % share.
- Viewing a player's network addresses is audited once per person and player every ten minutes instead of on every refresh.
- The Statistics hit-zone card no longer clips its table.
- Stopping or restarting the daemon could stall for the whole shutdown timeout and then abort the process (exit code 134)
  on Linux. A blocked RCON receive is now ended by closing its socket, and the database writer no longer throws when the
  host's shutdown budget has run out; it finishes its last flush within a short grace period.
- Restarting the daemon took the full 15 s shutdown timeout whenever a browser had the live event stream open, because
  Kestrel waits for open requests and the stream never ended. Streams now close as soon as the application starts
  stopping; restarts take about a second.

## [0.4.0] - unreleased

Hit map.

### Added

- **Per-address rate limits for writes and heavy calls.** Besides the overall and sign-in budgets, each client now has a budget for requests that change something (`Security:RateLimit:WritePermitLimit`, 120 per minute) and for uploads, backups and exports (`HeavyPermitLimit`, 20). IPv6 clients are counted by /64 prefix. The first refusal in a window is logged.
- **Server issues page.** Script errors and warnings are read from each server's engine log and counted by message (one line for a message that repeats a thousand times), with the mod named when the message carries a script path, a "New since earlier runs" count, and per-run vs all-time totals. Crash logs are parsed into a readable report (cause, mod, detail). Discord can announce a new crash log and the first new script error of a run. A card on the Dashboard shows the state at a glance. New options `Logs:RptPattern`, `Logs:CrashPattern`, `Logs:MonitorIssues`, `Alerts:Discord:NotifyScriptErrors`; new `GET /servers/{id}/issues`, `/issues/summary`, `/crashes`.
- Place names on the activity map. Bridge mod 0.5.1 reads the world's own `CfgWorlds Names` list (306 places on Chernarus+) into `places.txt`; the map has Towns and Landmarks toggles, collision-free labels, and an Original names switch for worlds whose names are not Latin (Chernarus+ stores them in Cyrillic; they are shown in Latin letters by default).

### Fixed

- The overlay toggles on the activity map did not show whether they were on: the chips had lost their state classes. On chips now have a filled swatch, a tinted background and bold text; off chips are hollow and muted.

- A mannequin with per-body-part hit statistics on the player page (hits dealt and received, share, average damage, and
  the server average for comparison) and a server-wide hit map on the Statistics page. Built from the zone the ADM log
  already carries, so no mod change. Migration 7 counts the hits still in the event history.
- `GET /servers/{id}/hit-zones`; `GET /players/{id}/stats` returns `zones` and `baselines`.
- Messages to the game chat: a broadcast from the Dashboard and a private message from the player page
  (`POST /servers/{id}/say`, `POST /servers/{id}/players/{playerId}/message`), new permission `server.message`
  (Moderator and above), throttled per server and audited.
- Restarts with in-game warnings: a manual countdown (`POST` and `DELETE /servers/{id}/restart/countdown`) and daily
  `Schedule:RestartTimes` with a time zone, through the supervisor or an RCON shutdown. `GET /servers/{id}/operations`.
- Freeze watchdog (`Watchdog` options): flags a server whose bridge mod went silent while RCON is connected, with a
  Dashboard banner and a Discord alert; an automatic restart is opt-in.

## [0.3.0] - unreleased

Combat analytics and player identity.

### Added

- **Per-address rate limits for writes and heavy calls.** Besides the overall and sign-in budgets, each client now has a budget for requests that change something (`Security:RateLimit:WritePermitLimit`, 120 per minute) and for uploads, backups and exports (`HeavyPermitLimit`, 20). IPv6 clients are counted by /64 prefix. The first refusal in a window is logged.
- **Server issues page.** Script errors and warnings are read from each server's engine log and counted by message (one line for a message that repeats a thousand times), with the mod named when the message carries a script path, a "New since earlier runs" count, and per-run vs all-time totals. Crash logs are parsed into a readable report (cause, mod, detail). Discord can announce a new crash log and the first new script error of a run. A card on the Dashboard shows the state at a glance. New options `Logs:RptPattern`, `Logs:CrashPattern`, `Logs:MonitorIssues`, `Alerts:Discord:NotifyScriptErrors`; new `GET /servers/{id}/issues`, `/issues/summary`, `/crashes`.
- Place names on the activity map. Bridge mod 0.5.1 reads the world's own `CfgWorlds Names` list (306 places on Chernarus+) into `places.txt`; the map has Towns and Landmarks toggles, collision-free labels, and an Original names switch for worlds whose names are not Latin (Chernarus+ stores them in Cyrillic; they are shown in Latin letters by default).

### Fixed

- The overlay toggles on the activity map did not show whether they were on: the chips had lost their state classes. On chips now have a filled swatch, a tinted background and bold text; off chips are hollow and muted.

- Combat telemetry from bridge mod 0.3.0: shots, hits on players, head hits and fast bursts per player, stored per player
  and shown on the player page.
- Detection rules `accuracy`, `headshots_per_shot` and `fire_rate` (shotgun pellets excluded), and `ban_evasion`
  (a connection from an address used by an actively banned account).
- Steam64 id and BattlEye GUID on the player page, with a Steam profile link and the names the account has used. Search
  by Steam64 id.
- Optional network addresses (`Identity:StoreIpAddresses`, off by default): address history, linked accounts, retention
  (`IpRetentionDays`), the `players.identity` permission (Admin, Owner), audited views and an erase action.
- Kick and ban kick match the player by BattlEye GUID first and fall back to the name, so a shared name cannot kick the
  wrong person.

- **Weather.** New Weather page: live cloud cover, rain, fog and wind from the bridge mod (0.7.0), presets for the mission's `cfgweather.xml` (new Weather group in the config editor), and an opt-in weather director in the mod that cycles seven kinds of weather with smooth transitions, a climate preset, intensity, pace, thunderstorm and morning-mist options. Off by default; stands down when the mission controls the weather; turning it off returns the game's own weather.

- **Economy health.** Bridge mod 0.6.0 counts live items, infected, animals and vehicles; the new Economy page compares them with the mission's types.xml and globals.xml (missing, below minimum, far above nominal, loot fill, infected and animal limits) and the Dashboard gets a one-line card. Read only.

### Changed

- The bridge heartbeat carries the Steam64 id. The protocol stays at version 1; older mods keep working.

## [0.2.0] - unreleased

LDSA (Lightweight DayZ Server Admin) gets the logo and name, plus server telemetry, player statistics and detection.

### Added

- **Per-address rate limits for writes and heavy calls.** Besides the overall and sign-in budgets, each client now has a budget for requests that change something (`Security:RateLimit:WritePermitLimit`, 120 per minute) and for uploads, backups and exports (`HeavyPermitLimit`, 20). IPv6 clients are counted by /64 prefix. The first refusal in a window is logged.
- **Server issues page.** Script errors and warnings are read from each server's engine log and counted by message (one line for a message that repeats a thousand times), with the mod named when the message carries a script path, a "New since earlier runs" count, and per-run vs all-time totals. Crash logs are parsed into a readable report (cause, mod, detail). Discord can announce a new crash log and the first new script error of a run. A card on the Dashboard shows the state at a glance. New options `Logs:RptPattern`, `Logs:CrashPattern`, `Logs:MonitorIssues`, `Alerts:Discord:NotifyScriptErrors`; new `GET /servers/{id}/issues`, `/issues/summary`, `/crashes`.
- Place names on the activity map. Bridge mod 0.5.1 reads the world's own `CfgWorlds Names` list (306 places on Chernarus+) into `places.txt`; the map has Towns and Landmarks toggles, collision-free labels, and an Original names switch for worlds whose names are not Latin (Chernarus+ stores them in Cyrillic; they are shown in Latin letters by default).

### Fixed

- The overlay toggles on the activity map did not show whether they were on: the chips had lost their state classes. On chips now have a filled swatch, a tinted background and bold text; off chips are hollow and muted.

- `reset-password [username]` offline recovery command: prints a new random password, signs the account out, clears
  lockouts and forces a change at next sign-in. Refuses to run while the daemon is up.
- Server overview on the dashboard: live tiles, 24 h / 7 d / 30 d / 90 d population and FPS charts, peak, unique and new
  players, busiest hour.
- Statistics page: leaderboards (kills, longest kill, playtime) and an activity heat map (kills, deaths, placements).
- Per-player statistics (playtime, K/D, damage, headshot share, weapons) on the player page.
- Detections inbox with nine rules (combat logging, rapid reconnect, relog jump, impossible range, headshot ratio,
  rapid kills, placement flood, speed, teleport), evidence, review notes and a Discord alert for high severity. Rules only
  flag; nothing is done automatically. See `docs/DETECTION.md`.
- Bridge mod 0.2.0: server frame time, per-player ping, position, health, blood, shock and vehicle state. Older mods
  keep working.
- `Analytics` settings (`docs/CONFIGURATION.md`).

- **Weather.** New Weather page: live cloud cover, rain, fog and wind from the bridge mod (0.7.0), presets for the mission's `cfgweather.xml` (new Weather group in the config editor), and an opt-in weather director in the mod that cycles seven kinds of weather with smooth transitions, a climate preset, intensity, pace, thunderstorm and morning-mist options. Off by default; stands down when the mission controls the weather; turning it off returns the game's own weather.

- **Economy health.** Bridge mod 0.6.0 counts live items, infected, animals and vehicles; the new Economy page compares them with the mission's types.xml and globals.xml (missing, below minimum, far above nominal, loot fill, infected and animal limits) and the Dashboard gets a one-line card. Read only.

### Changed

- Idle CPU on a virtual machine dropped from about 2.3 % to about 0.7 % of one core: the framework rate limiter (a
  100 ms timer) was replaced by a timer-free limiter with the same limits and 429 + `Retry-After` behaviour, and the log
  folder is rescanned every 5 seconds instead of on every poll.

### Fixed

- Replay opened from a player's page was empty unless the player was fighting right now. It now opens on the player's
  latest hit or kill from the last 48 hours, else on now when they are online, else when they were last seen, and says which.
  `GET /servers/{id}/replay` returns `atUtc` and `focus`.
- Spacing on the body figure, share bars and statistic tiles of the player page and the Statistics page.
- A disconnect line with the maximum float value as its position no longer breaks the parser.

## [0.1.0] - unreleased

First feature-complete build. Verified against a live DayZ 1.30 server on Linux for RCON login, ADM tailing, reconnect and
the bridge heartbeat. Not yet verified with real players for kick, ban and the player list (plan items U5, U9).

### Fixed

- `install.sh` stops the service before copying, so an upgrade no longer fails with "Text file busy" (found on a real
  host).

### Added

- **Per-address rate limits for writes and heavy calls.** Besides the overall and sign-in budgets, each client now has a budget for requests that change something (`Security:RateLimit:WritePermitLimit`, 120 per minute) and for uploads, backups and exports (`HeavyPermitLimit`, 20). IPv6 clients are counted by /64 prefix. The first refusal in a window is logged.
- **Server issues page.** Script errors and warnings are read from each server's engine log and counted by message (one line for a message that repeats a thousand times), with the mod named when the message carries a script path, a "New since earlier runs" count, and per-run vs all-time totals. Crash logs are parsed into a readable report (cause, mod, detail). Discord can announce a new crash log and the first new script error of a run. A card on the Dashboard shows the state at a glance. New options `Logs:RptPattern`, `Logs:CrashPattern`, `Logs:MonitorIssues`, `Alerts:Discord:NotifyScriptErrors`; new `GET /servers/{id}/issues`, `/issues/summary`, `/crashes`.
- Place names on the activity map. Bridge mod 0.5.1 reads the world's own `CfgWorlds Names` list (306 places on Chernarus+) into `places.txt`; the map has Towns and Landmarks toggles, collision-free labels, and an Original names switch for worlds whose names are not Latin (Chernarus+ stores them in Cyrillic; they are shown in Latin letters by default).

### Fixed

- The overlay toggles on the activity map did not show whether they were on: the chips had lost their state classes. On chips now have a filled swatch, a tinted background and bold text; off chips are hollow and muted.

- Daemon on .NET 10 with a single self-contained executable for Windows x64 and Linux x64, running as a Windows
  service or systemd unit; Docker image definition.
- Server control: start, stop and restart the DayZ process, crash detection with bounded restart back-off, graceful
  shutdown.
- BattlEye RCON client with reconnect, keep-alive, command queue and message parsing; live player list, kick and
  messaging.
- Player sessions, notes, bans with expiry and name-based enforcement.
- Log ingestion (ADM) into SQLite with retention; live event stream (Server-Sent Events).
- Authentication with roles (Viewer, Moderator, Admin, Owner), lockout, rate limits, audit trail and user management.
- Web UI (React, about 105 kB gzip) with dashboard, players, bans, events, audit, users, settings and sign-in.
- Database backups (manual and scheduled) with a documented restore procedure.
- Supporter features: multiple servers, audit export, Discord alerts.
- Opt-in update check (off by default); no telemetry.
- Experimental in-game bridge mod (`mod/`) and daemon endpoints: the mod posts map, uptime and players to the daemon
  over loopback. Off by default. `mod/pack.ps1` builds the PBO without DayZ Tools.
- ADM parsing of deaths (`Death`), item placement (`Placed`) and environmental hits, from real 1.30 logs.
- Workstation GC and a quieter log filter: about 47 MB of cgroup memory and under 2% of one core when idle on Linux.
- `Security:TrustedProxies`: honours `X-Forwarded-For` and `X-Forwarded-Proto` from listed proxies only, so session
  cookies are `Secure` behind a TLS proxy and audit entries show the real client address. Found by the pre-release
  security review (medium); it was the only finding.
- Documentation: install, configuration, roles, operations, security guide, supporter guide; OpenAPI document.
- Quality gates: more than 580 automated tests, load and memory tests, contract tests between the UI and the API.

### Known limits

See the final report in the plan and the "Known limits" section of the [security guide](docs/SECURITY-GUIDE.md).
