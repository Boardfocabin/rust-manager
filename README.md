<div align="center">
<h1>Rust Server Config Manager</h1>
<p><strong>Windows companion for rust manager</strong></p>
<p>One profile per world: settings, startup arguments, plugin order and the next wipe date.</p>

<a href="https://boardfocabin.github.io/rust-manager/#download"><img src="https://img.shields.io/badge/get-the%20build-4a7a63?style=flat-square" alt="Get the build"></a>
<a href="https://boardfocabin.github.io/rust-manager/"><img src="https://img.shields.io/badge/landing-page-4a7a63?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-4a7a63?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-4a7a63?style=flat-square" alt="MIT license">
</div>

## At a glance

The scope of Rust Server Config Manager is deliberately narrow: **rust manager**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## Feature list

| Feature | What it does |
|---|---|
| **Server config editor** | Set max players, world size, seed, gather rate, decay scale and save interval as labelled fields, then review every changed value before. |
| **Launch parameters** | Startup arguments sit in the same profile as your settings: tick interval, RCON port, save cadence and world flags, each with a. |
| **Plugin list** | Keep plugins in load order with version and an on/off toggle per entry, so you can test a short list on a. |
| **Wipe schedule** | Record map wipes and blueprint wipes separately, mark the monthly forced wipe, and see the next date on the profile card so. |
| **Config snapshots** | Every world keeps dated snapshots of its settings, parameters and plugin list; open two of them side by side to see which. |
| **Separate server profiles** | Run a vanilla PvP world and a small PvE build as separate profiles, each with its own settings, plugin list and wipe. |

## The current build

Get it from [https://boardfocabin.github.io/rust-manager/](https://boardfocabin.github.io/rust-manager/). The page links the current archive directly, no registration step in between, and it is refreshed whenever 1.0.0 changes.

Most setups never need elevation. Reach for run as administrator only if the app reports that it cannot write its own folder.

## What it avoids

Nothing here aims to replace a full modding suite. The point is the opposite: a narrow panel that does a handful of jobs and stays documented.

- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Local data.** Entries never leave the machine.
- **Reversible.** Any change can be undone before the next launch.

## From archive to panel

1. **Add the server you run.** Create a profile, give it the world name and seed, and point it at the Rust server you.
2. **Edit settings, arguments and plugins.** Work through the config screen field by field, then paste your launch arguments and set the plugin load.
3. **Snapshot before the wipe.** Take a named snapshot before each forced wipe, schedule the map and blueprint dates, and restore the earlier.

Open the utility, set your preferences, launch the game. Nothing needs to stay running in the background unless you keep the panel open.

## Asked often

<details>
<summary>Does this rust manager change the game itself?</summary>

No. It edits the dedicated server settings, launch arguments, plugin list and wipe dates that you already control.
</details>
<details>
<summary>Can I keep more than one Rust world in it?</summary>

Yes. Each profile stores its own settings, arguments, plugins and wipe calendar, so a vanilla PvP server and a small PvE test world stay apart.
</details>
<details>
<summary>What is inside a config snapshot?</summary>

A snapshot holds the settings, launch parameters and plugin list of one world at one moment, tagged with the date.
</details>
<details>
<summary>How does the wipe schedule handle forced wipes?</summary>

Mark the monthly forced wipe and the next date appears on the profile card. You can add your own map and blueprint wipes between those dates.
</details>
<details>
<summary>Will my plugin load order carry over?</summary>

The plugin list keeps order, version and an enable toggle per entry. Copy the order into your server when you apply, or keep a staging profile.
</details>
<details>
<summary>Can I edit a server that is already running?</summary>

You can prepare every value while the world is live; changes reach the server when you apply them and restart.
</details>

## Fair-use rules

- Run it only against servers you own or administer; it edits the settings you already control.
- Snapshots are your own copies of your own configuration — keep them until a wipe has.
- Check each change against the official Rust server documentation before a live restart, especially decay and.
- Announce map and blueprint wipes to players ahead of time; a scheduled date is a promise.
- The tool never touches player inventories, combat or loot tables; it only writes the server settings.

Scope is local play: no multiplayer traffic, no server changes, no bypass of ownership checks.

## Environment

| Item | Detail |
|---|---|
| Platform | Windows desktop, 10 and 11 |
| Disk | A few hundred megabytes for the build and saved entries |
| Dependencies | Self-contained build, nothing else to install |
| Windows 10 or 11, 64-bit |
| A Rust dedicated server you own or administer |
| Permission to edit that server's settings and plugin. |
| A screen at 1280x720 or larger to see. |

## How people look for it

rust manager, rust server config editor, rust launch parameters, rust plugin list manager, rust wipe schedule tool, rust server profiles, rust server settings editor, rust, rust-server, rust-manager, server-config, launch-parameters, plugin-list, wipe-schedule, config-snapshots, server-profiles, rust-admin

## Trademarks

Nobody from the game side runs this project. It names titles only to be findable; the marks stay with their owners. The tool is meant for local play, and your saves are worth backing up.

<sub>Rust Server Config Manager 1.0.0, 2026, MIT</sub>
