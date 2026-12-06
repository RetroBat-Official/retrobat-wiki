---
description: Hori, Nintendo
---

# Super Game Boy

<div align="left"><figure><img src="../../../../.gitbook/assets/image (833).png" alt="" width="353"><figcaption></figcaption></figure></div>

## Overview

The **Super Game Boy** is a Nintendo adapter released in 1994. Plugged into the Super Nintendo cartridge slot, it takes a Game Boy cartridge and shows the game on the TV, with a home console controller. It adds a decorative border around the picture and colors the games in four shades.

Games made for it go further: dedicated borders, several palettes, Super Nintendo sounds, sometimes two-player modes (Donkey Kong, Kirby's Dream Land 2, Pokémon Red, Blue and Yellow, Space Invaders…). The **Super Game Boy 2**, released only in Japan in 1998, adds a Game Link cable port and runs at the exact Game Boy speed (the first model is about 2% faster).

The games are Game Boy games: buttons and most options are described on the [**Game Boy**](../../portable-game-consoles/nintendo-portable-game-consoles/game-boy.md) page.

{% embed url="https://en.wikipedia.org/wiki/Super_Game_Boy" %}

## At a glance

<table><thead><tr><th width="221.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\sgb</code></td></tr><tr><td><strong>Extensions</strong></td><td>.gb .gbc .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mgba</td></tr><tr><td><strong>BIOS</strong></td><td>None with the default emulator (<code>SGB1.sfc</code> or <code>SGB2.sfc</code> needed for mesen-s, bsnes and Mesen)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, BizHawk; Mesen with hotkeys; mGBA from its menu</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro cores, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

| Emulator                         | For whom?       | Strengths                                                                                     | Limits                                                                                                                                     |
| -------------------------------- | --------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **libretro: mgba** (default)     | Everyone        | No file to add, Super Game Boy borders and palettes, RetroAchievements, netplay.              | Features that need the Super Nintendo are not reproduced (see [**Super Nintendo emulation**](super-game-boy.md#super-nintendo-emulation)). |
| **libretro: sameboy**            | Purists         | Very accurate emulation, built-in boot ROM and borders: no file to add. RetroAchievements.    | Same limit as mgba.                                                                                                                        |
| **libretro: mesen-s**            | Purists         | Emulates the Super Nintendo with the real Super Game Boy cartridge: everything is reproduced. | `SGB1.sfc` or `SGB2.sfc` needed.                                                                                                           |
| **libretro: bsnes**              | Purists         | Emulates the Super Nintendo with the real Super Game Boy cartridge.                           | `SGB1.sfc` or `SGB2.sfc` needed. More demanding.                                                                                           |
| **libretro: gearboy**            | Curious players | Recent emulator, Super Game Boy borders.                                                      | Same limit as mgba.                                                                                                                        |
| **mesen**                        | Mesen users     | Mesen 2, with the real Super Game Boy cartridge, debugging tools.                             | `SGB1.sfc` or `SGB2.sfc` needed. No RetroAchievements. Save states with hotkeys.                                                           |
| **mgba** (standalone)            | mGBA users      | mGBA for Windows.                                                                             | Only games made for the Super Game Boy use it. No RetroAchievements.                                                                       |
| **bizhawk: BSNES**, **Gambatte** | BizHawk users   | RetroAchievements, save states in the RetroBat menu.                                          | —                                                                                                                                          |

**If in doubt, keep libretro: mgba.**

## BIOS

No file is needed with the default emulator (mgba) or with sameboy.

mesen-s, bsnes and Mesen emulate the Super Nintendo: they need the program of the Super Game Boy cartridge, `SGB1.sfc` or `SGB2.sfc`. Without it, bsnes does not start the game, Mesen shows an error and mesen-s starts the game without the Super Game Boy. When both files are present, mesen-s and Mesen use the Super Game Boy 2, bsnes the Super Game Boy (see [**Super Game Boy or Super Game Boy 2**](super-game-boy.md#super-game-boy-or-super-game-boy-2)).

| File            | Description                | Used by                         | Folder | md5                              |
| --------------- | -------------------------- | ------------------------------- | ------ | -------------------------------- |
| `sgb_boot.bin`  | Super Game Boy boot ROM    | mgba core, mGBA, BizHawk        | `bios` | d574d4f9c12f305074798f54c091a8b4 |
| `sgb2_boot.bin` | Super Game Boy 2 boot ROM  | mGBA, BizHawk                   | `bios` | e0430bca9925fb9882148fd2dc2418c1 |
| `SGB1.sfc`      | Super Game Boy cartridge   | mesen-s core, bsnes core, Mesen | `bios` | b15ddb15721c657d82c5bab6db982ee9 |
| `SGB2.sfc`      | Super Game Boy 2 cartridge | mesen-s core, bsnes core, Mesen | `bios` | 8ecd73eb4edf7ed7e81aef1be80031d5 |

All these files are optional and checked by RetroBat. The mgba core reads the boot ROM as `sgb_bios.bin`: RetroBat copies it from `sgb_boot.bin`.

## Which game format?

<table><thead><tr><th width="184">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.gb</strong></td><td>Game Boy cartridge image.</td></tr><tr><td><strong>.gbc</strong></td><td>Game Boy Color cartridge image (black cartridges, Game Boy compatible).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game (one game per archive).</td></tr></tbody></table>

In this system, all games run on the Super Game Boy, even those not made for it (default border and palette). Game Boy Color compatible games lose their Game Boy Color colors and get the Super Game Boy ones. Game Boy Color only games (clear cartridges) do not work on the Super Game Boy: put them in `roms\gbc`.

## Controls

RetroBat sets up the controllers automatically. The buttons are the Game Boy ones (SOUTH = B, EAST = A, SELECT, START), as on the [**Game Boy**](../../portable-game-consoles/nintendo-portable-game-consoles/game-boy.md) page, with the **INVERT FACE BUTTONS** and **REMAP SELECT TO** options.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (834).png" alt="" width="338"><figcaption></figcaption></figure></div>

### Hotkeys

libretro cores use the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page). Mesen and BizHawk use the RetroBat hotkeys (see the [**Game Boy**](../../portable-game-consoles/nintendo-portable-game-consoles/game-boy.md#hotkeys) page). With mGBA, only HOTKEY + START (exit) is set up.

## Folders

<table><thead><tr><th width="282.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores, Mesen, mGBA: game saves</td><td><code>saves\sgb</code></td></tr><tr><td>libretro cores: save states</td><td><code>saves\sgb\libretro.&#x3C;core></code> (e.g. <code>saves\sgb\libretro.mgba</code>)</td></tr><tr><td>Mesen: save states</td><td><code>saves\sgb\mesen\SaveStates</code></td></tr><tr><td>mGBA: save states</td><td><code>saves\sgb\mgba\sstates</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\sgb\bizhawk</code></td></tr><tr><td>BIOS</td><td><code>bios</code> (copied by RetroBat to <code>emulators\mesen\Firmware</code> for Mesen)</td></tr><tr><td>Screenshots</td><td><p><code>screenshots\mesen</code></p><p><code>screenshots\mgba</code></p><p><code>screenshots\bizhawk\sgb</code></p></td></tr></tbody></table>

## Guides

### Super Nintendo emulation

The Super Game Boy is a Super Nintendo cartridge: some games send it sounds or programs (the arcade mode of Space Invaders runs entirely on the Super Nintendo). mesen-s, bsnes, Mesen and BizHawk (BSNES core) emulate the Super Nintendo and the real cartridge: they reproduce everything, with `SGB1.sfc` or `SGB2.sfc`. mgba, sameboy and gearboy reproduce the borders and colors, without the Super Nintendo.

### Super Game Boy or Super Game Boy 2

<table><thead><tr><th width="202.75">Emulator</th><th>Model</th></tr></thead><tbody><tr><td>mesen-s core</td><td>Super Game Boy 2 if <code>SGB2.sfc</code> is present, otherwise Super Game Boy.</td></tr><tr><td>bsnes core</td><td>Super Game Boy (<code>SGB1.sfc</code>), or Super Game Boy 2 if only <code>SGB2.sfc</code> is present.</td></tr><tr><td>Mesen</td><td>Like mesen-s; <strong>EMULATION > USE SGB2</strong> to choose.</td></tr><tr><td>sameboy core</td><td>Super Game Boy (built-in ROM).</td></tr></tbody></table>

### Borders

<table><thead><tr><th width="174">Emulator</th><th>Option</th></tr></thead><tbody><tr><td>mgba core</td><td><strong>VISUAL RENDERING > USE SGB BORDERS</strong> (enabled by default).</td></tr><tr><td>gearboy core</td><td><strong>VISUAL RENDERING > USE SGB BORDERS</strong> (enabled by default).</td></tr><tr><td>Mesen</td><td><strong>VISUAL RENDERING > HIDE SGB BORDERS</strong>.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="339">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start with bsnes</td><td>Add <code>SGB1.sfc</code> or <code>SGB2.sfc</code> to <code>bios</code>.</td></tr><tr><td>Mesen shows "Super Gameboy firmware is missing"</td><td>Add <code>SGB1.sfc</code> or <code>SGB2.sfc</code> to <code>bios</code>.</td></tr><tr><td>No border with mesen-s, the game is in Game Boy Color colors</td><td>Add <code>SGB1.sfc</code> or <code>SGB2.sfc</code> to <code>bios</code>.</td></tr><tr><td>A Game Boy Color game does not start</td><td>Game Boy Color only games go in <code>roms\gbc</code>.</td></tr><tr><td>The game only has a plain border</td><td>The game is not made for the Super Game Boy: this is normal.</td></tr></tbody></table>
