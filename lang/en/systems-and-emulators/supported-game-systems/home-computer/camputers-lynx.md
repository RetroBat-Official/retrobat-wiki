---
description: Camputers
---

# Camputers Lynx

<div align="left"><figure><img src="../../../.gitbook/assets/image (898).png" alt="" width="361"><figcaption></figcaption></figure></div>

## Overview

The **Lynx** (Camputers, 1983) is a British home computer built around a 4 MHz Z80 processor. It came out in 48 KB, 96 KB then 128 KB versions, with a high-resolution display for its time. About 30,000 units were sold before Camputers went bankrupt in 1984. Not to be confused with Atari's Lynx handheld.

{% embed url="https://en.wikipedia.org/wiki/Camputers_Lynx" %}

## At a glance

<table><thead><tr><th width="235.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\camplynx</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .tap .zip .squashfs</td></tr><tr><td><strong>Default emulator</strong></td><td>jynx</td></tr><tr><td><strong>BIOS</strong></td><td>Jynx: 6 <code>.rom</code> files in <code>emulators\jynx</code>; MAME: <code>lynx48k.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>No (keyboard)</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys; not with Jynx</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

| Emulator           | For whom?              | Strengths                                                                          | Limitations                                                           |
| ------------------ | ---------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **jynx** (default) | Everyone               | Emulator dedicated to the Lynx. Loads `.tap` cassettes and starts them on its own. | Lynx 48K and 96K only. No save states.                                |
| **libretro: mame** | Lynx 128K, save states | Lynx 48K, 96K and 128K, floppies. Save states, netplay.                            | Games from the MAME lists (otherwise, turn on **USE FULL ROM PATH**). |
| **mame64** (MAME)  | MAME users             | Same as libretro: mame, with standalone MAME.                                      | Save states with hotkeys.                                             |

**When in doubt, keep Jynx.**

## BIOS

| File                                           | Folder           | Content                                                | Used by            |
| ---------------------------------------------- | ---------------- | ------------------------------------------------------ | ------------------ |
| `lynx48-1.rom`, `lynx48-2.rom`                 | `emulators\jynx` | Lynx 48K ROMs                                          | Jynx (required)    |
| `lynx96-1.rom`, `lynx96-2.rom`, `lynx96-3.rom` | `emulators\jynx` | Lynx 96K ROMs                                          | Jynx (required)    |
| `lynx96-3-scorpion.rom`                        | `emulators\jynx` | Lynx 96K Scorpion ROM                                  | Jynx (required)    |
| `lynx48k.zip`                                  | `bios`           | Lynx 48K ROMs                                          | MAME               |
| `lynx96k.zip`, `lynx128k.zip`                  | `bios`           | Lynx 96K and 128K ROMs                                 | MAME, these models |
| `camplynx_cass.xml`, `camplynx_flop.xml`       | `bios\mame\hash` | MAME cassette and floppy lists (shipped with RetroBat) | MAME               |

Jynx reads its six `.rom` files at startup, whatever the chosen model: if one is missing, it does not start. If you do not have `lynx96-3-scorpion.rom`, a renamed copy of `lynx96-3.rom` is enough (only the Scorpion model uses it).

## Which game format?

<table><thead><tr><th width="145.75">Format</th><th width="153.5">Emulator</th><th>Description</th></tr></thead><tbody><tr><td><strong>.tap</strong></td><td>Every emulator</td><td>Cassette.</td></tr><tr><td><strong>.zip</strong>, <strong>.squashfs</strong></td><td>Jynx</td><td>Compressed cassette, uncompressed at launch.</td></tr><tr><td><strong>.zip</strong></td><td>MAME</td><td>Romset from a MAME software list (<code>camplynx_cass</code>, <code>camplynx_flop</code>), with the exact list name.</td></tr></tbody></table>

With MAME, RetroBat sends the game **name**, without its path: MAME looks for it in its lists. A game that is not in the lists does not start, unless **EMULATION > USE FULL ROM PATH** is on.

## Controls

RetroBat does not set up a controller for the Lynx: it has no joystick, games are played with the PC **keyboard**.

* **Jynx**: the PC keyboard acts as the Lynx keyboard. **HOTKEY + START** quits the emulator.
* **libretro: mame**: turn on **CONTROLS > KEYBOARD FOCUS** so that every key goes to the Lynx, without triggering RetroArch hotkeys. The **Scroll Lock** key toggles this mode in game.
* **mame64**: MAME keys (TAB, Esc, P…) stay active on top of the emulated keyboard. The **Scroll Lock** key gives the whole keyboard to the Lynx.

To put keyboard keys on the controller, see the [**Keyboard / PadToKey**](../../../controllers/pad2key.md) page.

### Hotkeys

Jynx and MAME use the common RetroBat hotkeys. The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="270.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Jynx: settings</td><td><code>emulators\jynx\settings.txt</code></td></tr><tr><td>libretro: mame: save states</td><td><code>saves\camplynx\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr><tr><td>MAME: key configuration</td><td><code>saves\mame\cfg</code></td></tr></tbody></table>

## Guides

### Choosing the model

<table><thead><tr><th width="124.5">Emulator</th><th>Option</th><th>Choices</th></tr></thead><tbody><tr><td>Jynx</td><td><strong>EMULATION > MODEL TO EMULATE</strong></td><td>Lynx 48K (default), Lynx 96K, Lynx 96K with Scorpion ROM</td></tr><tr><td>MAME</td><td><strong>EMULATION > MODEL TO EMULATE</strong></td><td>Lynx 48K (default), Lynx 128K, Lynx 96K</td></tr></tbody></table>

A game made for the 96K does not always work on the 48K: change the model if it does not start.

### Starting games

* **Jynx** loads the cassette, types the load command and starts the game.
* **MAME** starts cassettes from the MAME lists with a boot script. If a game does not start, **EMULATION > TRY TO AUTOBOOT** offers another method: **FROM HASH FILE** (command read from the MAME list). An `.autorun` file next to the game, with the same name, can also give the keys to type: line 1, the keys (`\n` for Enter); line 2 (optional), the delay in seconds.

### Other useful options

<table><thead><tr><th width="97">Emulator</th><th width="286.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td>Jynx</td><td><strong>VISUAL RENDERING > COLOR SET</strong></td><td>Screen colours: normal, green screen, black and white TV, Level 9 games colours, green channel only.</td></tr><tr><td>Jynx</td><td><strong>VIDEO > DISABLE FULLSCREEN</strong></td><td>Runs Jynx in a window.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="329">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Jynx does not start ("ROM files are missing or damaged")</td><td>One of the six <code>.rom</code> files is missing from <code>emulators\jynx</code> (see <a href="camputers-lynx.md#bios"><strong>BIOS</strong></a>).</td></tr><tr><td>The game does not start with MAME</td><td>The file name matches no game in the MAME lists: turn on <strong>USE FULL ROM PATH</strong>, or pick Jynx.</td></tr><tr><td>The game crashes while loading</td><td>It needs another model: change <strong>MODEL TO EMULATE</strong> (96K).</td></tr><tr><td>Keys trigger RetroArch hotkeys</td><td>Turn on <strong>KEYBOARD FOCUS</strong>, or press <strong>Scroll Lock</strong>.</td></tr></tbody></table>
