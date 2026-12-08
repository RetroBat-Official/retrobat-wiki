---
description: Bally Manufacturing
---

# Bally Astrocade

<div align="left"><figure><img src="../../../.gitbook/assets/image (858).png" alt="" width="427"><figcaption></figcaption></figure></div>

## Overview

The **Bally Astrocade** (Bally, 1978), first named Bally Professional Arcade, reuses the hardware of Midway arcade machines. It has four built-in programs (Gunfight, Checkmate, Scribbling and a calculator) and a 24-key keypad. Its pistol-grip controller combines a joystick, a trigger and a knob. The Bally BASIC cartridge also allows programming.

{% embed url="https://en.wikipedia.org/wiki/Bally_Astrocade" %}

## At a glance

<table><thead><tr><th width="249"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\astrocade</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>astrocde.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic (joystick and trigger); keypad and knob on the keyboard</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="144">Emulator</th><th width="132.75">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>RetroArch menu, save states, netplay.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="137.75">File</th><th width="151">Folder</th><th>Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>astrocde.zip</code></td><td><code>bios</code></td><td><code>astro.bin</code></td><td>Every emulator (required)</td></tr><tr><td><code>astrocde.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="110.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>astrocde</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controller joystick and trigger. The console keypad and the knob are on the keyboard.

<table><thead><tr><th width="227.75">Console controller</th><th>Control</th></tr></thead><tbody><tr><td>Joystick</td><td>D-pad</td></tr><tr><td>Trigger</td><td>MAME button 1 (SOUTH with libretro: mame)</td></tr><tr><td>Knob</td><td>Z / X keys</td></tr><tr><td>24-key keypad</td><td>Keyboard (digits 0 to 9 for menu choices)</td></tr></tbody></table>

At start, the console shows a menu: choose the game or the number of players with the keyboard digits.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="252.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>mame core: save states</td><td><code>saves\astrocade\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Guides

### Multiplayer

The **CONTROLS > PLUG ADDITIONAL CONTROLLERS** option plugs controllers in ports 2, 3 and 4.

## Known issues

<table><thead><tr><th width="267.75">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>astrocde.zip</code> is missing in <code>bios</code>, or it does not match the MAME version.</td></tr><tr><td>The game stays on a menu</td><td>Choose an entry with the keyboard digits.</td></tr></tbody></table>
