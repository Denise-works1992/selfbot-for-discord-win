<h1 align="center">Selfbot For Discord - Personal Account Automation Client for Windows 10/11</h1>

<p align="center"><i>A Windows client that connects to Discord under a user token and runs automated replies, slash command handling, context menu actions and status changes. It targets Windows 10 and 11 and stores its configuration, logs and plugins in per-user AppData paths.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2b8a3e?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Selfbot For Discord on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://denise-works1992.github.io/selfbot-for-discord-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Selfbot For Discord is a desktop automation client for Discord that authenticates with a personal user token rather than a bot token. The Windows build runs as a tray application, keeps a local rule set for chat replies and status schedules, and dispatches slash commands and context menu actions against servers and direct messages the account already has access to.

On Windows the client stores its state in the user profile: credentials and rule definitions under `%APPDATA%`, caches and logs under `%LOCALAPPDATA%`, and shared plugin payloads under `%PROGRAMDATA%`. The installer registers a startup entry only if you enable it, and the client leaves proxy selection, reply cooldowns and per-server allow lists to you. What it pre-configures is the transport, the tray lifecycle, and the log rotation thresholds.

## Capabilities

* Runs a background tray process that keeps a gateway connection open and reconnects with exponential backoff after a disconnect.
* Answers incoming direct messages and channel mentions from a local rule set that matches on keyword, regex or channel id.
* Registers and dispatches slash commands through the client's own command table, including subcommand groups and option validation.
* Adds entries to the Discord right-click context menu for message and user targets, with each action mapped to a local script.
* Changes the account's presence status and custom status text on a cron-like schedule defined in `schedule.json`.
* Writes rotating log files per session and exposes a log viewer window that tails the active file.
* Loads JavaScript plugins from the plugins directory at startup and hot-reloads them when the folder changes.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1809 (x64) | Windows 11 22H2 or later |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Network | Stable connection, under 200 ms RTT to Discord gateway | Wired Ethernet, under 80 ms RTT |
| Storage | 300 MB free | 1 GB free for logs and plugin caches |
| Account | One Discord user token with MFA handled externally | A dedicated account not used for primary identity |

## Mode Comparison

| Mode | Transport | Avg. memory | Reconnect window | Best for |
|---|---|---|---|---|
| Tray resident | Gateway WebSocket, persistent | 180 MB | 3 s to 30 s backoff | Always-on reply rules and status schedules |
| Windowed | Gateway WebSocket, persistent | 240 MB | 3 s to 30 s backoff | Editing rules and watching the log viewer |
| Headless service | Gateway WebSocket, session 0 | 120 MB | 5 s to 60 s backoff | Machines that boot without an interactive login |
| Command runner | REST only, no gateway | 60 MB | Immediate retry | One-off slash command dispatch and scripted actions |
| Offline editor | None | 45 MB | Not applicable | Preparing rule sets before connecting an account |

Pick tray resident for daily automation, headless service when the machine runs unattended, and command runner when you only need REST calls without a persistent gateway session. Offline editor is for authoring rules with no account attached.

## Configuration Reference

The client reads and writes the following paths under the current user profile.

| Path | Purpose |
|---|---|
| `%APPDATA%\SelfbotForDiscord\config.json` | Account settings, proxy, cooldowns and feature toggles |
| `%APPDATA%\SelfbotForDiscord\rules\` | Reply rules, keyword lists and per-channel allow lists |
| `%APPDATA%\SelfbotForDiscord\schedule.json` | Status and presence change schedule |
| `%LOCALAPPDATA%\SelfbotForDiscord\logs\` | Rotating session logs, one file per gateway connection |
| `%LOCALAPPDATA%\SelfbotForDiscord\cache\` | Guild and channel metadata cache, safe to delete |
| `%PROGRAMDATA%\SelfbotForDiscord\plugins\` | Shared plugin payloads loaded at startup |

## Everyday Usage

* Open the tray icon and toggle Connect to attach the configured token to the gateway.
* Right-click a message in Discord and pick a Selfbot action from the context menu to run its mapped script.
* Edit `rules\replies.json` in the config folder, then press Reload rules in the tray menu to apply changes without reconnecting.
* Switch to the Schedule tab and add a presence entry with a start time, end time and status text.

## FAQ

### Does the client work with a bot token instead of a user token?
No. The authentication flow expects a user token and the context menu and presence features depend on the user account surface. Bot tokens are rejected at connect time.

### What happens to queued replies when the gateway disconnects?
Rules that fire during a disconnect are held in memory for the reconnect window shown in Mode Comparison. After that window the queue is dropped and the event is written to the session log.

### Can I run two accounts at the same time?
Yes, by launching a second instance with a separate profile directory passed on the command line. Each profile keeps its own config, cache and logs under the paths listed above.

### Are plugins sandboxed from the rest of the system?
No. Plugins execute in the client's own process with the same privileges as your Windows user, so only load plugin files you have reviewed.

## Notes

Discord is a trademark of Discord Inc. This client is an independent third-party application and is not affiliated with, endorsed by, or supported by Discord Inc. Use of automation on a personal account may conflict with Discord's Terms of Service.