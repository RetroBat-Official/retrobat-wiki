---
description: VTech
---

# CreatiVision

<div align="left"><figure><img src="../../../../.gitbook/assets/image (870).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **CreatiVision** (VTech, 1982) is a hybrid machine, halfway between a game console and a computer. Its two controllers, stored on top, combine a joystick, two fire buttons and a rubber keypad: put together, they form the computer keyboard. Each game came with an overlay card to slide onto the controller to show the keys. It was sold under several names (FunVision, Dick Smith Wizzard, Hanimex Rameses…).

{% embed url="https://en.wikipedia.org/wiki/VTech_CreatiVision" %}

## At a glance

<table><thead><tr><th width="230.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\crvision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .rom .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: jollycv</td></tr><tr><td><strong>BIOS</strong></td><td><code>bioscv.rom</code> (jollycv), <code>crvision.zip</code> (MAME)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: jollycv, libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: jollycv</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: jollycv, libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                        | For whom?  | Strengths                                                           | Limitations               |
| ------------------------------- | ---------- | ------------------------------------------------------------------- | ------------------------- |
| **libretro: jollycv** (default) | Everyone   | RetroAchievements, save states, netplay, games start straight away. | —                         |
| **libretro: mame**              | MAME users | Save states, netplay, cassettes.                                    | —                         |
| **mame64** (MAME)               | MAME users | Standalone MAME, always up to date.                                 | Save states with hotkeys. |

**When in doubt, keep libretro: jollycv.**

## BIOS

| File           | Folder           | md5                              | Content                                    | Used by                           |
| -------------- | ---------------- | -------------------------------- | ------------------------------------------ | --------------------------------- |
| `bioscv.rom`   | `bios`           | 3b1ef759d8e3fb4071582efd33dd05f9 | Console BIOS                               | libretro: jollycv (required)      |
| `crvision.zip` | `bios`           |                                  | `crvision.u20` (same file as `bioscv.rom`) | libretro: mame, mame64 (required) |
| `crvision.xml` | `bios\mame\hash` |                                  | MAME cartridge list                        | libretro: mame, mame64            |

## Which game format?

<table><thead><tr><th width="152.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>crvision</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically (two players).

| RetroBat controller       | libretro: jollycv | MAME (libretro: mame, mame64) |
| ------------------------- | ----------------- | ----------------------------- |
| D-pad                     | Joystick          | Joystick                      |
| SOUTH                     | Left fire         | Button 2                      |
| EAST                      | Right fire        | —                             |
| WEST                      | —                 | Button 1                      |
| SELECT                    | Start 1           | —                             |
| START                     | Start 2           | —                             |
| L2 + SELECT or L2 + START | RESET             | —                             |

With MAME, the other console keys are on the keyboard.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="276.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>jollycv core: save states</td><td><code>saves\crvision\libretro.jollycv</code></td></tr><tr><td>mame core: save states</td><td><code>saves\crvision\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Starting games

On the real console, you press RESET to take control when a game starts. With libretro: jollycv, RetroBat does this RESET automatically: the game is playable straight away.

### Other useful options

<table><thead><tr><th width="140.75">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>libretro: jollycv</td><td><strong>VISUAL RENDERING > NO SPRITE LIMIT</strong></td><td>Removes flickering when many objects are on screen.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="304">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start with jollycv</td><td><code>bioscv.rom</code> is missing from <code>bios</code>, or its md5 does not match.</td></tr><tr><td>The game does not start with MAME</td><td><code>crvision.zip</code> is missing from <code>bios</code>.</td></tr></tbody></table>
