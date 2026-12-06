---
description: Nintendo Hack
---

# Game Boy MSU

## Overview

The **Game Boy MSU** system groups the Game Boy game hacks that use the **MSU-1** through the Super Game Boy. The MSU-1 is an imaginary chip created by byuu (Near), the author of bsnes, which adds CD-quality music to the Super Nintendo (see the [**Super NES MSU-1**](../../game-consoles/nintendo-game-consoles/super-nes-msu-1.md) page). Since the Super Game Boy is a Super Nintendo cartridge, a hack can modify its program to replace the music of a Game Boy game (for example The Legend of Zelda: Link's Awakening).

These games run with bsnes, which emulates the Super Nintendo and the Super Game Boy. The buttons are those of the [**Super Game Boy**](../../game-consoles/nintendo-game-consoles/super-game-boy.md) page.

## At a glance

<table><thead><tr><th width="231.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\sgb-msu1</code></td></tr><tr><td><strong>Extensions</strong></td><td>.gb .gbc .squashfs</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: bsnes</td></tr><tr><td><strong>BIOS</strong></td><td>Super Game Boy <code>.sfc</code> (modified by the hack) next to each game</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro cores (games listed on RetroAchievements)</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="169">Emulator</th><th width="152.25">For whom?</th><th width="248">Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: bsnes</strong> (default)</td><td>Everyone</td><td>Very accurate bsnes emulation, the emulator the MSU-1 was created for.</td><td>—</td></tr><tr><td><strong>libretro: bsnes_hd_beta</strong></td><td>Curious players</td><td>bsnes with the high definition options (only useful in Mode 7, which Game Boy games do not use).</td><td>Beta version.</td></tr></tbody></table>

**If in doubt, keep libretro: bsnes.**

## BIOS

There is no BIOS to put in `bios`: each game needs the Super Game Boy program, **supplied modified by the hack** (`.sfc`). bsnes looks for it next to the game, under the same name. This modified program plays the music.

Without this file, bsnes uses `SGB1.sfc` or `SGB2.sfc` from the `bios` folder (see the [**Super Game Boy**](../../game-consoles/nintendo-game-consoles/super-game-boy.md) page): the game starts without the MSU-1 music.

## Which game format?

A Game Boy MSU game is made of several files with the same name:

<table><thead><tr><th width="251.5">File</th><th>Description</th></tr></thead><tbody><tr><td><code>game.gb</code> (or <code>.gbc</code>)</td><td>The Game Boy game, sometimes modified by the hack.</td></tr><tr><td><code>game.sfc</code></td><td>The Super Game Boy program modified by the hack, renamed like the game.</td></tr><tr><td><code>game-1.pcm</code>, <code>game-2.pcm</code>…</td><td>The music, one file per track.</td></tr><tr><td><code>game.msu</code></td><td>The MSU-1 data, for hacks that have some.</td></tr></tbody></table>

Put each game in its own folder, with all its files:

```
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening.gb
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening.sfc
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening.msu
roms\sgb-msu1\Links Awakening MSU-1\Links Awakening-1.pcm
...
```

The **.squashfs** format groups all the files of a game in a single one: RetroBat opens it before starting the game.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (838).png" alt=""><figcaption></figcaption></figure></div>

## Controls

RetroBat sets up the controllers automatically. The buttons (SOUTH = B, EAST = A, SELECT, START) and the **INVERT FACE BUTTONS** and **REMAP SELECT TO** options are those of the [**Game Boy**](game-boy.md#controls) page. Hotkeys are the RetroArch ones (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

<div align="left"><figure><img src="../../../../.gitbook/assets/image (840).png" alt="" width="338"><figcaption></figcaption></figure></div>

## Folders

<table><thead><tr><th width="251.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Game saves</td><td><code>saves\sgb-msu1</code></td></tr><tr><td>Save states</td><td><code>saves\sgb-msu1\libretro.&#x3C;core></code> (e.g. <code>saves\sgb-msu1\libretro.bsnes</code>)</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="354">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game starts without the MSU-1 music</td><td>The hack's <code>.sfc</code> must be next to the game and have its name (<code>game.sfc</code>). The <code>.pcm</code> files must be named <code>game-1.pcm</code>, <code>game-2.pcm</code>…</td></tr><tr><td>The game does not start</td><td>The hack's <code>.sfc</code> is missing, and <code>SGB1.sfc</code> / <code>SGB2.sfc</code> are not in <code>bios</code>.</td></tr><tr><td>A Game Boy game without MSU-1</td><td>Put it in <code>roms\sgb</code> (Super Game Boy) or <code>roms\gb</code>.</td></tr></tbody></table>
