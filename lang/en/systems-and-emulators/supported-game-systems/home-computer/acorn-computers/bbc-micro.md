---
description: Acorn Computers
---

# BBC Micro

<div align="left"><figure><img src="../../../../.gitbook/assets/image (897).png" alt="" width="464"><figcaption></figcaption></figure></div>

## Overview

The **BBC Micro** (Acorn Computers, 1981) was designed for the computer literacy project of the BBC, the British public broadcaster. It is built around a 2 MHz 6502 processor, with 16 KB (Model A) or 32 KB (Model B) of memory. It equipped most UK schools. It has many games, including Elite, Repton, Chuckie Egg or Exile. Acorn extended it with the **Master 128** (1986) and the **Master Compact**.

{% embed url="https://en.wikipedia.org/wiki/BBC_Micro" %}

## At a glance

<table><thead><tr><th width="216.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\bbcmicro</code></td></tr><tr><td><strong>Extensions</strong></td><td>.ssd .dsd .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td>MAME: <code>bbcb.zip</code>, <code>bbc_acorn8271.zip</code>, <code>saa5050.zip</code>; libretro: b2: none</td></tr><tr><td><strong>Controller setup</strong></td><td>libretro: b2: automatic (joystick); MAME: no (keyboard, optional joystick)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?                | Strengths                                                                                                          | Limitations                                                                                 |
| ---------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| **libretro: mame** (default) | MAME romsets             | Cassettes and floppies from the MAME lists, automatic start. Model B, Master 128, Master 512, Master Compact.      | For a file outside the MAME lists, **USE FULL ROM PATH** must be turned on. No save states. |
| **libretro: b2**             | `.ssd` / `.dsd` floppies | Emulator dedicated to the BBC Micro, very accurate. Starts every floppy, without BIOS. Joystick on the controller. | Floppies only (no cassettes). No save states.                                               |
| **mame64** (MAME)            | MAME users               | Same as libretro: mame, with standalone MAME.                                                                      | No save states.                                                                             |

**When in doubt, keep libretro: mame for MAME romsets, and pick libretro: b2 for `.ssd` / `.dsd` floppies from other sources.**

## BIOS

libretro: b2 needs no BIOS. For MAME:

| File                                   | Folder              | Content                                                     | Used by                                |
| -------------------------------------- | ------------------- | ----------------------------------------------------------- | -------------------------------------- |
| `bbcb.zip`                             | `bios`              | Model B ROMs (system and BASIC)                             | MAME (required)                        |
| `bbc_acorn8271.zip`                    | `bios`              | Floppy controller ROMs                                      | MAME (required)                        |
| `saa5050.zip`                          | `bios`              | Teletext mode character generator                           | MAME (required)                        |
| `bbcm.zip`                             | `bios`              | Master 128 ROMs                                             | MAME, Master 128 and Master 512 models |
| `bbc_tube_80186.zip`                   | `bios`              | 80186 second processor ROMs                                 | MAME, Master 512 model                 |
| `bbcmc.zip`                            | `bios`              | Master Compact ROMs                                         | MAME, Master Compact model             |
| `bbc_bitstik1.zip`, `bbc_bitstik2.zip` | `bios`              | Bitstik joystick ROMs                                       | MAME, with these joysticks             |
| `bbc.zip`                              | `bios\mame\samples` | Cassette motor sounds                                       | MAME (optional)                        |
| `bbc_cass.xml`, `bbcb_flop.xml`…       | `bios\mame\hash`    | MAME cassette, floppy and ROM lists (shipped with RetroBat) | MAME                                   |

## Which game format?

<table><thead><tr><th width="123.25">Format</th><th width="155.75">Emulator</th><th>Description</th></tr></thead><tbody><tr><td><strong>.ssd</strong>, <strong>.dsd</strong></td><td>Every emulator</td><td>Single-sided (<code>.ssd</code>) or double-sided (<code>.dsd</code>) floppy.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>MAME</td><td>Romset from a MAME software list (cassette, floppy or ROM), with the exact list name.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>libretro: b2</td><td>Compressed floppy.</td></tr></tbody></table>

With MAME, RetroBat sends the game **name**, without its path: MAME looks for it in its lists. A game that is not in the lists (different name) does not start, unless **EMULATION > USE FULL ROM PATH** is on.

## Controls

### libretro: b2

RetroBat sets up the controller automatically: it acts as a BBC analogue joystick.

<table><thead><tr><th width="230.25">RetroBat controller</th><th>BBC Micro</th></tr></thead><tbody><tr><td>Left stick</td><td>Joystick (players 1 and 2)</td></tr><tr><td>EAST</td><td>Fire button</td></tr></tbody></table>

Games played with the keyboard use the PC **keyboard**. Turn on **CONTROLS > KEYBOARD FOCUS** so that every key goes to the BBC, without triggering RetroArch hotkeys (**Scroll Lock** key in game).

### MAME (libretro: mame and mame64)

By default, no joystick is plugged in: games are played with the PC **keyboard**. **CONTROLS > JOYSTICK TYPE** plugs in a joystick, driven by the controller:

<table><thead><tr><th width="309">Choice</th><th>Effect</th></tr></thead><tbody><tr><td><strong>Acorn Analogue Joysticks</strong></td><td>Two analogue joysticks: left stick, fire button on SOUTH.</td></tr><tr><td><strong>Acorn Bitstik</strong>, <strong>Robo Bitstik 2</strong></td><td>Drawing joysticks (need their BIOS).</td></tr><tr><td><strong>Voltmace Delta 3b Twin Joysticks</strong></td><td>Two Voltmace joysticks.</td></tr></tbody></table>

* **libretro: mame**: turn on **CONTROLS > KEYBOARD FOCUS** to give the whole keyboard to the BBC (**Scroll Lock** key in game).
* **mame64**: MAME keys (TAB, Esc, P…) stay active on top of the emulated keyboard. The **Scroll Lock** key gives the whole keyboard to the BBC.

To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../../controllers/pad2key.md) page.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="299">Content</th><th>Folder</th></tr></thead><tbody><tr><td>MAME: key configuration</td><td><code>saves\mame\cfg</code></td></tr><tr><td>MAME: cassette motor sounds</td><td><code>bios\mame\samples</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Starting games

* **libretro: b2** starts every floppy on its own.
* **MAME** starts cassettes and floppies on its own (a script types the load command, for example `*EXEC !BOOT` for a floppy). If a game does not start, **EMULATION > TRY TO AUTOBOOT** offers two other methods: **FROM HASH FILE** (command read from the MAME list) or **FROM ROM NAME BRACKETS** (the name of the program to run is written between brackets in the file name, for example `My game [ELITE].ssd`, with **USE FULL ROM PATH**).

For a given game, an `.autorun` file next to the game, with the same name, gives the keys to type: line 1, the keys (`\n` for Enter); line 2 (optional), the delay in seconds.

### Choosing the model

* **MAME**: **EMULATION > MODEL TO EMULATE**: Model B (default), Master 128, Master 512, Master Compact.
* **libretro: b2**: **EMULATION > MODEL TO EMULATE**: Model B with different floppy controllers (Acorn 1770 by default, Watford, Opus), B+, B+128, Master 128.

## Known issues

<table><thead><tr><th width="350.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start with MAME</td><td>The file name matches no game in the MAME lists: turn on <strong>USE FULL ROM PATH</strong>, or pick <strong>libretro: b2</strong> for a floppy.</td></tr><tr><td>A cassette does not load with libretro: b2</td><td>b2 only reads floppies: pick MAME.</td></tr><tr><td>The joystick does not respond with MAME</td><td>Plug one in with <strong>JOYSTICK TYPE</strong>.</td></tr><tr><td>Keys trigger RetroArch hotkeys</td><td>Turn on <strong>KEYBOARD FOCUS</strong>, or press <strong>Scroll Lock</strong>.</td></tr></tbody></table>
