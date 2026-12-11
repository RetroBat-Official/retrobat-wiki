---
description: Acorn Computers
---

# ATOM

<div align="left"><figure><img src="../../../../.gitbook/assets/image (896).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Atom** (Acorn Computers, 1980) is Acorn's first home computer, sold as a kit or assembled. It is built around a 1 MHz 6502 processor, with 2 KB of base memory (up to 12 KB), a built-in BASIC and a monochrome display. It is programmed from the keyboard and loads its programs from cassettes. Its successor, the BBC Micro, took up many of its ideas.

{% embed url="https://en.wikipedia.org/wiki/Acorn_Atom" %}

## At a glance

<table><thead><tr><th width="254"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\atom</code></td></tr><tr><td><strong>Extensions</strong></td><td>.wav .tap .csw .uef .mfi .dfi .hfe .mfm .td0 .imd .d77 .d88 .1dd .cqm .cqi .dsk .40t .atm .bin .rom .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>atom.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>No (keyboard)</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?  | Strengths                           | Limitations               |
| ---------------------------- | ---------- | ----------------------------------- | ------------------------- |
| **libretro: mame** (default) | Everyone   | Save states, netplay.               | —                         |
| **mame64** (MAME)            | MAME users | Standalone MAME, always up to date. | Save states with hotkeys. |

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="150.25">File</th><th width="153.25">Folder</th><th>Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>atom.zip</code></td><td><code>bios</code></td><td>BASIC and floating point ROMs</td><td>Every emulator (required)</td></tr><tr><td><code>atom_cass.xml</code>, <code>atom_flop.xml</code>, <code>atom_rom.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cassette, floppy and ROM lists (shipped with RetroBat)</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="297.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.uef</strong>, <strong>.csw</strong>, <strong>.tap</strong>, <strong>.wav</strong></td><td>Cassette.</td></tr><tr><td><strong>.40t</strong>, <strong>.dsk</strong> and other floppy images</td><td>Floppy (drive 1).</td></tr><tr><td><strong>.atm</strong></td><td>Program loaded straight into memory (quickload).</td></tr><tr><td><strong>.bin</strong>, <strong>.rom</strong></td><td>Expansion ROM.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>One of these files compressed, or romset from a MAME software list (<code>atom_cass</code>, <code>atom_flop</code>, <code>atom_rom</code>).</td></tr></tbody></table>

RetroBat picks the drive from the extension. For a badly recognised file, **EMULATION > FORCE MEDIA TYPE** sets cassette, floppy, cartridge or quickload.

## Controls

RetroBat does not set up a controller for the Atom: it has no joystick, games are played with the PC **keyboard**.

* **libretro: mame**: turn on **CONTROLS > KEYBOARD FOCUS** so that every key goes to the Atom, without triggering RetroArch hotkeys. The **Scroll Lock** key toggles this mode in game.
* **mame64**: MAME keys (TAB, Esc, P…) stay active on top of the emulated keyboard. The **Scroll Lock** key gives the whole keyboard to the Atom.

To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../../controllers/pad2key.md) page.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="260.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro: mame: save states</td><td><code>saves\atom\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr><tr><td>MAME: key configuration</td><td><code>saves\mame\cfg</code></td></tr></tbody></table>

## Guides

### Starting a game

By default, the Atom boots into its BASIC. With a floppy, RetroBat shows its content (`*DOS`, `*DIR`, `*CAT`): then type the start command, for example `*RUN"NAME"`. With a cassette, type `*RUN"NAME"` (or `*RUN""` for the first program).

For games from the MAME lists (romsets named exactly as in the list), turn on **EMULATION > TRY TO AUTOBOOT**: RetroBat reads the start command from the list and types it for you.

### .autorun file

To start a game on its own, create next to it a text file with the same name and the `.autorun` extension (for example `My game.autorun` for `My game.uef`):

* line 1: the keys to type, with `\n` for the Enter key;
* line 2 (optional): the delay before typing, in seconds (3 by default).

## Known issues

<table><thead><tr><th width="325.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game stays on the BASIC screen</td><td>This is normal: type the start command, or use <strong>TRY TO AUTOBOOT</strong> or an <code>.autorun</code> file.</td></tr><tr><td>The file is loaded in the wrong drive</td><td>Set <strong>FORCE MEDIA TYPE</strong>.</td></tr><tr><td>Keys trigger RetroArch hotkeys</td><td>Turn on <strong>KEYBOARD FOCUS</strong>, or press <strong>Scroll Lock</strong>.</td></tr></tbody></table>
