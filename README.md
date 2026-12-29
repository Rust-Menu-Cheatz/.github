<p align="center"><sub><a href="#tabs">Tabs</a> — <a href="#spec">Spec</a> — <a href="#run">Running it</a> — <a href="#words">Keywords</a></sub></p>

<h1>Rust Menu Cheatz</h1>

[![Download Rust Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Nodes, decay and threat markers — the bookkeeping a wipe actually eats.**

A menu for Rust aimed at the survival loop rather than at duels: resource nodes, base status, crafting costs and threat markers, each as its own tab with its own range.

<a id="spec"></a>
## Spec

| | |
|---|---|
| Build | menu with resource, base and threat layers for a survival game |
| Target | Rust on Windows 10 / 11, 64-bit |
| Architecture | External menu — game process not modified |
| Executable | `Menu.exe` |
| Config | plain text in `config/` |
| Tabs | four, eight options each |
| Edition | 2026 |
| Status | Concept build |

Survival games are lost to bookkeeping. A wipe disappears into farming, smelting, sorting and repairing, and none of that is the interesting part. The menu automates the reading — what is nearby, what is full, what is about to decay — and leaves the decisions to you.

<a id="tabs"></a>
## Menu tabs

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- FOV ring drawn on screen so the boundary is visible
- Maximum engagement distance in metres with a slider
- Ignore downed or already-engaged targets toggle
- Silent aim option that lands hits without a visible snap
- Target switching behaviour — nearest, lowest health, first seen
- Humanized micro-movement instead of a hard snap
- Hold or toggle activation, bound to a side mouse button
- Smoothing curve expressed in milliseconds of travel time

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Last-known-position ghosts that fade after a few seconds
- Glow outline as an alternative to boxes
- Name labels with team and enemy colour separation
- Draw distance slider instead of one fixed range
- Preset cycling hotkey for different engagement ranges
- Off-screen direction arrows for threats behind you
- Per-element toggles — every marker is its own switch
- Skeleton distance scaling for long-range readability

</details>

<details>
<summary><b>🛠️ Base & craft</b> — 8 options</summary>

- Craft queue and timer readout
- Upkeep and decay timer
- Resource node tiers by type
- Structure placement grid
- Storage capacity warnings
- Per-base profile slots
- Material requirement list per recipe
- Building cost estimate before placing

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Profiles storing the whole menu layout, not one tab
- Config export and import as a single file
- Applied-module log so you can see what was on at the time
- Tabs with a search box across every module
- Menu scale, opacity and theme controls
- Portable folder layout — move it, back it up, delete it
- Multi-profile slots for different playstyles
- Menu opened with one key, no injection dialog

</details>

## What changed in 2026

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

<a id="run"></a>
## Running it

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Rust and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

Extract outside Program Files, launch `Menu.exe` as Administrator, start the game, press the menu key, enable one tab at a time. Save the profile once it feels right — that is what makes the next session instant.

## Files

```text
rust-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Needs

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## If it misbehaves

- **Menu does not open** → run as Administrator, check antivirus exclusions.
- **Overlay invisible** → start the menu before the game window exists.
- **Frames drop** → lower vision draw distance, disable skeletons.
- **Keys dead** → keep the game focused, check the hotkey editor for conflicts.
- **Settings lost** → the folder is read-only; move it somewhere you own.

<a id="words"></a>
## Keywords

rust menu cheatz, rust menu cheats, rust cheat menu, rust mod menu, rust menu, rust cheats, rust hacks, rust cheat panel, rust cheat download, rust menu download 2026, rust cheats 2026, rust esp, rust esp download, rust wallhack, rust wallhack download, rust aimbot

rust aimbot download, rust radar, rust radar download, rust resource esp, rust resource esp download, rust node esp, rust node esp download, rust base helper, rust base helper download, rust raid helper, rust raid helper download, rust no recoil, rust no recoil download, rust mod menu download, rust cheat panel download, rust external menu

rust external menu download, rust craft helper, rust craft helper download, rust durability, rust durability download, rust cheat features, rust menu tabs, rust cheat overlay, rust external overlay, rust cheat config, rust cheat profile, rust menu settings, rust cheat guide, rust cheat setup, rust cheat tutorial, rust cheat not working

rust cheat update, rust cheat reddit, rust cheat github, rust cheat working, rust menu cheatz download, rust best cheats, rust cheat pc, rust cheat windows 10, rust cheat windows 11, rust cheat system requirements

[![Download Rust Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<sub>Rust Menu Cheatz · 2026</sub>
