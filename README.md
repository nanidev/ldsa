# LDSA - Lightweight DayZ Server Admin

![LDSA](docs/logo.svg)

A fast, stable admin backend for DayZ dedicated servers. It runs on your own machine, keeps your data there and sends no telemetry (a supporter license makes one small daily license check, see the privacy notice). Free to use; optional supporter features are admin-side only and never affect gameplay.

**[Download the latest release](../../releases/latest)** &middot; [Website](https://ldsa.site) &middot; [Supporter license](https://license.ldsa.site/buy)

[![The LDSA dashboard](docs/img/dashboard.webp)](https://ldsa.site)

## What you get

- Live console over BattlEye RCON, log tailing, player profiles, kick and ban.
- Server process control with a restart budget, backups with integrity checks.
- Roles (Owner, Admin, Moderator, Viewer) enforced on the server, and a full audit log.
- Config and mission file editors that stay inside your server folder.
- Script error monitor, economy health, performance advice and detections that advise but never act on their own.
- Activity map built from your own mission files, and an optional bridge mod for live in-game numbers and weather.
- A visual spawn zone editor for player spawns, infected, animals, heli crashes and gas zones, with undo and a backup before every save.
- A built-in installer for the DayZ server (Valve's SteamCMD), a setup wizard and a short guided tour.

## See it

| Activity map | Spawn zone editor |
|---|---|
| ![Activity map](docs/img/activity-map.webp) | ![Spawn zone editor](docs/img/spawn-zones.webp) |
| **Detections (supporter)** | **Automations (supporter)** |
| ![Detections](docs/img/detections.webp) | ![Automations](docs/img/automations.webp) |

All screenshots show sample data.

## Install

| Platform | Download | Notes |
|---|---|---|
| Windows x64 | `dayz-server-admin-<version>-win-x64-setup.exe` | Installer with a service option, or the `.zip` for a portable install |
| Linux x64 | `dayz-server-admin-<version>-linux-x64.tar.gz` | `install.sh` sets up a systemd service |

Check your download against `SHA256SUMS` on the release page. Builds are not code signed yet, so Windows SmartScreen may show a warning on first run. The archive contains the full guides under `docs/`, starting with `docs/INSTALL.md`.

## Free and supporter

The free edition covers one server with all the core administration and every data-safety feature. A supporter license switches on the insights tools (cheat detection, moment replay, combat analytics, economy health and the weather director), automations (rules that remind, greet, notify and restart by themselves), audit log CSV export and Discord alerts on every server it covers. You buy one seat per server: a license for one server unlocks that server, a license for three unlocks three. Price: from 25 EUR per server and year, with a lower price for each added server. See the [website](https://ldsa.site) for the price list.

A missing or expired license only switches the extras off; it never touches your data.

## Support and security

- Questions and bugs: [open an issue](../../issues) or write to support@ldsa.site.
- Vulnerabilities: see [SECURITY.md](SECURITY.md). Please do not open a public issue for those.
- Release history: [CHANGELOG.md](CHANGELOG.md).

## Legal

LDSA is closed source and the binary is free. Use is governed by the [license agreement](legal/EULA.txt); purchases by the [terms of sale](legal/TERMS-OF-SALE.md); personal data by the [privacy notice](legal/PRIVACY.md).

DayZ and BattlEye are trademarks of their respective owners. LDSA is an independent tool and is not affiliated with or endorsed by Bohemia Interactive or BattlEye.

&copy; NaniDev
