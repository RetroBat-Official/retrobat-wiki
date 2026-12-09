---
description: Emerson Radio
---

# Arcadia 2001

<div align="left"><figure><img src="../../../.gitbook/assets/image (857).png" alt="" width="300"><figcaption></figcaption></figure></div>

## Overview

The **Arcadia 2001** (Emerson, 1982) is a cartridge console built around the Signetics 2650 CPU. It had more than thirty variants under other brands (Bandai Arcadia in Japan, Hanimex, Leonardo…), compatible with each other. Its controllers combine a directional disc, two side buttons and a 12-key keypad, in which each game's overlay is inserted.

{% embed url="https://en.wikipedia.org/wiki/Arcadia_2001" %}

## At a glance

<table><thead><tr><th width="289"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\arcadia</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: amiarcadia</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: amiarcadia</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: amiarcadia</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="146.5">Emulator</th><th width="138">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: amiarcadia</strong> (default)</td><td>Everyone</td><td>Save states, RetroAchievements, reduced flickering.</td><td>—</td></tr><tr><td><strong>libretro: mame</strong></td><td>MAME users</td><td>Every variant of the console.</td><td>No save states.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME.</td><td>No save states.</td></tr></tbody></table>

**When in doubt, keep libretro: amiarcadia.**

## BIOS

No BIOS is needed. With MAME, the `arcadia.xml` cartridge list can be put in `bios\mame\hash`.

## Which game format?

<table><thead><tr><th width="204">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically. With libretro: amiarcadia:

| RetroBat controller | Arcadia 2001                      |
| ------------------- | --------------------------------- |
| D-pad, left stick   | Directional disc                  |
| Right stick         | Keypad keys 1 to 9 (8 directions) |
| SOUTH               | Key 1                             |
| EAST                | Key 2 (fire)                      |
| WEST                | Key 4                             |
| NORTH               | Key 5                             |
| R1                  | Key 0                             |
| R2                  | Enter key                         |
| L3                  | Clear key                         |
| R3                  | Key 6                             |
| START               | START (console)                   |
| SELECT              | Console button A                  |
| L1                  | Console button B                  |
| L2                  | RESET (console)                   |

The console buttons are on player 1's controller. On the keyboard: `0` to `9`, `[` for Clear, `]` for Enter.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="290.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>amiarcadia core: save states</td><td><code>saves\arcadia\libretro.amiarcadia</code></td></tr></tbody></table>

## Guides

### Other useful options

<table><thead><tr><th width="286.5">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>EMULATION > REGION</strong></td><td>PAL (default) or NTSC. Switch to NTSC for American and Japanese games if they run too slow.</td></tr><tr><td><strong>VIDEO > SPRITE DEMULTIPLEX</strong></td><td>Reduces sprite flickering (enabled by default).</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="310.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Sprites flicker</td><td>Check that <strong>SPRITE DEMULTIPLEX</strong> is enabled (libretro: amiarcadia).</td></tr><tr><td>The game runs too slow or too fast</td><td>Change <strong>REGION</strong> (PAL or NTSC).</td></tr></tbody></table>
