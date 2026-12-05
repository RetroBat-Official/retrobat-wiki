---
description: Microsoft
---

# MSX2

<div align="left"><figure><img src="../../../../.gitbook/assets/image (807).png" alt="" width="338"><figcaption></figcaption></figure></div>

## Overview

**MSX2** is the second generation of the MSX standard, in 1985. It keeps the Z80 but adds the V9938 video chip (512 colors, 128 KB of video memory on most machines, 80 columns); many machines have a disk drive. It also runs MSX games.

It is the generation of Konami's great MSX games: Metal Gear, Metal Gear 2: Solid Snake, Vampire Killer, Space Manbow, Snatcher, SD Snatcher… but also Aleste or Ys.

MSX games have their own system (`roms\msx1`), like MSX2+ (`roms\msx2+`) and MSX turbo R (`roms\msxturbor`).

{% embed url="https://en.wikipedia.org/wiki/MSX" %}

## At a glance

<table><thead><tr><th width="245.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\msx2</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z .rom .ri .mx1 .mx2 .dsk .cas .wav .ogv .m3u</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: bluemsx</td></tr><tr><td><strong>BIOS</strong></td><td>None with bluemsx (supplied with RetroBat); openMSX: machine BIOS</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores, openMSX</td></tr><tr><td><strong>RetroAchievements</strong></td><td>bluemsx core</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="136.5">Emulator</th><th width="99">For whom?</th><th>Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: bluemsx</strong> (default)</td><td>Everyone</td><td>Nothing to add (BIOS supplied), cartridges, disks and cassettes, multi-disk games (<code>.m3u</code>), RetroAchievements, netplay.</td><td>No laserdisc and no <code>.wav</code> cassettes.</td></tr><tr><td><strong>openmsx</strong></td><td>Purists</td><td>Very accurate emulation of real machines, laserdisc, extensions (FM-PAC, SCC+, MoonSound…), mouse, Mega Drive pad.</td><td>Machine BIOS to add. No RetroAchievements and no <code>.m3u</code>.</td></tr></tbody></table>

**If in doubt, keep libretro: bluemsx.**

## BIOS

With **bluemsx**, nothing to add: its files are supplied with RetroBat in `bios\Machines` and `bios\Databases` (do not delete them).

With **openMSX**, the machine BIOS go to `bios\openmsx\share\systemroms`. All files are optional and checked by RetroBat; if one is missing for the machine in use, RetroBat shows its name at launch.

| File                      | Used for                                                  | Folder                          | md5                              |
| ------------------------- | --------------------------------------------------------- | ------------------------------- | -------------------------------- |
| `nms8245_basic-bios2.rom` | Philips NMS 8245, default openMSX machine                 | `bios\openmsx\share\systemroms` | ec3a01c91f24fbddcbcab0ad301bc9ef |
| `nms8245_disk.rom`        | Philips NMS 8245, default openMSX machine                 | `bios\openmsx\share\systemroms` | 3525ea046ddedc66991790eeae32acfd |
| `nms8245_disk_1.06.rom`   | Philips NMS 8245, default openMSX machine                 | `bios\openmsx\share\systemroms` | 57509815f93e2817d3eb57e20286c7fb |
| `nms8245_msx2sub.rom`     | Philips NMS 8245, default openMSX machine                 | `bios\openmsx\share\systemroms` | 248514aba82a0ec7fe2a9106862b05cd |
| `fs-5500_basic-bios2.rom` | National FS-5500F2 (**MACHINE** option)                   | `bios\openmsx\share\systemroms` | 5bf4fdfd3c3ffea3e573b386550cb3fa |
| `fs-5500_disk.rom`        | National FS-5500F2 (**MACHINE** option)                   | `bios\openmsx\share\systemroms` | 86269da485e852d9f581ac27f4ba32ff |
| `fs-5500_kanjibasic.rom`  | National FS-5500F2 (**MACHINE** option)                   | `bios\openmsx\share\systemroms` | afbe6ba903453902540ae988cc89dc7b |
| `fs-5500_kanjifont.rom`   | National FS-5500F2 (**MACHINE** option)                   | `bios\openmsx\share\systemroms` | 090539674630c1338a90a1df943a93e2 |
| `fs-5500_msx2sub.rom`     | National FS-5500F2 (**MACHINE** option)                   | `bios\openmsx\share\systemroms` | dcd5e2388115172f2fb48875b2089dbf |
| `fs-5500_superimp.rom`    | National FS-5500F2 (**MACHINE** option)                   | `bios\openmsx\share\systemroms` | 7eb6ae0fbe9736b20dda8dcbd5064f67 |
| `fmpac.rom`               | FM-PAC extension (**SLOT EXTENSION** option)              | `bios\openmsx\share\systemroms` | 6f69cc8b5ed761b03afd78000dfb0e19 |
| `yrw801.rom`              | MoonSound extension (**ENABLE SUNRISE MOONSOUND** option) | `bios\openmsx\share\systemroms` | 42af93619160ef2116416f74a6cb12f2 |

For another machine chosen with **EMULATION > MACHINE**, add its files: RetroBat shows the name of the missing one.

## Which game format?

<table><thead><tr><th width="236.5">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.rom</strong>, <strong>.ri</strong>, <strong>.mx1</strong>, <strong>.mx2</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.dsk</strong></td><td>Disk image.</td></tr><tr><td><strong>.cas</strong></td><td>Cassette image.</td></tr><tr><td><strong>.wav</strong></td><td>Cassette recording (openMSX).</td></tr><tr><td><strong>.ogv</strong></td><td>Laserdisc video for the Pioneer PX-7 (openMSX).</td></tr><tr><td><strong>.m3u</strong></td><td>List of the disks of a game, one per line (bluemsx).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>A compressed game (one game per archive).</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically for all emulators. The MSX joystick has two buttons:

<table><thead><tr><th width="246.5">RetroBat controller</th><th>MSX joystick</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>Button 1 (main fire)</td></tr><tr><td>EAST</td><td>Button 2</td></tr></tbody></table>

The PC keyboard stays active: the MSX keys (F1 to F5, SPACE, RETURN…) are on the same PC keys. To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../../controllers/pad2key.md) page.

<table><thead><tr><th width="233.25">Option</th><th width="135.75">Emulator</th><th>Effect</th></tr></thead><tbody><tr><td><strong>CONTROLS > PLAYER 1 CONTROLLER TYPE > RETROPAD AS KEYBOARD</strong></td><td>bluemsx core</td><td>For games without joystick support: d-pad = keyboard arrows, SOUTH = SPACE, EAST = RETURN, NORTH = CTRL, WEST = GRAPH.</td></tr><tr><td><strong>CONTROLS > JOYSTICK TYPE > MEGADRIVE JOYSTICK</strong></td><td>openMSX</td><td>Mega Drive pad (JoyMega adapter) for the games that support it: SOUTH = A, EAST = B, R1 = C, WEST = X, NORTH = Y, L1 = Z.</td></tr><tr><td><strong>CONTROLS > USE MOUSE</strong></td><td>openMSX</td><td>Plugs a mouse in the joystick port, for mouse games and software.</td></tr></tbody></table>

<div align="left"><figure><img src="../../../../.gitbook/assets/image (808).png" alt=""><figcaption></figcaption></figure></div>

### Hotkeys

The bluemsx core uses the standard RetroArch hotkeys (see the [**Hotkeys**](../../../../navigation/hotkeys.md) page).

openMSX:

<table><thead><tr><th width="234">Action</th><th width="188.25">Controller</th><th>Keyboard</th></tr></thead><tbody><tr><td>Exit</td><td>HOTKEY + START</td><td><code>ALT</code> + <code>Esc</code></td></tr><tr><td>Pause</td><td>HOTKEY + SOUTH</td><td><code>ALT</code> + <code>P</code></td></tr><tr><td>Save state</td><td>HOTKEY + WEST</td><td><code>ALT</code> + <code>F2</code></td></tr><tr><td>Load state</td><td>HOTKEY + NORTH</td><td><code>ALT</code> + <code>F3</code></td></tr><tr><td>Rewind (2 seconds)</td><td>HOTKEY + Left</td><td>—</td></tr><tr><td>Fast forward (on / off)</td><td>HOTKEY + Right</td><td>—</td></tr><tr><td>Fullscreen</td><td>—</td><td><code>ALT</code> + <code>F</code></td></tr></tbody></table>

The F1 to F5 keys stay those of the MSX keyboard, used by the games: this is why the openMSX keyboard hotkeys use `ALT`. The save slot is the one chosen in the EmulationStation save states menu.

## Folders

<table><thead><tr><th width="310.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro cores: game saves</td><td><code>saves\msx2</code></td></tr><tr><td>libretro cores: save states</td><td><p><code>saves\msx2\libretro.&#x3C;core></code></p><p>(e.g. <code>saves\msx2\libretro.bluemsx</code>)</p></td></tr><tr><td>openMSX: save states</td><td><code>saves\msx2\openmsx</code></td></tr><tr><td>openMSX: game saves (SRAM)</td><td><code>bios\openmsx\persistent</code></td></tr><tr><td>bluemsx: system files</td><td><p><code>bios\Machines</code></p><p><code>bios\Databases</code></p></td></tr><tr><td>openMSX: BIOS</td><td><code>bios\openmsx\share\systemroms</code></td></tr><tr><td>openMSX: personal controller scripts (<strong>USE USER JOYSTICK SCRIPT</strong>)</td><td><code>emulators\openmsx\share\scripts</code> (<code>userjoystick1.tcl</code> to <code>userjoystick3.tcl</code>)</td></tr></tbody></table>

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

By default, bluemsx emulates an **MSX2** machine and openMSX a **Philips NMS 8245**.

* bluemsx: **EMULATION > FORCE MSX TYPE** changes the generation, for example for a game of another generation stored in the wrong folder.
* openMSX: **EMULATION > MACHINE** chooses another real machine (add its BIOS). For a laserdisc, RetroBat uses the Pioneer PX-7.

## Known issues

<table><thead><tr><th width="297.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>openMSX reports a missing BIOS file</td><td>Add the file shown to <code>bios\openmsx\share\systemroms</code> (see <a href="msx2.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>A cartridge does not start with bluemsx</td><td>Try openMSX, or choose the cartridge type with <strong>EMULATION > CART MAPPER</strong>.</td></tr><tr><td>The game does not respond to the controller</td><td>The game is played with the keyboard: use the PC keyboard or <strong>RETROPAD AS KEYBOARD</strong> (see <a href="msx2.md#controls"><strong>Controls</strong></a>).</td></tr><tr><td>A <code>.m3u</code>, <code>.wav</code> or <code>.ogv</code> file does not start</td><td><code>.m3u</code>: bluemsx only; <code>.wav</code> and <code>.ogv</code>: openMSX only.</td></tr></tbody></table>
