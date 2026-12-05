---
description: Nintendo
---

# Nintendo 64 Disk Drive

<div align="left"><figure><img src="../../../../.gitbook/assets/image (9).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Overview

The **64DD** (Disk Drive) is a magnetic disk drive that connects under the Nintendo 64. It was released in December 1999, in Japan only, with the Randnet online service, and was discontinued in 2001. It requires the Expansion Pak.

About ten disks were released: the Mario Artist series (Paint Studio, Talent Studio, Communication Kit, Polygon Studio), SimCity 64, Kyojin no Doshin and its expansion, Japan Pro Golf Tour 64… Some disks expand a cartridge game, like the **F-Zero X Expansion Kit**, which adds a track editor to F-Zero X.

Nintendo 64 cartridge games go in `roms\n64`.

{% embed url="https://en.wikipedia.org/wiki/64DD" %}

## At a glance

<table><thead><tr><th width="192.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\n64dd</code></td></tr><tr><td><strong>Extensions</strong></td><td>.v64 .z64 .n64 .zip .7z .ndd</td></tr><tr><td><strong>Default emulator</strong></td><td>mupen64 (RMG)</td></tr><tr><td><strong>BIOS</strong></td><td><code>IPL_JAP.n64</code> required (<code>IPL_USA.n64</code> and <code>IPL_DEV.n64</code> optional)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, RMG; Project64 and ares with hotkeys</td></tr></tbody></table>

## Which emulator should I choose?

| Emulator                        | For whom?       | Strengths                                                            | Limits                                                                                                                                                                             |
| ------------------------------- | --------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **mupen64** (RMG, default)      | Everyone        | Standalone disks and cartridge expansions, IPL chosen from the disk. | —                                                                                                                                                                                  |
| **libretro: mupen64plus\_next** | RetroArch users | Cartridge expansions.                                                | A standalone disk needs a dummy cartridge (see [**Full games with mupen64plus\_next**](nintendo-64-disk-drive.md#full-games-with-mupen64plus_next)). IPL to choose in the options. |
| **libretro: parallel\_n64**     | RetroArch users | Standalone disks.                                                    | No cartridge expansions.                                                                                                                                                           |
| **ares**                        | Purists         | Very accurate emulation, standalone disks and expansions.            | Save states with hotkeys.                                                                                                                                                          |
| **project64**                   | Project64 users | Standalone disks and expansions.                                     | Save states with hotkeys.                                                                                                                                                          |

**If in doubt, keep mupen64 (RMG).**

## BIOS

The 64DD boots on its own program, the IPL. All emulators need it.

<table><thead><tr><th width="132.75">File</th><th width="193.25">Description</th><th width="170.5">Folder</th><th>md5</th></tr></thead><tbody><tr><td><code>IPL_JAP.n64</code></td><td>Japanese IPL: all retail disks</td><td><code>bios\Mupen64plus</code></td><td>8d3d9f294b6e174bc7b1d2fd1c727530</td></tr><tr><td><code>IPL_USA.n64</code></td><td>American IPL (never released): a few prototypes</td><td><code>bios\Mupen64plus</code></td><td>37c36e4286d36892a9fc70eafe4104be</td></tr><tr><td><code>IPL_DEV.n64</code></td><td>Development IPL: development disks</td><td><code>bios\Mupen64plus</code></td><td>aad37b1492886b892f1821f37fd3ae34</td></tr></tbody></table>

`IPL_JAP.n64` is required, the other two are optional. All are checked by RetroBat.

RMG, Project64 and ares receive the three files and choose the IPL from the disk. libretro cores only read one: RetroBat copies the Japanese IPL for them (`IPL.n64` for mupen64plus\_next, `bios\64DD_IPL.bin` for parallel\_n64). For an American or development disk, choose **EMULATION > BIOS > USA** or **DEVKIT** in the game options.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (816).png" alt=""><figcaption></figcaption></figure></div>

## Which game format?

<table><thead><tr><th width="217.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.ndd</strong></td><td>64DD disk image.</td></tr><tr><td><strong>.z64</strong>, <strong>.v64</strong>, <strong>.n64</strong></td><td>Nintendo 64 cartridge that goes with an expansion disk (see <a href="nintendo-64-disk-drive.md#launching-a-game"><strong>Launching a game</strong></a>).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game (one game per archive).</td></tr></tbody></table>

## Controls

Controls are those of the Nintendo 64: see the [**Nintendo 64**](nintendo-64.md#controls) page, **Controls** section. The same layouts and the N64 controller recognition apply.

Hotkeys: see the [**Nintendo 64**](nintendo-64.md#hotkeys) page, **Hotkeys** section (RMG, Project64, ares; RetroArch hotkeys for libretro cores).

## Folders

<table><thead><tr><th width="335.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores: game saves</td><td><code>saves\n64dd</code></td></tr><tr><td>libretro cores: save states</td><td><code>saves\n64dd\libretro.&#x3C;core></code></td></tr><tr><td>RMG: game saves</td><td><code>saves\n64dd\sram</code></td></tr><tr><td>RMG: save states</td><td><code>saves\n64dd\mupen64</code></td></tr><tr><td>Project64: game saves and save states</td><td><p><code>saves\n64dd\project64</code></p><p><code>saves\n64dd\project64\sstates</code></p></td></tr><tr><td>ares: game saves and save states</td><td><code>saves\n64dd\ares</code></td></tr><tr><td>BIOS</td><td><code>bios\Mupen64plus</code></td></tr></tbody></table>

## Guides

### Launching a game

**Standalone disk** (Mario Artist, SimCity 64…): put the `.ndd` in `roms\n64dd` and launch it with RMG, Project64, ares or parallel\_n64.

**Expansion disk** (F-Zero X Expansion Kit…): you need the cartridge and the disk, with the same name. The disk keeps the cartridge extension, followed by `.ndd`:

<table><thead><tr><th width="215.25">File</th><th>Example</th></tr></thead><tbody><tr><td>Cartridge</td><td><code>F-Zero X - Expansion Kit (Japan).z64</code></td></tr><tr><td>Disk</td><td><code>F-Zero X - Expansion Kit (Japan).z64.ndd</code></td></tr></tbody></table>

Both files show in the list: launch either one, RetroBat finds the other (RMG, Project64, ares, mupen64plus\_next). With ares, the cartridge can also stay in `roms\n64`, with the same name.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (817).png" alt=""><figcaption></figcaption></figure></div>

### Full games with mupen64plus\_next

mupen64plus\_next only launches a disk together with a cartridge. For a standalone disk, add a dummy cartridge:

1. Rename the disk with a double extension: `SimCity 64 (Japan).ndd` becomes `SimCity 64 (Japan).z64.ndd`.
2. Copy any Nintendo 64 cartridge next to it and rename it `SimCity 64 (Japan).z64`.
3. Launch the game.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (818).png" alt=""><figcaption></figcaption></figure></div>

If the game of the dummy cartridge starts, the disk is not recognized: check the IPL (see [**BIOS**](nintendo-64-disk-drive.md#bios)) or use another dump of the disk. The other emulators do not need a dummy cartridge.

## Known issues

| Issue                                                           | Solution                                                                                                             |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| The game does not start or stays on a black screen              | Check `IPL_JAP.n64` in `bios\Mupen64plus` (see [**BIOS**](nintendo-64-disk-drive.md#bios)).                          |
| An American or development disk does not start (libretro cores) | Choose the **USA** or **DEVKIT** IPL in **EMULATION > BIOS**.                                                        |
| The cartridge game starts without the disk                      | Check the names of both files (see [**Launching a game**](nintendo-64-disk-drive.md#launching-a-game)).              |
| A standalone disk does not start with mupen64plus\_next         | See [**Full games with mupen64plus\_next**](nintendo-64-disk-drive.md#full-games-with-mupen64plus_next), or use RMG. |
| An expansion does not start with parallel\_n64                  | parallel\_n64 only reads standalone disks: use RMG.                                                                  |
