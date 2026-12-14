---
description: MAME Team
---

# HomeBrew MAME

<div align="left"><figure><img src="../../../.gitbook/assets/image (905).png" alt="" width="492"><figcaption></figcaption></figure></div>

## Overview

**HBMAME** (HomeBrew MAME) is a version derived from MAME, maintained by Robbbert, one of the MAME developers. It runs what MAME refuses to include: **hacks** of arcade games (modified versions of Street Fighter II, of Neo Geo games or of DoDonPachi…), **homebrews** (amateur games for arcade boards) and translations.

HBMAME is frozen on an old MAME version and has its own romsets: a romset must match the HBMAME version shipped with RetroBat.

{% embed url="https://arcade.mameworld.info/hbmame/index.html" %}

## At a glance

<table><thead><tr><th width="249"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\hbmame</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .hb</td></tr><tr><td><strong>Default emulator</strong></td><td>hbmame</td></tr><tr><td><strong>BIOS</strong></td><td>Depends on the game (see BIOS)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; HBMAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr><tr><td><strong>Light guns</strong></td><td>hbmame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="154">Emulator</th><th width="152.25">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>hbmame</strong> (default)</td><td>Everyone</td><td>Runs every game of the HBMAME romset. Same options and hotkeys as MAME.</td><td>—</td></tr><tr><td><strong>libretro: mame</strong></td><td>Games that also exist in MAME</td><td>Shaders, bezels, netplay.</td><td>It is MAME, not HBMAME: hacks and homebrews specific to HBMAME do not start.</td></tr></tbody></table>

**When in doubt, keep hbmame.**

## BIOS

As with MAME, some games need a shared BIOS or "device" romset: `neogeo.zip` for Neo Geo games, `qsound.zip` for CPS-2 games, etc. Take them from the HBMAME romset: its `neogeo.zip`, for example, holds BIOS that the MAME one does not have.

Put them at the **root of the** `bios` **folder** or next to the games in `roms\hbmame`. HBMAME looks in both.

RetroBat does not check for these BIOS.

## Which game format?

<table><thead><tr><th width="109">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong></td><td>The game romset. Do not rename or unzip it.</td></tr><tr><td><strong>.hb</strong></td><td>Empty file that launches a clone stored in the romset of its parent game (see Guides).</td></tr><tr><td>.chd</td><td>Hard disk or CD of a game. It goes in a folder named after the game, next to the romset.</td></tr></tbody></table>

Some games use **samples** (recorded sounds), to put in `bios\hbmame\samples`.

For romset types (merged, split, non-merged) and CHD files, see [**The Arcade Guide**](../../arcade-guide.md) page.

## Controls

RetroBat sets up controllers automatically, with the default MAME layout:

<table><thead><tr><th width="202">Cabinet button</th><th width="229.25">RetroBat controller</th><th>Keyboard</th></tr></thead><tbody><tr><td>Directions</td><td>D-pad / left stick</td><td>Arrows</td></tr><tr><td>Button 1</td><td>WEST</td><td>Left CTRL</td></tr><tr><td>Button 2</td><td>SOUTH</td><td>Left ALT</td></tr><tr><td>Button 3</td><td>EAST</td><td>SPACE</td></tr><tr><td>Button 4</td><td>NORTH</td><td>Left SHIFT</td></tr><tr><td>Button 5</td><td>L1</td><td>Z</td></tr><tr><td>Button 6</td><td>R1</td><td>X</td></tr><tr><td>Button 7</td><td>L2</td><td>C</td></tr><tr><td>Button 8</td><td>R2</td><td>V</td></tr><tr><td>Credit</td><td>SELECT</td><td>5</td></tr><tr><td>Start</td><td>START</td><td>1</td></tr><tr><td>Service</td><td>L3</td><td>9</td></tr><tr><td>Test</td><td>R3</td><td>0</td></tr></tbody></table>

With **hbmame**, this layout applies to every game: the per-game configurations of RetroBat are only used by MAME. On an arcade stick, set **CONTROLS > CONTROLLER LAYOUT** to match your panel. The **CONTROLS > TEST/SERVICE ON L3/R3** option removes test and service from the controller.

With **libretro: mame**, buttons are set as on the [**MAME**](mame.md) page.

To fix the buttons of a game or use a controller profile, see the [**MAME controller mapping**](../../../controllers/specific_mapping/mame64-controller-mapping.md) page: it also applies to HBMAME, with the `saves\hbmame` folders (see [**Folders**](homebrew-mame.md#folders)).

### Light guns

With hbmame, turn on **GUNS > ENABLE GUN**. The options are the same as with MAME (see the [**MAME**](mame.md) page).

### Hotkeys

**hbmame**

| Hotkey             | Action       | Keyboard  |
| ------------------ | ------------ | --------- |
| **HOTKEY + START** | Quit         | ESC       |
| HOTKEY + SOUTH     | HBMAME menu  | TAB       |
| HOTKEY + WEST      | Save state   | F2        |
| HOTKEY + NORTH     | Load state   | F4        |
| HOTKEY + RIGHT     | Fast forward | SPACE     |
| HOTKEY + LEFT      | Rewind       | BACKSPACE |
| HOTKEY + R1        | Tilt         | T         |
| —                  | Pause        | P         |

**libretro: mame** uses the RetroArch hotkeys (see the [**Hotkeys**](../../../navigation/hotkeys.md) page).

## Folders

<table><thead><tr><th width="259">Content</th><th>Folder</th></tr></thead><tbody><tr><td>BIOS and devices</td><td><code>bios</code> (at the root) or <code>roms\hbmame</code></td></tr><tr><td>Samples</td><td><code>bios\hbmame\samples</code></td></tr><tr><td>Ini files</td><td><code>bios\hbmame\ini</code></td></tr><tr><td>Software lists (hash)</td><td><code>bios\hbmame\hash</code></td></tr><tr><td>Per-game settings (cfg)</td><td><code>saves\hbmame\cfg</code></td></tr><tr><td>Controller profiles</td><td><code>saves\hbmame\ctrlr</code></td></tr><tr><td>Cabinet memory (NVRAM)</td><td><code>saves\hbmame\nvram</code></td></tr><tr><td>Save states</td><td><code>saves\hbmame\states</code></td></tr><tr><td>Your artworks</td><td><code>saves\hbmame\artwork</code></td></tr><tr><td>Cheat codes</td><td><code>cheats\hbmame</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Launching a clone from a merged romset

In a **merged** romset, a game and all its variants (clones, hacks) are in a single file: `ddonpach.zip` holds DoDonPachi and its "Arrange" hack (`ddonpacha`). EmulationStation then shows only the parent game.

To launch a clone:

1. Keep the parent romset (`ddonpach.zip`) in `roms\hbmame`.
2. Next to it, create an empty file named after the clone, with the `.hb` extension: `ddonpacha.hb`.
3. Update the game list: the clone shows up and starts with hbmame, which finds its files in the parent romset.

With a **split** or **non-merged** romset, each clone has its own `.zip` file: there is nothing to do.

<div align="left"><figure><img src="../../../.gitbook/assets/image (906).png" alt=""><figcaption></figcaption></figure></div>

### Checking a romset

HBMAME has its own interface, `emulators\hbmame\hbmameui.exe`. Started outside RetroBat, it can audit your romsets: a game marked in red will not start (missing file or romset from another version).

## Known issues

<table><thead><tr><th width="322.75">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td>The romset does not match the HBMAME version, or a BIOS is missing (see <a href="homebrew-mame.md#bios">BIOS</a>). Check it with <code>hbmameui.exe</code>.</td></tr><tr><td>The game does not start with libretro: mame</td><td>The game only exists in HBMAME: use hbmame.</td></tr><tr><td>A hack is missing from the list</td><td>It is stored in the romset of its parent game: create its <code>.hb</code> file (see <a href="homebrew-mame.md#launching-a-clone-from-a-merged-romset">Guides</a>).</td></tr><tr><td>A Neo Geo game shows a BIOS error</td><td>Use the <code>neogeo.zip</code> of the HBMAME romset.</td></tr></tbody></table>
