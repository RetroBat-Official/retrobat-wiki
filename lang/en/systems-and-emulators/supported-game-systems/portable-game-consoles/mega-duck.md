---
description: Cougar Boy
---

# Mega Duck

<div align="left"><figure><img src="../../../.gitbook/assets/image (881).png" alt="" width="212"><figcaption></figcaption></figure></div>

## Overview

The **Mega Duck** (Welback Holdings, 1993) is a handheld made in Hong Kong. In France, it was sold as the **Cougar Boy**. Its hardware is very close to the Game Boy (same processor, monochrome screen of the same size), but its cartridges are not compatible. About twenty games were released.

{% embed url="https://en.wikipedia.org/wiki/Mega_Duck" %}

## At a glance

<table><thead><tr><th width="227.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\megaduck</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: sameduck</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: sameduck, libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: sameduck</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="144">Emulator</th><th width="131.5">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: sameduck</strong> (default)</td><td>Everyone</td><td>SameBoy version adapted to the Mega Duck, very accurate. RetroAchievements, save states.</td><td>No netplay.</td></tr><tr><td><strong>libretro: mame</strong></td><td>Netplay</td><td>Save states, netplay.</td><td>No RetroAchievements.</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Save states with hotkeys. No RetroAchievements.</td></tr></tbody></table>

**When in doubt, keep libretro: sameduck.**

## BIOS

No BIOS is needed. MAME uses the `megaduck.xml` cartridge list (`bios\mame\hash` folder), shipped with RetroBat.

## Which game format?

<table><thead><tr><th width="144">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>megaduck</code> software list (MAME only).</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically. Buttons are placed as on the Game Boy.

<table><thead><tr><th width="229">RetroBat controller</th><th>Mega Duck</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>D-pad</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

### Rumble

With **libretro: sameduck**, the controller rumbles by default along with the game sounds (explosions, impacts). **CONTROLS > DISABLE RUMBLE** turns it off.

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="290.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>libretro: sameduck: save states</td><td><code>saves\megaduck\libretro.sameduck</code></td></tr><tr><td>libretro: mame: save states</td><td><code>saves\megaduck\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="255.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>No RetroAchievements</td><td>They only work with <strong>libretro: sameduck</strong>.</td></tr><tr><td>The controller rumbles for no reason</td><td>Rumble is simulated from the sound: turn on <strong>DISABLE RUMBLE</strong>.</td></tr></tbody></table>
