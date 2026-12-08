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

<table><thead><tr><th width="292.75">RetroBat controller</th><th>Arcadia 2001</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>Directional disc</td></tr><tr><td>SOUTH</td><td>1</td></tr><tr><td>EAST</td><td>2</td></tr><tr><td>WEST</td><td>3</td></tr><tr><td>NORTH</td><td>4</td></tr><tr><td>R1</td><td>5</td></tr><tr><td>L1</td><td>6</td></tr><tr><td>R2</td><td>7</td></tr><tr><td>L2</td><td>8</td></tr><tr><td>START</td><td>0</td></tr><tr><td>SELECT</td><td>9</td></tr></tbody></table>

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="290.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>amiarcadia core: save states</td><td><code>saves\arcadia\libretro.amiarcadia</code></td></tr></tbody></table>

## Guides

### Other useful options

<table><thead><tr><th width="286.5">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>EMULATION > REGION</strong></td><td>PAL (default) or NTSC. Switch to NTSC for American and Japanese games if they run too slow.</td></tr><tr><td><strong>VIDEO > SPRITE DEMULTIPLEX</strong></td><td>Reduces sprite flickering (enabled by default).</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="310.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Sprites flicker</td><td>Check that <strong>SPRITE DEMULTIPLEX</strong> is enabled (libretro: amiarcadia).</td></tr><tr><td>The game runs too slow or too fast</td><td>Change <strong>REGION</strong> (PAL or NTSC).</td></tr></tbody></table>
