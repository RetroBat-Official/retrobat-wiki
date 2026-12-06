---
description: SNK
---

# Hyper Neo Geo 64

<div align="left"><figure><img src="../../../.gitbook/assets/image (821).png" alt="" width="375"><figcaption></figcaption></figure></div>

## Overview

The **Hyper Neo Geo 64** is SNK's 3D arcade board, released in 1997. It was meant to succeed the Neo Geo MVS by moving to 3D, with a 64-bit CPU from the same family as the Nintendo 64's. Too expensive, and up against the 3D boards of Sega and Namco, it was dropped in 1999 after only 7 games.

<details>

<summary>The 7 Hyper Neo Geo 64 games</summary>

| Romset     | Game                              | Genre          |
| ---------- | --------------------------------- | -------------- |
| `roadedge` | Road's Edge / Round Trip RV       | Racing         |
| `sams64`   | Samurai Shodown 64                | Fighting       |
| `xrally`   | Xtreme Rally / Off Beat Racer!    | Racing         |
| `bbust2`   | Beast Busters: Second Nightmare   | Shooting (gun) |
| `sams64_2` | Samurai Shodown 64: Warriors Rage | Fighting       |
| `fatfurwa` | Fatal Fury: Wild Ambition         | Fighting       |
| `buriki`   | Buriki One                        | Fighting       |

</details>

{% embed url="https://en.wikipedia.org/wiki/Hyper_Neo_Geo_64" %}

## At a glance

<table><thead><tr><th width="264"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\neogeo64</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>hng64.zip</code> (required)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators (per-game buttons for the mame core)</td></tr><tr><td><strong>Save states</strong></td><td>Not guaranteed on this board (mame core; MAME with hotkeys)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>mame core (not guaranteed on this board)</td></tr><tr><td><strong>Light guns</strong></td><td>MAME (Beast Busters: Second Nightmare)</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="163.25">Emulator</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>The current MAME in RetroArch: all 7 games are playable, per-game buttons.</td><td>Graphics and sound are still imperfect. Needs a powerful CPU.</td></tr><tr><td><strong>mame64</strong></td><td>The official MAME, with all its settings. Same emulation as the mame core.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**Keep libretro: mame.** This board is only playable in recent MAME versions.

## BIOS

<table><thead><tr><th width="157">File</th><th width="237.5">Folder</th><th>Used by</th></tr></thead><tbody><tr><td><code>hng64.zip</code></td><td><code>bios</code> or <code>roms\neogeo64</code></td><td>all emulators</td></tr></tbody></table>

`hng64.zip` is the board BIOS in MAME format. Use the one from the same MAME version as your games. It holds the BIOS of four regions: **EMULATION > SELECT BIOS** picks the region (Japan, USA, Export, Korea; Export by default). The region changes the language and some texts of the games.

RetroBat checks that `hng64.zip` is present.

## Which game format?

Games are MAME `.zip` or `.7z` romsets, to keep compressed and under their original name (`fatfurwa.zip`, `sams64.zip`…). The romset must match the MAME version of the emulator: the latest MAME version for the mame core and for mame64.

For details on romsets (non-merged, split, merged), see the [**Arcade Guide**](../../arcade-guide.md) page.

## Controls

RetroBat sets up controllers automatically for all emulators. **SELECT** inserts a coin, **START** starts the game.

**Fighting games** (Samurai Shodown 64, Warriors Rage, Fatal Fury: Wild Ambition, Buriki One): 4 buttons.

<table><thead><tr><th width="241.5">RetroBat controller</th><th>Fighting games</th></tr></thead><tbody><tr><td>WEST</td><td>Button 1</td></tr><tr><td>SOUTH</td><td>Button 2</td></tr><tr><td>EAST</td><td>Button 3</td></tr><tr><td>NORTH</td><td>Button 4</td></tr></tbody></table>

* **mame core**: per-game buttons (Buriki One uses the default layout, which is the same).
* **MAME**: same layout for all games.

**Racing games** (Road's Edge, Xtreme Rally): the left stick steers, **R2** accelerates, **L2** brakes. The other buttons are for views, gear shifts and music selection.

**Beast Busters: Second Nightmare**: three-player shooting game. In the cabinet, each player has a mounted gun. MAME emulates it as an analog stick: aim with the left stick (or the mouse), button 1 shoots, button 2 reloads, button 3 throws a grenade.

### Arcade sticks

On an arcade stick, set **CONTROLS > CONTROLLER LAYOUT** to match your panel (mame core, MAME). For more details, see the [**Arcade sticks**](../../../controllers/supported-controllers/arcade-sticks.md) page.

### Light guns

To play Beast Busters: Second Nightmare with a light gun, use MAME (mame64): RetroBat sets up gun aiming there (**GUNS > ENABLE GUN**). For more details, see the [**Light guns**](../../../controllers/supported-controllers/lightguns/) page.

### Hotkeys

libretro cores use the standard RetroArch hotkeys (see the [**Hotkeys**](../../../navigation/hotkeys.md) page). With the mame core, the MAME menu opens with **START + SOUTH**.

**MAME (mame64)**

<table><thead><tr><th width="227.75">Hotkey</th><th width="188.25">Action</th><th>Keyboard</th></tr></thead><tbody><tr><td><strong>HOTKEY + START</strong></td><td>Exit</td><td>ESC</td></tr><tr><td>HOTKEY + SOUTH</td><td>MAME menu</td><td>TAB</td></tr><tr><td>HOTKEY + WEST</td><td>Save state</td><td>F2</td></tr><tr><td>HOTKEY + NORTH</td><td>Load state</td><td>F4</td></tr><tr><td>HOTKEY + RIGHT</td><td>Fast forward</td><td>SPACE</td></tr><tr><td>HOTKEY + LEFT</td><td>Rewind</td><td>BACKSPACE</td></tr><tr><td>—</td><td>Pause</td><td>P</td></tr></tbody></table>

## Folders

<table><thead><tr><th width="321.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\neogeo64</code></td></tr><tr><td><code>hng64.zip</code> BIOS</td><td><code>bios</code> or <code>roms\neogeo64</code></td></tr><tr><td>mame core and MAME: cabinet memory (NVRAM)</td><td><code>saves\mame\nvram</code></td></tr><tr><td>mame core: save states</td><td><code>saves\neogeo64\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr><tr><td>Per-game settings (cfg)</td><td><code>saves\mame\cfg</code></td></tr><tr><td>Per-game buttons (mame core)</td><td><code>system\resources\inputmapping\libretro_mame.yml</code> (editable copy in <code>user\inputmapping</code>)</td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Service menu

The cabinet service menu sets difficulty, round time, free play… With MAME (mame64), **R3** opens the test menu and **L3** is the Service button to move in it (keyboard: **0** and **9**).

### Required power

The Hyper Neo Geo 64 is one of the heaviest boards in MAME. On a modest PC, the game slows down or the sound stutters. The mame core and MAME need the same power.

## Known issues

<table><thead><tr><th width="354">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start, a file is missing</td><td><code>hng64.zip</code> is missing, or does not match the MAME version (see <a href="hyper-neo-geo-64.md#bios"><strong>BIOS</strong></a>). Also check that the romset matches the MAME version.</td></tr><tr><td>Missing polygons, wrong textures or sound</td><td>The board emulation is still imperfect in MAME.</td></tr><tr><td>The game slows down</td><td>The PC lacks power (see <a href="hyper-neo-geo-64.md#required-power"><strong>Required power</strong></a>).</td></tr><tr><td>A save state does not load, netplay desyncs</td><td>MAME states that save states are not guaranteed on this board, and netplay relies on them.</td></tr></tbody></table>
