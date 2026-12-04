# Security policy

Lightweight DayZ Server Admin is operated by **NaniDev**. Thank you for helping keep it and its users safe.

## Reporting a vulnerability

Email **support@ldsa.site** with the details. Please do not open a public issue for a vulnerability.

Please include:

- the version (`/api/v1/system` or the footer of the web UI) and the platform,
- steps to reproduce, or a proof of concept,
- the impact you believe it has.

## What to expect

- Acknowledgement within 3 working days.
- An initial assessment within 10 working days.
- A fix or mitigation, then a release note crediting you (if you want to be named). Please allow a reasonable time
  to ship a fix before you publish details; we aim for 90 days at most.

## Scope

In scope: the daemon, the web UI, the installers and the bridge mod.

Out of scope: DayZ, BattlEye and Discord themselves; findings that need an attacker who already has an Owner
account, administrator rights on the host or write access to the data directory; running the daemon exposed to the
internet without TLS, contrary to the [security guide](docs/SECURITY-GUIDE.md); denial of service by traffic volume
that a reverse proxy should absorb.

## Supported versions

Only the latest released version receives security fixes while the project is below 1.0.

## Privacy

The software sends no telemetry. See the outbound connections table in the [security guide](docs/SECURITY-GUIDE.md).
