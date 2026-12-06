---
description: Nintendo Hack
---

# Super NES MSU-1

<div align="left"><figure><img src="../../../../.gitbook/assets/image (841).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **MSU-1** is not a console but an imaginary chip, created by byuu (Near), the author of bsnes. It gives the Super Nintendo what the Nintendo and Sony CD drive project never delivered: a CD-quality soundtrack and the playback of videos or large amounts of data. It is supported by emulators and by flash cartridges such as the SD2SNES (FXPAK Pro).

It is mostly used by hacks that replace the music of well-known games with an orchestrated version or the one from a remake: The Legend of Zelda: A Link to the Past, Super Metroid, Chrono Trigger, Final Fantasy VI, Super Mario World, Donkey Kong Country… A few original games use it too.

Games play like Super Nintendo games: controls, hotkeys and emulator options are described on the [**Super Nintendo**](super-nintendo-entertainment-system-super-famicom.md) page.

{% embed url="https://en.wikipedia.org/wiki/Super_NES_CD-ROM" %}

## At a glance

<table><thead><tr><th width="235.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\snes-msu1</code></td></tr><tr><td><strong>Extensions</strong></td><td>.smc .sfc .squashfs</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: snes9x</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores; Snes9x and Mesen with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro cores, Snes9x (games listed on RetroAchievements)</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

| Emulator                       | For whom?            | Strengths                                                                 | Limits                                                                                                                     |
| ------------------------------ | -------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **libretro: snes9x** (default) | Everyone             | Fast and very compatible.                                                 | —                                                                                                                          |
| **libretro: mesen-s**          | Purists              | Accurate Mesen-S emulation.                                               | DSP chip games: firmware needed (see the [**Super Nintendo**](super-nintendo-entertainment-system-super-famicom.md) page). |
| **libretro: bsnes**            | Purists              | Very accurate emulation by bsnes, the emulator the MSU-1 was created for. | More demanding than snes9x.                                                                                                |
| **libretro: bsnes\_hd\_beta**  | High definition fans | High resolution Mode 7.                                                   | Beta version.                                                                                                              |
| **mesen**                      | Mesen users          | Mesen 2.                                                                  | No RetroAchievements. Doesn't read `.squashfs` files.                                                                      |
| **snes9x** (standalone)        | Snes9x users         | Snes9x for Windows, RetroAchievements.                                    | Doesn't read `.squashfs` files.                                                                                            |

**If in doubt, keep libretro: snes9x.**

## BIOS

No BIOS is needed.

## Which game format?

An MSU-1 game is made of several files with the same name:

<table><thead><tr><th width="250.25">File</th><th>Description</th></tr></thead><tbody><tr><td><code>game.sfc</code> (or <code>.smc</code>)</td><td>The game, often a Super Nintendo game modified by a patch.</td></tr><tr><td><code>game-1.pcm</code>, <code>game-2.pcm</code>…</td><td>The music, one file per track.</td></tr><tr><td><code>game.msu</code></td><td>The data (videos, pictures), for games that have some.</td></tr></tbody></table>

Put each game in its own folder, with all its files:

```
roms\snes-msu1\Super Metroid MSU-1\Super Metroid.sfc
roms\snes-msu1\Super Metroid MSU-1\Super Metroid-1.pcm
roms\snes-msu1\Super Metroid MSU-1\Super Metroid-2.pcm
...
```

The **.squashfs** format packs all the files of a game into one: RetroBat opens it for libretro cores. It is not read by the Mesen and Snes9x standalone emulators.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (842).png" alt=""><figcaption></figcaption></figure></div>

## Controls

RetroBat automatically configures controllers. Buttons, the **INVERT FACE BUTTONS** option, the multitap and hotkeys are the same as on the [**Super Nintendo**](super-nintendo-entertainment-system-super-famicom.md#controls) page.

## Folders

<table><thead><tr><th width="349">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores, Snes9x, Mesen: game saves</td><td><code>saves\snes-msu1</code></td></tr><tr><td>libretro cores: save states</td><td><code>saves\snes-msu1\libretro.&#x3C;core></code> (e.g. <code>saves\snes-msu1\libretro.snes9x</code>)</td></tr><tr><td>Snes9x: save states</td><td><code>saves\snes-msu1\snes9x\sstates</code></td></tr><tr><td>Mesen: save states</td><td><code>saves\snes-msu1\mesen\SaveStates</code></td></tr><tr><td>Screenshots</td><td><code>screenshots\snes9x</code>, <code>screenshots\mesen</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="281.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game starts without music</td><td>The <code>.pcm</code> files must be in the same folder as the game and have the same name (<code>game-1.pcm</code>…).</td></tr><tr><td>A <code>.squashfs</code> file doesn't start</td><td>Use a libretro core (the Mesen and Snes9x standalone emulators don't read it).</td></tr></tbody></table>
