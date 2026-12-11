---
description: Acorn Computers
---

# Archimedes

<div align="left"><figure><img src="../../../../.gitbook/assets/image (895).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Archimedes** (Acorn Computers, 1987) is the successor of the BBC Micro. It is the first home computer built around an **ARM** processor, designed by Acorn itself: this processor family now powers most phones. It boots Arthur, then **RISC OS**, a windowed system driven by the mouse. Very fast for its time, it sold mainly in the UK, especially in schools, and had games such as Zarch, Lemmings or Chocks Away. The range was extended until the mid-1990s (A3000, A5000, A3010, A4000…).

{% embed url="https://en.wikipedia.org/wiki/Acorn_Archimedes" %}

## At a glance

<table><thead><tr><th width="220.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\archimedes</code></td></tr><tr><td><strong>Extensions</strong></td><td>.adf .apd .jfd .ads .adm .adl .ssd .bbc .dsd .st .msa .mfi .dfi .hfe .mfm .td0 .imd .d77 .d88 .1dd .cqm .cqi .dsk .ima .img .ufi .360 .ipf .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>aa310.zip</code>, <code>archimedes_keyboard.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>No (keyboard and mouse)</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?  | Strengths                           | Limitations     |
| ---------------------------- | ---------- | ----------------------------------- | --------------- |
| **libretro: mame** (default) | Everyone   | Every Archimedes model.             | No save states. |
| **mame64** (MAME)            | MAME users | Standalone MAME, always up to date. | No save states. |

**When in doubt, keep libretro: mame.**

MAME still flags the Archimedes as "not working": its emulation is incomplete, and some games do not work or have glitches.

## BIOS

| File                      | Folder           | Content                                                                                              | Used by                   |
| ------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------- | ------------------------- |
| `aa310.zip`               | `bios`           | Arthur and RISC OS ROMs of the Archimedes 310 and its variants (including the A440/1, default model) | Every emulator (required) |
| `archimedes_keyboard.zip` | `bios`           | Keyboard microcontroller                                                                             | Every emulator (required) |
| `aa5000.zip`              | `bios`           | A5000 ROMs                                                                                           | A5000 model               |
| `aa3010.zip`              | `bios`           | A3010, A3020 and A4000 ROMs                                                                          | These models              |
| `archimedes.xml`          | `bios\mame\hash` | MAME floppy list (shipped with RetroBat)                                                             | Every emulator            |

## Which game format?

Games are floppy disk images, mostly `.adf` (Acorn format). The other formats (`.apd`, `.jfd`, `.hfe`…) come from copy tools. They can be compressed as `.zip` or `.7z`.

## Controls

RetroBat does not set up a controller for the Archimedes: games are played with the PC **keyboard** and **mouse**.

* **libretro: mame**: turn on **CONTROLS > KEYBOARD FOCUS** so that every key goes to the Archimedes, without triggering RetroArch hotkeys. The **Scroll Lock** key toggles this mode in game.
* **mame64**: MAME keys (TAB, Esc, P…) stay active on top of the emulated keyboard. The **Scroll Lock** key gives the whole keyboard to the Archimedes.

To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../../controllers/pad2key.md) page.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="299">Content</th><th>Folder</th></tr></thead><tbody><tr><td>MAME: key configuration</td><td><code>saves\mame\cfg</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Choosing the model

**EMULATION > MODEL TO EMULATE** chooses the emulated Archimedes. Default: **Archimedes 440/1** (RISC OS 2). The A5000, A3010, A3020 and A4000 boot RISC OS 3 and need their own BIOS (see [**BIOS**](archimedes.md#bios)).

### Starting a game

Most games start on their own from the floppy. Otherwise, from the RISC OS desktop, click the floppy drive icon (bottom left), then double-click the game application (its name starts with "!").

## Known issues

<table><thead><tr><th width="301.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game crashes or displays badly</td><td>MAME emulation is incomplete: try another model in <strong>MODEL TO EMULATE</strong>, for example a RISC OS 3 model for a later game.</td></tr><tr><td>Keys trigger RetroArch hotkeys</td><td>Turn on <strong>KEYBOARD FOCUS</strong>, or press <strong>Scroll Lock</strong>.</td></tr></tbody></table>
