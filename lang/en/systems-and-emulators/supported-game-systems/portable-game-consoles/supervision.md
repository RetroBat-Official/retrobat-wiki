---
description: Watara
---

# Supervision

<div align="left"><figure><img src="../../../.gitbook/assets/image (883).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Supervision** (Watara, 1992) is a handheld made in Hong Kong, sold cheaper than the Game Boy. Its 160 × 160 monochrome LCD screen shows 4 shades of grey. An accessory, the **TV-Link**, let you play on a TV set, in colour. About sixty games were released.

{% embed url="https://en.wikipedia.org/wiki/Watara_Supervision" %}

## At a glance

<table><thead><tr><th width="239"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\supervision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.sv .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: potator</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>Yes</td></tr><tr><td><strong>RetroAchievements</strong></td><td>Yes</td></tr><tr><td><strong>Netplay</strong></td><td>Yes</td></tr></tbody></table>

## Which emulator should I use?

A single emulator: the **libretro: potator** core (Potator). It reads every game and handles save states, netplay and RetroAchievements.

## BIOS

No BIOS is needed.

## Which game format?

Games are `.sv` files, which can be compressed as `.zip` or `.7z`.

## Controls

RetroBat sets up the controller automatically.

<table><thead><tr><th width="237.75">RetroBat controller</th><th>Supervision</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Hotkeys

The core uses the standard RetroArch hotkeys (see the [**Hotkeys**](../../../navigation/hotkeys.md) page).

## Folders

<table><thead><tr><th width="206.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\supervision</code></td></tr><tr><td>Save states</td><td><code>saves\supervision\libretro.potator</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code></td></tr></tbody></table>

## Guides

### Display

The Supervision screen has ghosting, and many games flicker without this effect. Two options help:

<table><thead><tr><th width="310.25">Option</th><th>Effect</th></tr></thead><tbody><tr><td><strong>VISUAL RENDERING > LCD GHOSTING EFFECT</strong></td><td>Blends the last frames (1 to 8) to reproduce ghosting and reduce flickering.</td></tr><tr><td><strong>VISUAL RENDERING > COLOR PALETTE</strong></td><td>Screen colours: greyscale (default), Potator palettes, Game Boy colours…</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="202.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Sprites flicker</td><td>Turn on <strong>LCD GHOSTING EFFECT</strong> (2 or 3 frames are usually enough).</td></tr></tbody></table>
