---
description: Tiger Electronics
---

# Game.com

<div align="left"><figure><img src="../../../.gitbook/assets/image (876).png" alt="" width="450"><figcaption></figcaption></figure></div>

## Overview

The **Game.com** (Tiger Electronics, 1997) is a handheld with a monochrome touch screen and a stylus. It was the first handheld to offer Internet access (with a modem) and an organizer. About twenty games came out, including conversions of Resident Evil 2, Sonic Jam and Duke Nukem 3D.

{% embed url="https://en.wikipedia.org/wiki/Game.com" %}

## At a glance

<table><thead><tr><th width="242.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\gamecom</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z .tgc</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gamecom.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?  | Strengths                           | Limitations     |
| ---------------------------- | ---------- | ----------------------------------- | --------------- |
| **libretro: mame** (default) | Everyone   | Runs inside RetroArch.              | No save states. |
| **mame64** (MAME)            | MAME users | Standalone MAME, always up to date. | No save states. |

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="126.5">File</th><th width="153.75">Folder</th><th width="335.5">Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>gamecom.zip</code></td><td><code>bios</code></td><td><code>internal.bin</code> (f7bcefb6daf923c8e5ea2eb69f619efe), <code>external.bin</code> (813364d4863b1d7b7b8fd6a97a416bcf)</td><td>Every emulator (required)</td></tr><tr><td><code>gamecom.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="154">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong>, <strong>.tgc</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>gamecom</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically. The console has a D-pad, four buttons A, B, C and D, Menu and Pause buttons, and a touch screen.

<table><thead><tr><th width="271.5">RetroBat controller</th><th>Game.com</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad</td></tr><tr><td>WEST</td><td>A</td></tr><tr><td>NORTH</td><td>B</td></tr><tr><td>SOUTH</td><td>C</td></tr><tr><td>EAST</td><td>D</td></tr><tr><td>L1</td><td>Menu</td></tr><tr><td>R1</td><td>Pause</td></tr><tr><td>R2</td><td>Stylus press</td></tr></tbody></table>

On the keyboard (MAME): `S` for sound, `N` for reset.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Known issues

<table><thead><tr><th width="257.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>gamecom.zip</code> is missing from <code>bios</code>, or it does not match the MAME version.</td></tr></tbody></table>
