---
description: Bitcorp.
---

# Gamate

<div align="left"><figure><img src="../../../.gitbook/assets/image (875).png" alt="" width="473"><figcaption></figcaption></figure></div>

## Overview

The **Gamate** (Bit Corporation, 1990) is a Taiwanese handheld with a monochrome screen, released against the Game Boy. It was sold in Asia, Europe and North America until 1994, with several dozen cartridge games.

{% embed url="https://en.wikipedia.org/wiki/Gamate" %}

## At a glance

<table><thead><tr><th width="251.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\gamate</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gamate.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                     | For whom?  | Strengths                           | Limitations     |
| ---------------------------- | ---------- | ----------------------------------- | --------------- |
| **libretro: mame** (default) | Everyone   | Runs inside RetroArch.              | No save states. |
| **mame64** (MAME)            | MAME users | Standalone MAME, always up to date. | No save states. |

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="120.25">File</th><th width="153.25">Folder</th><th width="340.75">Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>gamate.zip</code></td><td><code>bios</code></td><td><code>gamate_bios_bit.bin</code> (b411167df6dd563111729296f4c547f6), <code>gamate_bios_umc.bin</code> (ef67993a94503c4b7798b5901c7dda52)</td><td>Every emulator (required)</td></tr><tr><td><code>gamate.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="125.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong></td><td>Compressed cartridge, or romset from the MAME <code>gamate</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically.

<table><thead><tr><th width="270.25">RetroBat controller</th><th>Gamate</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>START</td><td>Start / Pause</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Known issues

<table><thead><tr><th width="256.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>gamate.zip</code> is missing from <code>bios</code>, or it does not match the MAME version.</td></tr></tbody></table>
