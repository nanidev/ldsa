<div align="center">

<img src="docs/logo.svg" alt="LDSA" width="84" height="84">

# LDSA

### Lightweight DayZ Server Admin

**A fast, stable control room for your DayZ dedicated server.**<br>
Runs on your own machine. Keeps your data there. Never touches gameplay.

[**Download**](../../releases/latest) &nbsp;&middot;&nbsp; [Website](https://ldsa.site) &nbsp;&middot;&nbsp; [Changelog](CHANGELOG.md) &nbsp;&middot;&nbsp; [Get help](../../issues)

<br>

[<img src="docs/img/dashboard.webp" alt="The LDSA dashboard with live server status, players, frame rate and detections" width="920">](https://ldsa.site)

<sub>Windows and Linux (64-bit) &nbsp;&middot;&nbsp; one small service &nbsp;&middot;&nbsp; no telemetry or server/player data collection &nbsp;&middot;&nbsp; all screenshots show sample data</sub>

</div>

<br>

## Why LDSA

<table>
<tr>
<td width="25%" valign="top"><b>Light and stable</b><br><sub>One small service and one SQLite database. Bounded queues, a restart budget and verified backups keep it steady for months.</sub></td>
<td width="25%" valign="top"><b>Yours alone</b><br><sub>It runs next to your server and keeps your data there. No telemetry or server/player data is sent to NaniDev; configured Discord alerts go to your webhook.</sub></td>
<td width="25%" valign="top"><b>Safe by default</b><br><sub>Roles are enforced by the service, every change is audited and file access never leaves your server folder.</sub></td>
<td width="25%" valign="top"><b>Admin side only</b><br><sub>Nothing in the game changes. No paid items, spawns or advantages, ever.</sub></td>
</tr>
</table>

## At a glance

| | |
|---|---|
| **Live control** | Console over BattlEye RCON, log tailing, who is online, kick and ban, messages and scheduled restarts with a countdown. |
| **Know your players** | Profiles with name history, sessions, kills, deaths, weapons and notes. Settle a dispute in seconds. |
| **Edit with confidence** | Config and mission file editors confined to your server folder, with a backup before every save. |
| **Spawn zone editor** | Move player spawns, infected, animals, heli crashes and gas zones on the map, with undo and live checks. |
| **Activity map** | Drawn from your own mission files: buildings, territories, spawns and heat maps. No game assets bundled. |
| **Stability tools** | Process control with a restart budget, verified backups, a script error monitor and a performance advisor. |
| **Workshop mods** | Install and update Steam Workshop mods from the app, and see what loads at the next start. |
| **Stay current** | Daily signed app updates are on by default and can be turned off in Settings. Supported service installs apply them without restarting the DayZ server. |
| **Safe by design** | Roles enforced on the server, a full audit log, secrets never shown. No server/player data is sent to NaniDev. |
| **Up in minutes** | A built-in DayZ server installer, a setup wizard that finds your server, and a short guided tour. |

## Up and running in three steps

<table>
<tr>
<td width="33%" valign="top"><img src="docs/img/setup-install.webp" alt="The setup wizard offering to install a DayZ server"><br><b>1. Install DayZ for me</b><br><sub>Install, update and verify the server with Valve's SteamCMD. Needs a Steam account that owns DayZ, signed in once in Steam's own window. LDSA never sees your password.</sub></td>
<td width="33%" valign="top"><img src="docs/img/setup-wizard.webp" alt="The setup wizard showing the server it found"><br><b>2. Add it in a click</b><br><sub>The wizard finds your server, reads its settings and shows exactly what it will add. RCON passwords are read from your own files and never displayed.</sub></td>
<td width="33%" valign="top"><img src="docs/img/tour.webp" alt="The guided tour pointing out part of the dashboard"><br><b>3. Take the tour</b><br><sub>A short, skippable guided tour shows where everything lives. Reopen it any time from the dashboard.</sub></td>
</tr>
</table>

Already running a server? Point the wizard at its folder instead.

<br>

## Included for free

### Live console, players and bans

<table>
<tr>
<td width="40%" valign="top">

Connects to BattlEye RCON, follows your logs and shows who is online and what is happening as it happens.

- Player list with search, filters and one-click actions
- Kick and ban with durations, and a ban list you can manage
- Messages and scheduled restarts with a countdown players see

</td>
<td width="60%"><img src="docs/img/players.webp" alt="The Players page listing who is online, with search, filters and actions to message, kick or ban"></td>
</tr>
</table>

### Know every player

<table>
<tr>
<td width="60%"><img src="docs/img/player.webp" alt="A player profile with counters, top weapons, session history and admin notes"></td>
<td width="40%" valign="top">

One page per player, to settle a dispute in seconds.

- Name history, sessions, kills and deaths
- Top weapons and where their hits land
- Notes and tags for your team

</td>
</tr>
</table>

### An activity map drawn from your own server

<table>
<tr>
<td width="40%" valign="top">

Building density, infected territories, player spawns, heli crashes, gas zones and town names come straight from your mission files, with heat maps of kills, deaths and placements on top.

- Built from files your server already has, nothing to upload
- The optional bridge mod adds a terrain survey, or use your own map image
- No game assets are bundled or redistributed

</td>
<td width="60%"><img src="docs/img/activity-map.webp" alt="The activity map of Chernarus showing building density, infected zones and town names"></td>
</tr>
</table>

### Edit spawn zones on the map

<table>
<tr>
<td width="60%"><img src="docs/img/spawn-zones.webp" alt="The spawn zone editor showing infected territories as circles on the map"></td>
<td width="40%" valign="top">

Move where new players spawn, where infected and animals live, where heli crashes and convoys may appear, and where the gas zones are.

- Drag markers, resize territories or type exact numbers, with undo
- Checks as you edit: a save with errors is refused, warnings never block
- Backed up before every save, and anything the editor does not know is kept

</td>
</tr>
</table>

### Config and files, safely

<table>
<tr>
<td width="50%"><img src="docs/img/config.webp" alt="The server config page with each setting, its allowed range and an explanation"><br><sub><b>Config editor</b> &mdash; ranges and plain explanations</sub></td>
<td width="50%"><img src="docs/img/files.webp" alt="The file manager with the server config open in the editor"><br><sub><b>File manager</b> &mdash; confined to your server folder</sub></td>
</tr>
</table>

Every save keeps a backup you can restore.

### Stay ahead of crashes and lag

<table>
<tr>
<td width="50%"><img src="docs/img/issues.webp" alt="The server issues page grouping script errors by mod and frequency"><br><sub><b>Script error monitor</b> &mdash; what the engine and your mods complain about, grouped</sub></td>
<td width="50%"><img src="docs/img/performance.webp" alt="The performance page with frame rate history and tuning suggestions"><br><sub><b>Performance advisor</b> &mdash; frame rate history and what to tune</sub></td>
</tr>
</table>

They advise; nothing acts on its own.

### Roles, restarts and backups

<table>
<tr>
<td width="50%"><img src="docs/img/users.webp" alt="The Users page with roles and permissions"><br><sub><b>Roles</b> &mdash; Owner, Admin, Moderator and Viewer</sub></td>
<td width="50%"><img src="docs/img/operations.webp" alt="The restarts and messages page with a restart countdown and broadcast message"><br><sub><b>Restarts and messages</b> &mdash; with a countdown players see</sub></td>
</tr>
</table>

Verified database backups run on a schedule, and data safety is never behind a paywall.

### Workshop mods, in one place

<table>
<tr>
<td width="40%" valign="top">

Install and update Steam Workshop mods without leaving LDSA, see which mods load at the next start, and remove the ones you no longer want.

- Downloads can finish while the server runs and are installed when it stops
- Daily signed app updates, on by default and switchable in Settings
- Your server is never restarted for you
- A light or dark look, or follow your system

</td>
<td width="60%"><img src="docs/img/mods.webp" alt="The Mods page with the Steam account, Workshop install box and mods grouped by whether they load at the next start"></td>
</tr>
</table>

<br>

## Supporter features

Supporter features are for admins who want to go deeper. They are administration tools only; nothing in the game is ever for sale, and a missing or expired license only switches the extras off. It never touches your data.

### Automations that run while you sleep

<table>
<tr>
<td width="40%" valign="top">

Rules that run by themselves on a server. Start from one of seven ready-made rules or build your own.

- Remind players before a restart, greet each player who joins, or tell your admins on Discord when the server fills up or goes quiet
- Triggers: times of day, every N minutes, server online, stopped or crashed, uptime, player count, player joins
- Conditions, a pause between runs and a daily cap. Everything is off until you switch it on, and Preview lets you try a rule first

</td>
<td width="60%"><img src="docs/img/automations.webp" alt="The automation rule editor with a trigger, conditions and steps for a restart reminder"></td>
</tr>
</table>

### Cheat detections you review, never auto-bans

<table>
<tr>
<td width="60%"><img src="docs/img/detections.webp" alt="The detections overview with counts by severity, by rule, and the newest open detections to review"></td>
<td width="40%" valign="top">

Detections raise patterns such as hits through walls, instant aim snaps or impossible vehicle speed, together with the evidence.

- Every rule explains which legitimate play can look the same
- You decide: dismiss, or confirm
- Nothing is ever banned automatically

</td>
</tr>
</table>

### Replay the moment

<table>
<tr>
<td width="40%" valign="top">

Open any fight and watch it back: positions, hits, distances and weapons, so you can tell a clean kill from a suspicious one.

</td>
<td width="60%"><img src="docs/img/replay.webp" alt="A moment replay of a fight with both players' paths, hits and distances on a timeline"></td>
</tr>
</table>

### Combat analytics

<table>
<tr>
<td width="60%"><img src="docs/img/hit-zones.webp" alt="Where hits land: body charts comparing player against player and zombie against player hits"></td>
<td width="40%" valign="top">

See where hits land, player against player and zombies against players, and compare any player with the server as a whole.

</td>
</tr>
</table>

### Economy health and a weather director

<table>
<tr>
<td width="50%"><img src="docs/img/economy.webp" alt="Economy health showing item and infected counts against their targets"><br><sub><b>Economy health</b> &mdash; spot a drifting loot economy before players complain</sub></td>
<td width="50%"><img src="docs/img/weather.webp" alt="The weather director with presets and the game's current weather"><br><sub><b>Weather director</b> &mdash; with the optional bridge mod, switch it off any time</sub></td>
</tr>
</table>

Also on the supporter side: Discord alerts and multi-server management, with one license seat per server. Details are on the [website](https://ldsa.site/#supporter).

<br>

## Built like something you hand the keys to

An admin tool sits next to your server's most sensitive controls, so trust is the default and not an option.

```text
14:02:11  owner      ok    player.ban       7 days, cheating
14:05:40  admin      ok    server.restart   countdown 5 min
14:06:02  viewer     deny  config.save      role has no access
14:09:27  system     warn  detection.new    awaiting your review
14:11:03  moderator  ok    player.note      added to profile
14:12:16  owner      ok    backup.verify    database intact
```

<sub>An illustration of the kind of audit trail you get, not real data.</sub>

| | |
|---|---|
| **Roles on the server** | Owner, Admin, Moderator and Viewer are enforced by the service itself, so hiding a button is never the only protection. |
| **Confined to your server** | File access stays inside your server folder, and every save keeps a backup you can restore. |
| **Secrets stay secret** | RCON passwords are read from your own files and are never displayed, logged or sent anywhere. |
| **Local first** | It runs on your machine and keeps your data there. No server/player data is sent to NaniDev and there is no telemetry; daily update checks send no identifiers and can be disabled in Settings. |
| **You make the call** | Detections show evidence and explain the innocent look-alikes. Nothing is banned automatically. |
| **Admin side only** | Nothing here changes gameplay, and nothing in it is for sale in game. |

<br>

## Install

| Platform | Download | Notes |
|---|---|---|
| **Windows** x64 | `dayz-server-admin-<version>-win-x64-setup.exe` | Installer with a service option, or the `.zip` for a portable install |
| **Linux** x64 | `dayz-server-admin-<version>-linux-x64.tar.gz` | `install.sh` sets up a systemd service |

1. Download from the [latest release](../../releases/latest) and check it against `SHA256SUMS`.
2. Install, open LDSA, and sign in as `owner` with the password in `first-run-owner.txt` in the data folder (the installer's last page opens it for you; otherwise open it as an administrator). Change it right away.
3. Let the wizard install DayZ for you, or point it at the server you already run.

On a VPS the panel is only reachable from the server itself. From your PC run `ssh -L 5057:127.0.0.1:5057 user@your-server`, keep it open, and browse to `http://127.0.0.1:5057`. No firewall change or certificate needed.

Builds are not code signed yet, so Windows SmartScreen may show a warning on first run. The archive contains the full guides under `docs/`, starting with `docs/INSTALL.md`.

## Questions

<details>
<summary><b>Do I need to install a mod on my server?</b></summary>
<br>
No. The console, players, bans, config, files, backups, spawn zone editor and map work without it. The optional bridge mod adds live in-game numbers, replay and combat data, a terrain survey for the map and the weather director.
</details>

<details>
<summary><b>What leaves my machine?</b></summary>
<br>
The free edition sends no server or player data and has no telemetry. Its daily app update check is on by default, sends no identifiers and can be disabled in Settings; Discord alerts are off until you turn them on. A supporter license checks in about once a day so one license is not shared beyond the servers it covers; the privacy notice lists exactly what that check contains. The app never sends server names, server addresses, players or logs.
</details>

<details>
<summary><b>Does a supporter license change gameplay?</b></summary>
<br>
No. Supporter features are administration tools only. There are no in-game items, advantages or access for sale.
</details>

<details>
<summary><b>What happens if my license expires?</b></summary>
<br>
The supporter features switch off. The program keeps running, your data is untouched and the free edition keeps working.
</details>

<details>
<summary><b>Is it affiliated with Bohemia Interactive or BattlEye?</b></summary>
<br>
No. LDSA is an independent tool. DayZ and BattlEye belong to their owners. LDSA ships no game files or assets, and the screenshots here show sample data.
</details>

## Free, with optional supporter features

LDSA is free to use for one server, with every core administration and data-safety feature included. Supporter licenses add the extras above, per server and year, with a lower price for each additional server. Current prices are on the [website](https://ldsa.site/#pricing).

## Support and security

- **Questions and bugs:** [open an issue](../../issues) or write to support@ldsa.site.
- **Vulnerabilities:** see [SECURITY.md](SECURITY.md). Please do not open a public issue for those.
- **Release history:** [CHANGELOG.md](CHANGELOG.md).

## Legal

LDSA is closed source and the binary is free. Use is governed by the [license agreement](legal/EULA.txt); purchases by the [terms of sale](legal/TERMS-OF-SALE.md); personal data by the [privacy notice](legal/PRIVACY.md). A supporter license makes one small daily license check, described in the privacy notice.

DayZ and BattlEye are trademarks of their respective owners. LDSA is an independent tool and is not affiliated with or endorsed by Bohemia Interactive or BattlEye.

<div align="center"><sub>&copy; NaniDev</sub></div>
