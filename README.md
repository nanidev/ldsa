<div align="center">

<img src="docs/logo.svg" alt="LDSA" width="84" height="84">

# LDSA

### Lightweight DayZ Server Admin

**A fast, stable control room for your DayZ dedicated server.**<br>
Runs on your own machine. Keeps your data there. Never touches gameplay.

[**Download**](../../releases/latest) &nbsp;&middot;&nbsp; [Website](https://ldsa.site) &nbsp;&middot;&nbsp; [Changelog](CHANGELOG.md) &nbsp;&middot;&nbsp; [Get help](../../issues)

<br>

[<img src="docs/img/dashboard.webp" alt="The LDSA dashboard with live server status, players, frame rate and detections" width="920">](https://ldsa.site)

<sub>Windows and Linux (64-bit) &nbsp;&middot;&nbsp; one small service &nbsp;&middot;&nbsp; no telemetry in the free edition &nbsp;&middot;&nbsp; all screenshots show sample data</sub>

</div>

<br>

## At a glance

| | |
|---|---|
| **Live control** | Console over BattlEye RCON, log tailing, who is online, kick and ban, messages and scheduled restarts with a countdown. |
| **Know your players** | Profiles with name history, sessions, kills, deaths, weapons and notes. Settle a dispute in seconds. |
| **Edit with confidence** | Config and mission file editors confined to your server folder, with a backup before every save. |
| **Spawn zone editor** | Move player spawns, infected, animals, heli crashes and gas zones on the map, with undo and live checks. |
| **Activity map** | Drawn from your own mission files: buildings, territories, spawns and heat maps. No game assets bundled. |
| **Stability tools** | Process control with a restart budget, verified backups, a script error monitor and a performance advisor. |
| **Safe by design** | Roles enforced on the server, a full audit log, secrets never shown. The free edition sends nothing. |
| **Up in minutes** | A built-in DayZ server installer, a setup wizard that finds your server, and a short guided tour. |

## A look inside

<table>
<tr>
<td width="50%"><img src="docs/img/players.webp" alt="Players page"><br><sub><b>Players</b> &mdash; who is online and what you can do about it</sub></td>
<td width="50%"><img src="docs/img/activity-map.webp" alt="Activity map"><br><sub><b>Activity map</b> &mdash; built from your own server files</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/img/spawn-zones.webp" alt="Spawn zone editor"><br><sub><b>Spawn zone editor</b> &mdash; drag, resize, save with a backup</sub></td>
<td width="50%"><img src="docs/img/config.webp" alt="Config editor"><br><sub><b>Config editor</b> &mdash; ranges and plain explanations</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/img/detections.webp" alt="Detections"><br><sub><b>Detections</b> &mdash; evidence for you to review, never auto-bans</sub></td>
<td width="50%"><img src="docs/img/automations.webp" alt="Automations"><br><sub><b>Automations</b> &mdash; rules that run while you sleep</sub></td>
</tr>
</table>

## Install

| Platform | Download | Notes |
|---|---|---|
| **Windows** x64 | `dayz-server-admin-<version>-win-x64-setup.exe` | Installer with a service option, or the `.zip` for a portable install |
| **Linux** x64 | `dayz-server-admin-<version>-linux-x64.tar.gz` | `install.sh` sets up a systemd service |

1. Download from the [latest release](../../releases/latest) and check it against `SHA256SUMS`.
2. Install, open LDSA, and sign in as `owner` with the password in `first-run-owner.txt` in the data folder. Change it right away.
3. Let the wizard install DayZ for you, or point it at the server you already run.

Builds are not code signed yet, so Windows SmartScreen may show a warning on first run. The archive contains the full guides under `docs/`, starting with `docs/INSTALL.md`.

## Free, with optional supporter features

LDSA is free to use for one server, with every core administration and data-safety feature included. Supporter features are for admins who want to go deeper: cheat detection, moment replay, combat analytics, economy health, the weather director, automations, Discord alerts and multi-server, with one license seat per server. They are administration tools only. Nothing in the game is ever for sale, and a missing or expired license only switches the extras off; it never touches your data.

Details are on the [website](https://ldsa.site/#supporter).

## Support and security

- **Questions and bugs:** [open an issue](../../issues) or write to support@ldsa.site.
- **Vulnerabilities:** see [SECURITY.md](SECURITY.md). Please do not open a public issue for those.
- **Release history:** [CHANGELOG.md](CHANGELOG.md).

## Legal

LDSA is closed source and the binary is free. Use is governed by the [license agreement](legal/EULA.txt); purchases by the [terms of sale](legal/TERMS-OF-SALE.md); personal data by the [privacy notice](legal/PRIVACY.md). A supporter license makes one small daily license check, described in the privacy notice.

DayZ and BattlEye are trademarks of their respective owners. LDSA is an independent tool and is not affiliated with or endorsed by Bohemia Interactive or BattlEye.

<div align="center"><sub>&copy; NaniDev</sub></div>
