<div align="center">
<h1>Rust Manager</h1>
<p><strong>Local-first helper: rust manager</strong></p>
<p>One profile per world: settings, startup arguments, plugin order and the next wipe date.</p>

<a href="https://boardfocabin.github.io/rust-manager/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://boardfocabin.github.io/rust-manager/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://boardfocabin.github.io/rust-manager/"><img src="assets/hero.svg" alt="Rust Manager preview banner" width="920"></a>
</div>

## What this does

Rust Manager handles **rust manager** without touching anything online. It ships as one build, runs as a regular desktop app, and keeps its state in a folder you can inspect or delete at any time.

## Why build another one

Most tools in this space bury the useful part under installers, dashboards and upsells. This project keeps one build, a short setup and a clear list of what it does.

- **Local data.** Entries never leave the machine.
- **Small surface.** One window, one build, no bundled extras.
- **Focused scope.** Six features, one purpose, no filler tabs.

## The toolbox

| Feature | What it does |
|---|---|
| **Server config editor** | Set max players, world size, seed, gather rate, decay scale and save interval as labelled fields, then review every changed value before anything is applied to your server. |
| **Launch parameters** | Startup arguments sit in the same profile as your settings: tick interval, RCON port, save cadence and world flags, each with a plain-language note explaining what it changes. |
| **Plugin list** | Keep plugins in load order with version and an on/off toggle per entry, so you can test a short list on a staging profile before it reaches the live world. |
| **Wipe schedule** | Record map wipes and blueprint wipes separately, mark the monthly forced wipe, and see the next date on the profile card so the announcement goes out before players ask. |
| **Config snapshots** | Every world keeps dated snapshots of its settings, parameters and plugin list; open two of them side by side to see which value changed and roll back a bad edit. |
| **Separate server profiles** | Run a vanilla PvP world and a small PvE build as separate profiles, each with its own settings, plugin list and wipe calendar, and switch between them in two clicks. |

## Fetch the app

One place serves the build: the landing page at [https://boardfocabin.github.io/rust-manager/](https://boardfocabin.github.io/rust-manager/). Press download, accept the browser prompt, extract anywhere writable. Version 1.0.0 is what that button holds today.

Run as administrator on the first start only when the app cannot create its folder. Ordinary launches are fine afterwards.

## What it will not do

- Run it only against servers you own or administer; it edits the settings you already control, nothing else.
- Snapshots are your own copies of your own configuration — keep them until a wipe has gone smoothly.
- Check each change against the official Rust server documentation before a live restart, especially decay and gather rates.
- Announce map and blueprint wipes to players ahead of time; a scheduled date is a promise, not a surprise.
- The tool never touches player inventories, combat or loot tables; it only writes the server settings you review.

Everything here assumes your own saves on your own machine. Online modes are outside what the app supports.

## From archive to panel

1. **Add the server you run.** Create a profile, give it the world name and seed, and point it at the Rust server you administer. Nothing is written until you press apply.
2. **Edit settings, arguments and plugins.** Work through the config screen field by field, then paste your launch arguments and set the plugin load order. Changed rows are marked so a review takes a minute.
3. **Snapshot before the wipe.** Take a named snapshot before each forced wipe, schedule the map and blueprint dates, and restore the earlier state if a new setting misbehaves after the restart.

Open the utility, set your preferences, launch the game. Nothing needs to stay running in the background unless you keep the panel open.

## Prerequisites

| Item | Detail |
|---|---|
| Platform | Windows desktop, 10 and 11 |
| Storage | A few hundred megabytes for the build and saved entries |
| Dependencies | Self-contained build, nothing else to install |

## Asked often

<details>
<summary>Which Rust version does this work with?</summary>

The panel is not wired into the Rust binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Rust online protection notice Rust Manager?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Rust files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Rust Manager itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## No endorsement

Rust Manager is maintained separately from any studio. Trademarks referenced belong to their owners. Stick to supported offline modes and save a backup first.

<sub>Released under MIT · Rust Manager 1.0.0 · 2026</sub>
