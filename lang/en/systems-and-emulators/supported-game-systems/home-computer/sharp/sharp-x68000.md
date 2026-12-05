---
description: Sharp
---

# Sharp X68000

<div align="left"><figure><img src="../../../../.gitbook/assets/image (796).png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **Sharp X68000** is a Japanese computer released in 1987 and sold only in Japan until 1993 (X68030). With its Motorola 68000 CPU and graphics and sound chips (Yamaha YM2151 FM chip, ADPCM sound) close to those of the arcade boards of the time, it received very faithful ports of arcade games: Street Fighter II, Final Fight, Gradius, Ghouls'n Ghosts… as well as exclusives such as Akumajō Dracula (Castlevania Chronicles).

{% embed url="https://en.wikipedia.org/wiki/X68000" %}

## At a glance

<table><thead><tr><th width="224"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\x68000</code></td></tr><tr><td><strong>Extensions</strong></td><td>.dim .img .d88 .88d .hdm .dup .2hd .xdf .hdf .cmd .m3u .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: px68k</td></tr><tr><td><strong>BIOS</strong></td><td><code>iplrom.dat</code> and <code>cgrom.dat</code> required</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro core</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro core</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="144.25">Emulator</th><th width="101.5">For whom?</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: px68k</strong> (default)</td><td>Everyone</td><td>Save states, rewind, netplay, 8-button pads (Mega Drive, Super Famicom).</td><td>—</td></tr><tr><td><strong>xm6pro</strong></td><td>Purists</td><td>XM6 Pro-68k: more accurate emulation, MIDI board, hard disks, <code>.zip</code> read directly.</td><td>No save states handled by RetroBat, no <code>.cmd</code>.</td></tr></tbody></table>

**If in doubt, keep libretro: px68k.**

## BIOS

<table><thead><tr><th width="127.75">File</th><th width="147.5">Description</th><th width="128.5">Folder</th><th>md5</th></tr></thead><tbody><tr><td><code>iplrom.dat</code></td><td>Boot ROM (IPL)</td><td><code>bios\keropi</code></td><td>7fd4caabac1d9169e289f0f7bbf71d8e</td></tr><tr><td><code>cgrom.dat</code></td><td>Character font</td><td><code>bios\keropi</code></td><td>cb0a5cfcf7247a7eab74bb2716260269</td></tr></tbody></table>

Both files are required and checked by RetroBat. For XM6, RetroBat copies `iplrom.dat` to `emulators\xm6pro` (`cgrom.dat` is already supplied there).

## Which game format?

<table><thead><tr><th width="344">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dim</strong>, <strong>.xdf</strong>, <strong>.2hd</strong>, <strong>.hdm</strong>, <strong>.d88</strong>, <strong>.88d</strong>, <strong>.dup</strong>, <strong>.img</strong></td><td>Floppy disk image.</td></tr><tr><td><strong>.hdf</strong></td><td>Hard disk image (SASI).</td></tr><tr><td><strong>.cmd</strong></td><td>px68k command file (disks to load); px68k only.</td></tr><tr><td><strong>.m3u</strong></td><td>List of the disks of a game, one per line.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers of players 1 and 2 for both emulators. The X68000 joystick has two buttons:

<table><thead><tr><th width="191.5">RetroBat controller</th><th>X68000</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>Button A</td></tr><tr><td>EAST</td><td>Button B</td></tr></tbody></table>

With the px68k core, NORTH and WEST double A and B, and L2 opens the px68k menu. With XM6, controllers are read through DirectInput: the order above is the one of an Xbox controller, it can change on other models.

The PC keyboard stays active. To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../../controllers/pad2key.md) page.

<table><thead><tr><th width="281.75">Option</th><th width="122">Emulator</th><th>Effect</th></tr></thead><tbody><tr><td><strong>CONTROLS > CONTROLLER TYPE</strong></td><td>px68k core</td><td>8-button pad <strong>Megadrive (8 Buttons)</strong> or <strong>Super Famicom (8 Buttons)</strong>, for the games that support it (Capcom fighting games).</td></tr><tr><td><strong>CONTROLS > SELECT BUTTON MAPPING</strong></td><td>px68k core</td><td>Puts on SELECT a key a game needs (XF1 to XF5, OPT1, OPT2, F1, F2).</td></tr><tr><td><strong>CONTROLS > POINTER CONTROL</strong></td><td>px68k core</td><td>Pointer of mouse games driven by the mouse (default) or by the controller.</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (797).png" alt=""><figcaption></figcaption></figure></div>

### Hotkeys

The px68k core uses the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

XM6:

<table><thead><tr><th width="182.75">Action</th><th>Controller</th></tr></thead><tbody><tr><td>Exit</td><td>HOTKEY + START</td></tr></tbody></table>

## Folders

<table><thead><tr><th width="267.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Game saves</td><td>on the game's floppy or hard disk (file in <code>roms\x68000</code>)</td></tr><tr><td>px68k core: save states</td><td><code>saves\x68000\libretro.px68k</code></td></tr><tr><td>px68k core: BIOS and settings</td><td><code>bios\keropi</code></td></tr><tr><td>XM6: settings</td><td><code>emulators\xm6pro\XM6.ini</code></td></tr></tbody></table>

## Guides

### Multi-disk games

Create a `.m3u` file listing the disks of the game, one per line, and launch it instead of the disks. Example `My game.m3u`:

```
My game (Disk 1).dim
My game (Disk 2).dim
```

* px68k core: the first two disks go to drives 0 and 1. To change the disk of drive 1: HOTKEY + L1 (eject), HOTKEY + R2 / L2 (next / previous), HOTKEY + L1 (insert).
* XM6: the first two disks go to drives 0 and 1, the other ones are offered in the recent files of drive 1 (drive 1 menu).

### Hard disks

Launch the `.hdf` image directly: px68k plugs it as a hard disk, XM6 recognizes it too.

### Compressed games with XM6

XM6 reads `.zip` files itself, but does not save into them. `.7z` files are extracted by RetroBat: on exit, RetroBat offers to keep the extracted files, to keep the game saves.

## Known issues

<table><thead><tr><th width="340.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Black screen at startup</td><td>Add <code>iplrom.dat</code> and <code>cgrom.dat</code> to <code>bios\keropi</code>.</td></tr><tr><td>A game asks for a key not found on the controller</td><td>Use the keyboard, <strong>SELECT BUTTON MAPPING</strong> or the <a href="../../../../controllers/pad2key.md"><strong>Keyboard / PadToKey</strong></a> page.</td></tr><tr><td>A <code>.cmd</code> file does not start with XM6</td><td><code>.cmd</code> files are px68k only.</td></tr></tbody></table>
