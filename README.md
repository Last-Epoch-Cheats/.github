<!-- ===== README Design Studio theme header (swiss-design) ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/8b962cf90cfda096fbb9c59a.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/aec418c68527616ea98c7c05.png" />
    <img alt="Last Epoch Hero Banner" src="https://designreadme.top/assets/aec418c68527616ea98c7c05.png" width="100%" />
  </picture>
</p>

<div align="center">

# Last Epoch Cheats

**Enemy ESP · Loot ESP · Boss Timer · Build Overlay · Cooldown Tracker**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/5369caf3268051e2d43bc33b.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/7ef2d26e07a70476cf2e2a3f.png" />
      <img alt="Download Last Epoch Cheats" src="https://designreadme.top/assets/7ef2d26e07a70476cf2e2a3f.png" width="198" height="54" />
    </picture>
  </a>
</p>

</div>

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Introduction

**Last Epoch Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Enemy ESP, Loot ESP, Boss Timer, Build Overlay and Cooldown Tracker in a single process, with a module list that can be trimmed per session.

Last Epoch is an action RPG with time travel, deep crafting and class mastery. Players build characters and push endgame timelines.

The overlay is designed around the actual decision points in Last Epoch. Build planning is complex. Loot affixes are hard to compare. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Enemy ESP can hide the rest; a player preparing for Campaign can load a profile that keeps Loot ESP, Boss Timer and Build Overlay on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module--hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting--diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the Last Epoch window.
4. Launch Last Epoch and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Campaign or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 × 1080 | 2560 × 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\Last-Epoch\profiles`.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Enemy ESP

**Summary:** Enemy, elite and boss outlines with health and shields.

Enemy ESP draws enemies, elites and bosses with colour-coded outlines, health bars and shield values. The module can filter by enemy type and mark the last known direction after a target leaves cover. It is designed for fast-paced looter combat where target priority changes every few seconds.

| Parameter | What it changes |
|---|---|
| `max_distance` | 10 to 200 metres; the drawing range |
| `show_shields` | on or off; adds a shield readout |
| `enemy_filter` | all, elite or boss; controls which enemies are drawn |

**Scenarios**
- Finding an elite enemy in a crowded arena on Eterra.
- Tracking a boss after it moves behind cover on Eterra.

**Limits**
- Only shows enemies the client is already aware of; it does not reveal enemies outside the local session.

**Pairs with:** Loot ESP, Boss Timer  
**Default hotkey:** `F1`

### 2. Loot ESP

**Summary:** Drop, rarity and affix highlights with value filters.

Loot ESP highlights drops, chests and currency with rarity colours and a short affix summary. The module can hide common items so only high-tier loot is drawn, and it keeps a short history of drops so you can review a run. It is intended to speed up looting without hiding the actual item models.

| Parameter | What it changes |
|---|---|
| `rarity_filter` | common, rare, epic or legendary; the minimum tier shown |
| `max_distance` | 5 to 100 metres; the highlight range |
| `show_affixes` | on or off; adds a short affix summary |

**Scenarios**
- Finding a legendary drop after a boss fight on The End of Time.
- Scanning a room on The End of Time for currency and crafting materials.

**Limits**
- Affix summaries are only available for items the game exposes to the client.

**Pairs with:** Enemy ESP, Build Overlay  
**Default hotkey:** `F2`

### 3. Boss Timer

**Summary:** Boss spawn, phase and mechanic timers in one panel.

Boss Timer tracks boss spawn windows, phase transitions and major mechanics. The panel shows the next expected phase and a short reminder for each mechanic, with configurable alerts before a transition. It is meant to support planning and callouts rather than automate the fight.

| Parameter | What it changes |
|---|---|
| `alert_lead` | 0 to 30 seconds; how early the alert appears |
| `phase_hints` | on or off; shows short phase reminders |
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |

**Scenarios**
- Preparing for a phase transition on Monolith of Fate.
- Checking a boss spawn window before a run on Monolith of Fate.

**Limits**
- Timers are estimates based on observed fights and may differ on higher difficulties.

**Pairs with:** Enemy ESP, Cooldown Tracker  
**Default hotkey:** `F3`

### 4. Build Overlay

**Summary:** Skill, gear and stat summaries for quick build checks.

Build Overlay summarises the current skill tree, gear set and key stats in a compact panel. It highlights missing set bonuses and stat thresholds so you can compare builds without opening every menu. The module is intended for planning between fights, not for changing gear automatically.

| Parameter | What it changes |
|---|---|
| `summary_mode` | skills, gear or stats; the panel focus |
| `threshold_alerts` | on or off; highlights unmet stat thresholds |
| `compare_slot` | 1 to 3; the number of saved builds to compare |

**Scenarios**
- Checking a build before a boss attempt on Arena.
- Comparing two gear sets between runs on Arena.

**Limits**
- Build data is read from the local client and may lag after a gear change.

**Pairs with:** Loot ESP, Cooldown Tracker  
**Default hotkey:** `F4`

### 5. Cooldown Tracker

**Summary:** Ability, potion and ultimate timers with alert thresholds.

Cooldown Tracker records your abilities, potions and ultimates and displays the remaining time in a compact panel. Timers can be grouped by category and highlighted when they are about to expire. The module is designed to support rotation planning during long boss fights.

| Parameter | What it changes |
|---|---|
| `tracked_slots` | abilities, potions or ultimates; the categories shown |
| `alert_threshold` | 0 to 15 seconds; highlights timers about to expire |
| `panel_position` | top, bottom or side; where the panel sits |

**Scenarios**
- Checking a defensive cooldown before a boss phase on Dungeons.
- Timing a potion during a long fight on Dungeons.

**Limits**
- Timers are estimates based on observed casts; cooldown reduction effects can change the true value.

**Pairs with:** Enemy ESP, Boss Timer  
**Default hotkey:** `F5`

### 6. Radar Overlay

**Summary:** Expanded map with enemies, loot and objective markers.

The radar overlay replaces the stock minimap with a larger map that can be zoomed and panned. It draws enemies, loot and objective markers, and it keeps a short trail so you can read patrol routes. Manual markers can be placed to note bosses, chests and extraction points.

| Parameter | What it changes |
|---|---|
| `zoom` | 1.0 to 3.0; scales the radar view |
| `trail_length` | 0 to 10 seconds; how long position trails remain |
| `marker_limit` | 1 to 20; the number of manual markers per map |

**Scenarios**
- Reading a patrol route on Timelines without opening the full map.
- Marking a boss room before a run on Timelines.

**Limits**
- Radar data is limited to the local client's view; it does not stream positions from other players.

**Pairs with:** Enemy ESP, Loot ESP  
**Default hotkey:** `F6`

### 7. Aim Assist

**Summary:** Humanised target tracking with per-weapon strength.

Aim assist in Last Epoch applies a configurable pull toward the target's hitbox with separate values for close, mid and long range. The default curve is deliberately gentle so that tracking still requires input. Per-weapon profiles let you keep a stronger pull for automatic weapons and a weaker one for precision weapons.

| Parameter | What it changes |
|---|---|
| `smoothing` | 0.1 to 1.0; the tracking curve |
| `range_band` | close, mid or long; the engagement distance |
| `hitbox` | head, neck or chest; the preferred target point |

**Scenarios**
- Tracking an elite enemy strafing behind cover on Eterra.
- Holding a long angle while a boss adds spawn on Eterra.

**Limits**
- Does not fire or move the mouse for you; every shot remains manual.

**Pairs with:** Enemy ESP, Cooldown Tracker  
**Default hotkey:** `F7`

### 8. Config Panel

**Summary:** Profiles, hotkeys and per-build settings in one menu.

The config panel stores named profiles, lets you rebind hotkeys, adjust panel opacity and export or import settings as JSON. Profiles can be tied to a build or activity so the overlay switches automatically when you change loadouts. This keeps the interface consistent across a long farming session.

| Parameter | What it changes |
|---|---|
| `profile_slots` | 1 to 20; the number of saved profiles |
| `opacity` | 10 to 100 percent; overlay transparency |
| `panic_key` | any key; instantly hides every module |

**Scenarios**
- Switching from a farming profile to a boss profile on The End of Time.
- Exporting a working config to a teammate before a raid.

**Limits**
- Profiles are stored locally; they are not synced to a cloud account.

**Pairs with:** Enemy ESP, Build Overlay  
**Default hotkey:** `INSERT`

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Enemy ESP | World | `F1` | Enemy, elite and boss outlines with health and shields. |
| Loot ESP | World | `F2` | Drop, rarity and affix highlights with value filters. |
| Boss Timer | Reference | `F3` | Boss spawn, phase and mechanic timers in one panel. |
| Build Overlay | Reference | `F4` | Skill, gear and stat summaries for quick build checks. |
| Cooldown Tracker | Combat | `F5` | Ability, potion and ultimate timers with alert thresholds. |
| Radar Overlay | World | `F6` | Expanded map with enemies, loot and objective markers. |
| Aim Assist | Combat | `F7` | Humanised target tracking with per-weapon strength. |
| Config Panel | System | `INSERT` | Profiles, hotkeys and per-build settings in one menu. |

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\Last-Epoch` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main Last Epoch modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Campaign** | story. Modules: Enemy ESP, Loot ESP, Boss Timer. |
| **Endgame** | monoliths. Modules: Enemy ESP, Loot ESP, Boss Timer, Build Overlay. |
| **Hardcore** | permadeath. Modules: Enemy ESP, Loot ESP, Boss Timer, Build Overlay, Cooldown Tracker. |
| **Cycle** | seasonal. Modules: Enemy ESP, Loot ESP, Boss Timer. |

Map coverage includes Eterra, The End of Time, Monolith of Fate, Arena, Dungeons and Timelines. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

Last Epoch is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Sentinel** | Enemy ESP, Loot ESP | Holds the flank; utility and radar data support the anchor. |
| **Mage** | Loot ESP, Boss Timer | Controls the field; cooldown and player data support the burst. |
| **Primalist** | Boss Timer, Build Overlay | Controls the field; cooldown and resource data support the summon. |
| **Acolyte** | Build Overlay, Cooldown Tracker | Controls the field; cooldown and resource data support the curse. |
| **Rogue** | Cooldown Tracker, Radar Overlay | Finds the opening; player and sound data support the route. |

### Terminology used in this document

- **mastery** — a subclass
- **passive tree** — the build system
- **affix** — a gear stat
- **monolith** — an endgame timeline
- **crafting** — the item system
- **unique** — a special item
- **idol** — a build item
- **cycle** — a seasonal server

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\Last-Epoch\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is Last Epoch Cheats?**

It is a Windows desktop overlay that adds optional information panels to Last Epoch. The panel includes Enemy ESP, Loot ESP, Boss Timer, Build Overlay and Cooldown Tracker, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user's AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is `END` by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\Last-Epoch\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Changelog

- **v3.9 Stable** — refreshed module templates for Last Epoch, added per-mode profiles and aligned the radar editor with the current map list.
- **v3.9 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with enemy esp, loot esp and boss timer.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## SEO Keywords

Last Epoch Cheats, cheats for Last Epoch, Last Epoch scripts, Last Epoch cheat panel, Last Epoch ESP, Last Epoch radar, Last Epoch overlay, Last Epoch Windows tool, Last Epoch admin panel, Last Epoch hotkey panel, Last Epoch config, Last Epoch tracker, Last Epoch Campaign, Last Epoch Eterra, Last Epoch 2026, Last Epoch download, Last Epoch enemy ESP, Last Epoch loot ESP

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/9c6f0acc7c09c596441f2eb8.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/e9a53e02d6d10244ba469381.png" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of Last Epoch, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
