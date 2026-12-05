---
description: Microsoft
---

# MSX

<div align="left"><figure><img src="../../../../.gitbook/assets/image (805).png" alt="" width="278"><figcaption></figcaption></figure></div>

## Overview

**MSX** is a home computer standard defined in 1983 by Microsoft and ASCII Corporation (Kazuhiko Nishi). The machines are built by many brands (Sony, Panasonic / National, Philips, Toshiba, Yamaha, Sanyo, Canon…) and share the same hardware: a Z80 CPU at 3.58 MHz, a TMS9918 video chip and an AY-3-8910 sound chip. MSX was mostly a success in Japan, but also in the Netherlands, Spain, South America and the Middle East.

Games were released on cartridge, cassette and disk. Konami released many of its classics on it: Knightmare, Nemesis (Gradius), The Maze of Galious, King's Valley, Penguin Adventure…

The next generations have their own system: **MSX2** (`roms\msx2`), **MSX2+** (`roms\msx2+`) and **MSX turbo R** (`roms\msxturbor`).

{% embed url="https://en.wikipedia.org/wiki/MSX" %}

## At a glance

<table><thead><tr><th width="235.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\msx1</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z .rom .ri .mx1 .mx2 .dsk .cas .wav .ogv .m3u</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: bluemsx</td></tr><tr><td><strong>BIOS</strong></td><td>None with bluemsx (supplied with RetroBat); openMSX: machine BIOS</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, openMSX</td></tr><tr><td><strong>RetroAchievements</strong></td><td>bluemsx core</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="146.5">Emulator</th><th width="100.25">For whom?</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: bluemsx</strong> (default)</td><td>Everyone</td><td>Nothing to add (BIOS supplied), cartridges, disks and cassettes, multi-disk games (<code>.m3u</code>), RetroAchievements, netplay.</td><td>No laserdisc and no <code>.wav</code> cassettes.</td></tr><tr><td><strong>libretro: fbneo</strong></td><td>FBNeo users</td><td>Cartridge games of the FBNeo MSX set, netplay.</td><td>FBNeo format games only, <code>msx.zip</code> BIOS to add.</td></tr><tr><td><strong>openmsx</strong></td><td>Purists</td><td>Very accurate emulation of real machines, laserdisc, extensions (FM-PAC, SCC+, MoonSound…), mouse, Mega Drive pad.</td><td>Machine BIOS to add. No RetroAchievements and no <code>.m3u</code>.</td></tr></tbody></table>

**If in doubt, keep libretro: bluemsx.**

## BIOS

With **bluemsx**, nothing to add: its files are supplied with RetroBat in `bios\Machines` and `bios\Databases` (do not delete them).

With **openMSX**, the machine BIOS go to `bios\openmsx\share\systemroms`. All files are optional and checked by RetroBat; if one is missing for the machine in use, RetroBat shows its name at launch.

With **fbneo**, the `msx.zip` BIOS (FBNeo format) goes to `bios\fbneo` or next to the games, in `roms\msx1`.

| File                      | Used for                                                                     | Folder                          | md5                              |
| ------------------------- | ---------------------------------------------------------------------------- | ------------------------------- | -------------------------------- |
| `vg8020_basic-bios1.rom`  | Philips VG-8020, default openMSX machine                                     | `bios\openmsx\share\systemroms` | a0452dbf5ace7d2e49d0a8029efed09a |
| `fs-a1gt_firmware.rom`    | Panasonic FS-A1GT, used by openMSX for disks (the VG-8020 has no disk drive) | `bios\openmsx\share\systemroms` | af17a344bcc177b97a4888c4c559f3ae |
| `fs-a1gt_kanjifont.rom`   | Panasonic FS-A1GT, used by openMSX for disks (the VG-8020 has no disk drive) | `bios\openmsx\share\systemroms` | acf53887c2d2783dc059a9b442c86b90 |
| `px-7_basic-bios1.rom`    | Pioneer PX-7, used by openMSX for laserdisc (`.ogv`)                         | `bios\openmsx\share\systemroms` | 9218f6dd89f7ba01e3090d44721b4260 |
| `px-7_pbasic.rom`         | Pioneer PX-7, used by openMSX for laserdisc (`.ogv`)                         | `bios\openmsx\share\systemroms` | 281809cafe63437fc4bffb3033fbd0db |
| `cf-3300_basic-bios1.rom` | National CF-3300 (**MACHINE** option)                                        | `bios\openmsx\share\systemroms` | f873f1260b14f1468fa118778ae1c3d2 |
| `cf-3300_disk.rom`        | National CF-3300 (**MACHINE** option)                                        | `bios\openmsx\share\systemroms` | 318b6aa76da71c54ccad7734356e1902 |
| `fmpac.rom`               | FM-PAC extension (**SLOT EXTENSION** option)                                 | `bios\openmsx\share\systemroms` | 6f69cc8b5ed761b03afd78000dfb0e19 |
| `yrw801.rom`              | MoonSound extension (**ENABLE SUNRISE MOONSOUND** option)                    | `bios\openmsx\share\systemroms` | 42af93619160ef2116416f74a6cb12f2 |
| `msx.zip`                 | MSX BIOS for the fbneo core                                                  | `bios\fbneo`                    | —                                |

For another machine chosen with **EMULATION > MACHINE**, add its files: RetroBat shows the name of the missing one.

## Which game format?

<table><thead><tr><th width="247.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.rom</strong>, <strong>.ri</strong>, <strong>.mx1</strong>, <strong>.mx2</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.dsk</strong></td><td>Disk image.</td></tr><tr><td><strong>.cas</strong></td><td>Cassette image.</td></tr><tr><td><strong>.wav</strong></td><td>Cassette recording (openMSX).</td></tr><tr><td><strong>.ogv</strong></td><td>Laserdisc video for the Pioneer PX-7 (openMSX).</td></tr><tr><td><strong>.m3u</strong></td><td>List of the disks of a game, one per line (bluemsx).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game (one game per archive).</td></tr></tbody></table>

For fbneo, the game must be in the FBNeo MSX set format (`.zip`).

## Controls

RetroBat sets up the controllers automatically for all emulators. The MSX joystick has two buttons:

<table><thead><tr><th width="200.25">RetroBat controller</th><th>MSX joystick</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>Button 1 (main fire)</td></tr><tr><td>EAST</td><td>Button 2</td></tr></tbody></table>

The PC keyboard stays active: the MSX keys (F1 to F5, SPACE, RETURN…) are on the same PC keys. To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../../controllers/pad2key.md) page.

<table><thead><tr><th width="239.5">Option</th><th width="144">Emulator</th><th>Effect</th></tr></thead><tbody><tr><td><strong>CONTROLS > PLAYER 1 CONTROLLER TYPE > RETROPAD AS KEYBOARD</strong></td><td>bluemsx core</td><td>For games without joystick support: d-pad = keyboard arrows, SOUTH = SPACE, EAST = RETURN, NORTH = CTRL, WEST = GRAPH.</td></tr><tr><td><strong>CONTROLS > JOYSTICK TYPE > MEGADRIVE JOYSTICK</strong></td><td>openMSX</td><td>Mega Drive pad (JoyMega adapter) for the games that support it: SOUTH = A, EAST = B, R1 = C, WEST = X, NORTH = Y, L1 = Z.</td></tr><tr><td><strong>CONTROLS > USE MOUSE</strong></td><td>openMSX</td><td>Plugs a mouse in the joystick port, for mouse games and software.</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (806).png" alt=""><figcaption></figcaption></figure></div>

### Hotkeys

The bluemsx core uses the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

openMSX:

| Action                  | Controller     | Keyboard      |
| ----------------------- | -------------- | ------------- |
| Exit                    | HOTKEY + START | `ALT` + `Esc` |
| Pause                   | HOTKEY + SOUTH | `ALT` + `P`   |
| Save state              | HOTKEY + WEST  | `ALT` + `F2`  |
| Load state              | HOTKEY + NORTH | `ALT` + `F3`  |
| Rewind (2 seconds)      | HOTKEY + Left  | —             |
| Fast forward (on / off) | HOTKEY + Right | —             |
| Fullscreen              | —              | `ALT` + `F`   |

The F1 to F5 keys stay those of the MSX keyboard, used by the games: this is why the openMSX keyboard hotkeys use `ALT`. The save slot is the one chosen in the EmulationStation save states menu.

## Folders

<table><thead><tr><th width="320.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores: game saves</td><td><code>saves\msx1</code></td></tr><tr><td>libretro cores: save states</td><td><p><code>saves\msx1\libretro.&#x3C;core></code></p><p>(e.g. <code>saves\msx1\libretro.bluemsx</code>)</p></td></tr><tr><td>openMSX: save states</td><td><code>saves\msx1\openmsx</code></td></tr><tr><td>openMSX: game saves (SRAM)</td><td><code>bios\openmsx\persistent</code></td></tr><tr><td>bluemsx: system files</td><td><p><code>bios\Machines</code></p><p><code>bios\Databases</code></p></td></tr><tr><td>openMSX: BIOS</td><td><code>bios\openmsx\share\systemroms</code></td></tr><tr><td>fbneo: BIOS</td><td><code>bios\fbneo</code></td></tr><tr><td>openMSX: personal controller scripts (<strong>USE USER JOYSTICK SCRIPT</strong>)</td><td><code>emulators\openmsx\share\scripts</code> (<code>userjoystick1.tcl</code> to <code>userjoystick3.tcl</code>)</td></tr></tbody></table>

## Guides

### Cartridges, disks and cassettes

Cartridges and disks start on their own.

For cassettes:

* with openMSX, RetroBat starts the cassette automatically;
* with bluemsx, if the game does not start on its own, type the load command given by the game (often `RUN"CAS:"` or `BLOAD"CAS:",R`), then RETURN.

If openMSX does not recognize the file type, choose it with **EMULATION > FORCE MEDIA TYPE**.

### Multi-disk games

With bluemsx, create a `.m3u` file listing the disks of the game, one per line, and launch it instead of the disks. During the game, HOTKEY + L1 ejects the disk, HOTKEY + R2 / L2 selects the next / previous one, HOTKEY + L1 inserts it again.

openMSX does not read `.m3u` files.

Example `My game.m3u`:

```
My game (Disk 1).dsk
My game (Disk 2).dsk
```

### Choosing the machine

By default, bluemsx emulates an **MSX** machine and openMSX a **Philips VG-8020**.

* bluemsx: **EMULATION > FORCE MSX TYPE** changes the generation, for example for a game of another generation stored in the wrong folder.
* openMSX: **EMULATION > MACHINE** chooses another real machine (add its BIOS). For a disk, RetroBat uses the Panasonic FS-A1GT if the chosen machine has no disk drive; for a laserdisc, the Pioneer PX-7.

### FBNeo format games

The fbneo core only reads the cartridge games of its MSX set (`.zip` archives named as in FBNeo). Add the `msx.zip` BIOS (see [**BIOS**](msx.md#bios)). Other games run with bluemsx or openMSX.

### Laserdisc

Pioneer PX-7 laserdisc games (`.ogv` video file) run with openMSX, which uses the Pioneer PX-7 machine: add its BIOS (see [**BIOS**](msx.md#bios)).

## Known issues

<table><thead><tr><th width="304">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>openMSX reports a missing BIOS file</td><td>Add the file shown to <code>bios\openmsx\share\systemroms</code> (see <a href="msx.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>A cartridge does not start with bluemsx</td><td>Try openMSX, or choose the cartridge type with <strong>EMULATION > CART MAPPER</strong>.</td></tr><tr><td>The game does not respond to the controller</td><td>The game is played with the keyboard: use the PC keyboard or <strong>RETROPAD AS KEYBOARD</strong> (see <a href="msx.md#controls"><strong>Controls</strong></a>).</td></tr><tr><td>A <code>.m3u</code>, <code>.wav</code> or <code>.ogv</code> file does not start</td><td><code>.m3u</code>: bluemsx only; <code>.wav</code> and <code>.ogv</code>: openMSX only.</td></tr><tr><td>A game does not start with fbneo</td><td>The game must be in FBNeo format, with <code>msx.zip</code> (see <a href="msx.md#fbneo-format-games"><strong>FBNeo format games</strong></a>).</td></tr></tbody></table>
