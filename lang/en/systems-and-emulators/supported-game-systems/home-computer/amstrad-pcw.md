---
description: Amstrad
---

# Amstrad PCW

<div align="left"><figure><img src="../../../.gitbook/assets/pcw.png" alt=""><figcaption></figcaption></figure></div>

## Presentation

The **Amstrad PCW** (Personal Computer Word-processor) is a range of computers launched in the United Kingdom in September 1985 by Amstrad, Alan Sugar's company. As with the CPC, everything is in the box: the main unit built into the green monochrome monitor, the keyboard, the 3-inch floppy drive, and even a printer. The machine starts on **LocoScript**, its word processor, and also runs the **CP/M Plus** operating system.

The PCW is built around a 4 MHz Z80 processor, with 256 KB of memory for the **PCW 8256** and 512 KB and a second drive for the **PCW 8512**. Its screen shows 720 × 256 dots in monochrome. Despite the same processor, it is not compatible with the CPC. Other models followed until 1995 (PCW 9512, PcW 9256, PcW 10, PcW 16).

Sold at a fraction of the price of the PCs of the time, the PCW was a big success in British offices and homes. It was not a games machine, but it had its games, such as Batman or Head Over Heels, and many adventure games.

{% embed url="https://en.wikipedia.org/wiki/Amstrad_PCW" %}

## At a glance

<table><thead><tr><th width="256.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\pcw</code></td></tr><tr><td><strong>Extensions</strong></td><td>.dsk .m3u .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: zesarpcw</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller configuration</strong></td><td>Automatic (game keys placed on the controller by the core)</td></tr><tr><td><strong>Save states</strong></td><td>libretro: zesarpcw</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator to choose?

Only one emulator is available: the **libretro: zesarpcw** core (ZEsarPCW, based on the ZEsarUX emulator). It emulates the PCW 8256 and the PCW 8512, with a virtual keyboard, game keys already placed on the controller, save states, rewind and multi-disk games.

It has no netplay, no RetroAchievements and no run-ahead.

## BIOS

No BIOS is needed: the core boots the disks with its own startup program, without any Amstrad ROM or system disk.

By default, RetroBat emulates a **PCW 8512** (512 KB). The **EMULATION > MODEL TO EMULATE** option selects the **PCW 8256** (256 KB).

## Which game format?

<table><thead><tr><th width="214">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.dsk</strong></td><td>Floppy disk image. Most games start on their own.</td></tr><tr><td><strong>.m3u</strong></td><td>Game on several disks (see Guides).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Archive containing a <code>.dsk</code>, extracted at launch.</td></tr></tbody></table>

Some programs do not start on their own: they are CP/M programs. For those the core knows, the **EMULATION > CP/M AUTO-LAUNCH** option (on by default) starts CP/M then runs the program, as you would by hand on the real machine.

## Controls

### Controller

RetroBat automatically configures the controller. The PCW has no joystick: games are played with the keyboard. So the core places the keys each game needs on the controller. It recognizes about 140 games from their disk (or from their name in the MAME list, for example `batman.dsk`).

For a game it does not know, the core uses this layout:

<table><thead><tr><th width="259">RetroBat controller</th><th>PCW</th></tr></thead><tbody><tr><td>D-pad</td><td>Arrow keys</td></tr><tr><td>SOUTH</td><td>SPACE</td></tr><tr><td>EAST</td><td>RETURN</td></tr><tr><td>START</td><td>RETURN</td></tr><tr><td>R3</td><td>EXIT (back to the title screen)</td></tr><tr><td>L3</td><td>Virtual keyboard</td></tr></tbody></table>

Only one controller is used.

### Virtual keyboard

**L3** shows or hides the virtual keyboard. The selected button is reserved for the virtual keyboard: it no longer sends anything to the game.

<table><thead><tr><th width="279">RetroBat controller</th><th>Virtual keyboard</th></tr></thead><tbody><tr><td>D-pad</td><td>Move</td></tr><tr><td>L1 / R1</td><td>Move by three keys</td></tr><tr><td>EAST</td><td>Press the selected key</td></tr><tr><td>WEST</td><td>DEL (backspace)</td></tr><tr><td>NORTH</td><td>RETURN</td></tr></tbody></table>

The **CONTROLS > VIRTUAL KEYBOARD BUTTON** option selects another button. Avoid **SELECT**: it is the RetroBat HOTKEY button.

### Keyboard

A keyboard plugged into the PC works as the PCW keyboard. Turn on **CONTROLS > KEYBOARD FOCUS** so that keys do not trigger the RetroArch hotkeys (otherwise F1 opens the RetroArch menu). The **Scroll Lock** key turns this mode on or off in game.

<table><thead><tr><th width="276.5">PC keyboard</th><th>PCW</th></tr></thead><tbody><tr><td>Esc</td><td>STOP</td></tr><tr><td>Right Ctrl</td><td>EXIT</td></tr><tr><td>Left Ctrl</td><td>EXTRA</td></tr><tr><td>Left Alt</td><td>ALT</td></tr><tr><td>Right Alt</td><td>PTR</td></tr><tr><td>F1, F3, F5, F7</td><td>f1/f2, f3/f4, f5/f6, f7/f8</td></tr><tr><td>Backspace / Delete</td><td>DEL (left / right)</td></tr></tbody></table>

The CUT, COPY, PASTE and CAN keys have no PC key: use the virtual keyboard, or assign them in the RetroArch menu (core options) with **CONTROLS > PHYSICAL KEYBOARD MAPPING** set to **CUSTOM**.

### Hotkeys

The core uses the RetroArch hotkeys. For more details, see the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="252.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Save states</td><td><code>saves\pcw\libretro.zesarpcw</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

The core never writes to your `.dsk` files.

## Guides

### Multi-disk games

Create an `.m3u` file listing the game's disks, one per line, in order:

```
My game (Disk 1).dsk
My game (Disk 2).dsk
```

Keep the `.dsk` files next to the `.m3u` (or in a subfolder, writing the path in the `.m3u`). In game, change disks from the RetroArch menu: **Disc Control** (eject, select the disk, insert).

### Other useful options

| Option                                           | Effect                                                                                                                                                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **VIDEO > COLOR MODE**                           | Monochrome (720 × 256, default), 4 colors or 16 colors, for programs that support color. To keep the selected mode, turn off **VIDEO > VIDEO MODE SWITCHING**, which lets the program change the mode. |
| **VIDEO > CGA PALETTE**                          | Colors of the 4 colors mode.                                                                                                                                                                           |
| **VIDEO > CROP TO GAME AREA**                    | Removes the blank border around the game. **SMART** keeps the full picture when the game uses it.                                                                                                      |
| **VISUAL RENDERING > MONITOR TYPE**              | Color of the monochrome screen: green (default), white or amber.                                                                                                                                       |
| **AUDIO > AY SOUND CHIP**                        | dk'tronics sound add-on, used by many games for music. On by default.                                                                                                                                  |
| **AUDIO > INTERNAL BEEPER**                      | PCW beeper. On by default.                                                                                                                                                                             |
| **AUDIO > FLOPPY DRIVE SOUNDS**                  | Drive noises while loading.                                                                                                                                                                            |
| **AUDIO > SAMPLE RATE**                          | 15,600 Hz (original rate, default) or 48,000 Hz.                                                                                                                                                       |
| **CONTROLS > VIRTUAL KEYBOARD LAYOUT**           | Key labels: UK (default) or US.                                                                                                                                                                        |
| **CONTROLS > VIRTUAL KEYBOARD OVERLAY**          | Solid panel, solid keys only or transparent.                                                                                                                                                           |
| **CONTROLS > VIRTUAL KEYBOARD MINIMUM KEY HOLD** | How long a key stays pressed after a short tap (60 ms by default). Raise it if a game misses keys.                                                                                                     |

## Known issues

<table><thead><tr><th width="322.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>A game saved in game is lost at the next launch</td><td>The core does not write to the disks: saves made in the game are only kept in save states. Make a save state before quitting.</td></tr><tr><td>A save state does not load</td><td>It was made with the other PCW model. Set the same model back in <strong>MODEL TO EMULATE</strong>.</td></tr><tr><td>A CP/M program does not start</td><td>Check that <strong>CP/M AUTO-LAUNCH</strong> is on. Auto-launch only works for programs the core knows.</td></tr><tr><td>The controller does nothing in a game</td><td>The game is not recognized and the default layout does not suit it: play with the keyboard (with <strong>KEYBOARD FOCUS</strong>) or the virtual keyboard (L3).</td></tr><tr><td>The selected color mode goes back to monochrome</td><td>The program changes the mode itself: turn off <strong>VIDEO > VIDEO MODE SWITCHING</strong>.</td></tr></tbody></table>
