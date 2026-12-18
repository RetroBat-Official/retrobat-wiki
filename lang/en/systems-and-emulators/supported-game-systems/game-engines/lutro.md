# Lutro

<div align="left"><figure><img src="../../../.gitbook/assets/image (913).png" alt="" width="428"><figcaption></figcaption></figure></div>

## Overview

**Lutro** is a small **Lua** game engine made by the libretro team. It provides part of the LÖVE functions, under the name `lutro`, and runs as a RetroArch core. Lutro games are mostly sample games and homebrews.

Games made for LÖVE usually do not work with Lutro, which only has part of the LÖVE functions. They have their own system, [**LÖVE**](loeve.md).

{% embed url="https://lutro.libretro.com/" %}

## At a glance

<table><thead><tr><th width="252.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\lutro</code></td></tr><tr><td><strong>Extensions</strong></td><td>.love .lua .lutro .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: lutro</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No (except games made for it)</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="129">Emulator</th><th width="111.5">For whom?</th><th width="318">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: lutro</strong> (default)</td><td>Everyone</td><td>Only emulator for these games. RetroArch menu, bezels, shaders.</td><td>No save state for most games.</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="152.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.lutro</strong></td><td>The game in a zip archive renamed to <code>.lutro</code>. Recommended format. The <code>main.lua</code> file must be at the root of the archive.</td></tr><tr><td><strong>.lua</strong></td><td>Uncompressed game, in its own folder: <code>roms\lutro\&#x3C;game>\main.lua</code>. Lutro loads <code>main.lua</code> from the folder of the launched file.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Only work for a game made of a single <code>main.lua</code> file. For a full game, rename the <code>.zip</code> to <code>.lutro</code>.</td></tr><tr><td><strong>.love</strong></td><td>Not opened by Lutro. If it really is a Lutro game, rename it to <code>.lutro</code>.</td></tr></tbody></table>

With a `.lua` game, EmulationStation shows every `.lua` file of the folder as a game: launch `main.lua`, or prefer the `.lutro` format.

## Controls

RetroBat sets up the controller automatically (RetroPad). Each game picks its own buttons: usually the D-pad to move and SOUTH or EAST for the main action.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

| Content                                              | Folder                     |
| ---------------------------------------------------- | -------------------------- |
| `.lutro` game unpacked during play (deleted on exit) | `saves\lutro\lutro\<game>` |
| Screenshots                                          | `screenshots`              |

## Known issues

| Problem                                        | Solution                                                                                                               |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Immediate return to EmulationStation           | The `main.lua` file is not at the root of the archive: compress the content of the game folder, not the folder itself. |
| A `.zip`, `.7z` or `.love` game does not start | Rename the (zip) archive to `.lutro` (see [**Which game format?**](lutro.md#which-game-format)).                       |
| A LÖVE game does not work                      | Lutro only has part of the LÖVE functions: use the [**LÖVE**](loeve.md) system.                                        |
| Save state does not work                       | The game does not support it: this is the case for most Lutro games.                                                   |
