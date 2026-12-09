---
description: Epoch Co.
---

# Game Pocket Computer

<div align="left"><figure><img src="../../../.gitbook/assets/image (877).png" alt=""><figcaption></figcaption></figure></div>

## Overview

The **Game Pocket Computer** (Epoch, 1984) is one of the first cartridge handhelds with a dot-matrix LCD screen (75 × 64 pixels). Released only in Japan, it received only a handful of games. It has a D-pad, four buttons (two on the left, two on the right), Start and Select.

{% embed url="https://en.wikipedia.org/wiki/Epoch_Game_Pocket_Computer" %}

## At a glance

<table><thead><tr><th width="230.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\gamepock</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>gamepock.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="140.25">Emulator</th><th width="125">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>Save states, netplay.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="131.5">File</th><th width="149.25">Folder</th><th width="344.25">Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>gamepock.zip</code></td><td><code>bios</code></td><td><code>egpcboot.bin</code> (a0dd595eafb407a6a4b4ed800005a394)</td><td>Every emulator (required)</td></tr><tr><td><code>gamepock.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="119">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>gamepock</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically.

<table><thead><tr><th width="195.25">RetroBat controller</th><th>Game Pocket Computer</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>Top-left button</td></tr><tr><td>EAST</td><td>Top-right button</td></tr><tr><td>WEST</td><td>Bottom-left button</td></tr><tr><td>NORTH</td><td>Bottom-right button</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="292.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>mame core: save states</td><td><code>saves\gamepock\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="240.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>gamepock.zip</code> is missing from <code>bios</code>, or it does not match the MAME version.</td></tr></tbody></table>
