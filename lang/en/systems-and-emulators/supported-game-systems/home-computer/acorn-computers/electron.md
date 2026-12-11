---
description: Acorn Computers
---

# Electron

<div align="left"><figure><img src="../../../../.gitbook/assets/image (899).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Electron** (Acorn Computers, 1983) is a simpler and cheaper version of the BBC Micro, designed for the home. It keeps its 6502 processor, its BASIC and many of its games, but has no joystick or floppy drive as standard: they are added with expansions (Plus 1, Plus 3). It had many games in the UK, including Elite, Repton or Citadel.

{% embed url="https://en.wikipedia.org/wiki/Acorn_Electron" %}

## At a glance

<table><thead><tr><th width="250.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\electron</code></td></tr><tr><td><strong>Extensions</strong></td><td>.zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>electron.zip</code>, <code>electron64.zip</code>, <code>electron_plus1.zip</code>, <code>electron_plus3.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>No (keyboard)</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?  | Strengths                                                        | Limitations               |
| ---------------------------- | ---------- | ---------------------------------------------------------------- | ------------------------- |
| **libretro: mame** (default) | Everyone   | Automatic start of cassettes and floppies. Save states, netplay. | —                         |
| **mame64** (MAME)            | MAME users | Standalone MAME, always up to date.                              | Save states with hotkeys. |

**When in doubt, keep libretro: mame.**

## BIOS

| File                                                          | Folder           | Content                                                           | Used by                   |
| ------------------------------------------------------------- | ---------------- | ----------------------------------------------------------------- | ------------------------- |
| `electron.zip`                                                | `bios`           | Electron ROMs (system and BASIC)                                  | Every emulator (required) |
| `electron64.zip`                                              | `bios`           | ROMs of the Electron with 64 KB memory expansion (default model)  | Every emulator (required) |
| `electron_plus3.zip`                                          | `bios`           | Plus 3 expansion ROMs (floppy drive)                              | Every emulator (required) |
| `electron_plus1.zip`                                          | `bios`           | Plus 1 expansion ROMs (cartridges, joysticks)                     | Every emulator (required) |
| `electron_cass.xml`, `electron_cart.xml`, `electron_flop.xml` | `bios\mame\hash` | MAME cassette, cartridge and floppy lists (shipped with RetroBat) | Every emulator            |

## Which game format?

The system only accepts `.zip` or `.7z` files. RetroBat looks at the file they hold to pick the drive:

<table><thead><tr><th width="290.25">Archive content</th><th>Drive</th></tr></thead><tbody><tr><td><strong>.uef</strong>, <strong>.csw</strong>, <strong>.wav</strong></td><td>Cassette</td></tr><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>Cartridge</td></tr><tr><td>Floppy image (<strong>.ssd</strong>, <strong>.adf</strong>…)</td><td>Floppy (Plus 3 expansion)</td></tr></tbody></table>

Romsets from the MAME software lists (`electron_cass`, `electron_cart`, `electron_flop`) work too. For a badly recognised file, **EMULATION > FORCE MEDIA TYPE** sets cassette, floppy or cartridge.

## Controls

RetroBat does not set up a controller for the Electron: games are played with the PC **keyboard**.

* **libretro: mame**: turn on **CONTROLS > KEYBOARD FOCUS** so that every key goes to the Electron, without triggering RetroArch hotkeys. The **Scroll Lock** key toggles this mode in game.
* **mame64**: MAME keys (TAB, Esc, P…) stay active on top of the emulated keyboard. The **Scroll Lock** key gives the whole keyboard to the Electron.

To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../../controllers/pad2key.md) page.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="277.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro: mame: save states</td><td><code>saves\electron\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr><tr><td>MAME: key configuration</td><td><code>saves\mame\cfg</code></td></tr></tbody></table>

## Guides

### Starting games

By default, a script types the load command: cassettes and floppies start on their own. If a game does not start, **EMULATION > TRY TO AUTOBOOT** offers another method: **FROM HASH FILE** (command read from the MAME list).

For a given game, an `.autorun` file next to the game, with the same name, gives the keys to type: line 1, the keys (`\n` for Enter); line 2 (optional), the delay in seconds.

### Choosing the model

**EMULATION > MODEL TO EMULATE**: **ELECTRON 64** (with 64 KB memory expansion, default) or **ELECTRON** (original model).

## Known issues

<table><thead><tr><th width="315.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>A <code>.uef</code> or <code>.ssd</code> file does not show</td><td>The system only accepts archives: compress it as <code>.zip</code>.</td></tr><tr><td>The file is loaded in the wrong drive</td><td>Set <strong>FORCE MEDIA TYPE</strong>.</td></tr><tr><td>Keys trigger RetroArch hotkeys</td><td>Turn on <strong>KEYBOARD FOCUS</strong>, or press <strong>Scroll Lock</strong>.</td></tr></tbody></table>
