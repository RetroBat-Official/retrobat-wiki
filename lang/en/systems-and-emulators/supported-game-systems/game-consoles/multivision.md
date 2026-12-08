---
description: Othello
---

# Othello Multivision

<div align="left"><figure><img src="../../../.gitbook/assets/image (864).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Othello Multivision** (Tsukuda Original, 1983) is a licensed clone of the Sega SG-1000, released in Japan. It reads SG-1000 cartridges and a few cartridges released under its own brand. Player 1's controller is built into the console, a second controller plugs in next to it.

{% embed url="https://segaretro.org/Othello_Multivision" %}

## At a glance

<table><thead><tr><th width="216.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\multivision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.sms .gg .sg .bin .rom .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: gearsystem</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>libretro: gearsystem</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: gearsystem (SG-1000 games)</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: gearsystem</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="141">Emulator</th><th width="107.75">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: gearsystem</strong> (default)</td><td>Everyone</td><td>Accurate, RetroAchievements, netplay.</td><td>—</td></tr></tbody></table>

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="229">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.sg</strong></td><td>SG-1000 or Othello Multivision cartridge image. Preferred extension.</td></tr><tr><td><strong>.bin</strong>, <strong>.rom</strong>, <strong>.sms</strong>, <strong>.gg</strong></td><td>Same content under another extension.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>One compressed game (one game per archive).</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically. The controller has two buttons, **1** and **2**. The console **PAUSE** button is on START.

<table><thead><tr><th width="199">RetroBat controller</th><th>Othello Multivision</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>1</td></tr><tr><td>EAST</td><td>2</td></tr><tr><td>START</td><td>PAUSE (console button)</td></tr></tbody></table>

<div align="left"><figure><img src="../../../.gitbook/assets/image (865).png" alt="" width="338"><figcaption></figcaption></figure></div>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="181.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Game saves</td><td><code>saves\multivision</code></td></tr><tr><td>Save states</td><td><code>saves\multivision\libretro.gearsystem</code></td></tr></tbody></table>

## Guides

### Game extensions

gearsystem recognizes SG-1000 games by their `.sg` extension. A game saved as `.sms` or `.gg` may be started as a Master System or Game Gear game:

* rename it to `.sg`;
* or enable **EMULATION > FORCE SYSTEM**: the game runs as on an SG-1000 / Multivision, whatever its extension.

### Other useful options

<table><thead><tr><th width="281.5">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>NO SPRITE LIMIT</strong></td><td>Removes flickering when many objects are on screen.</td></tr><tr><td><strong>EMULATION > REFRESH RATE</strong></td><td>NTSC (60 Hz) or PAL (50 Hz).</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="309">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>A game looks wrong or does not start</td><td>See <a href="multivision.md#game-extensions"><strong>Game extensions</strong></a>.</td></tr></tbody></table>
