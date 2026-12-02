# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/AtomWorker30/marvel-rivals-fps-booster/security/advisories/new).

We aim to acknowledge reports within 48 hours and to ship a fix for confirmed critical issues within 7 days.

## Official downloads only

FPS Booster for Marvel Rivals is distributed only through [GitHub Releases](https://github.com/AtomWorker30/marvel-rivals-fps-booster/releases), winget and Scoop.
Every installer is code-signed and published with a SHA-256 checksum. "FPS booster" downloads on other sites are a common way to spread malware; do not trust copies hosted elsewhere.

## What the app can access

The app runs with standard user rights and asks for elevation only for Windows options that need it (power plan, GPU scheduling, per-app priority). It reads and writes the game's `GameUserSettings.ini`, its own backups in `%LOCALAPPDATA%\FPSBoosterMR\`, and the driver shader cache folders. It does not open the game process and has no telemetry.
