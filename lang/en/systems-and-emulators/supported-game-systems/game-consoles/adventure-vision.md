---
description: Entex
---

# Adventure Vision

<div align="left"><figure><img src="../../../.gitbook/assets/image (855).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Adventure Vision** (Entex, 1982) is a tabletop console with a built-in screen. Its display is unique: a column of 40 red LEDs and a fast spinning mirror draw a 150 x 40 dot picture. It was sold for less than two years and only got four games: Defender, Super Cobra, Space Force and Turtles.

{% embed url="https://en.wikipedia.org/wiki/Entex_Adventure_Vision" %}

## At a glance

<table><thead><tr><th width="235.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\advision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>advision.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="150.25">Emulator</th><th width="143.25">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>RetroArch menu, save states, netplay.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="142.75">File</th><th width="153.75">Folder</th><th>Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>advision.zip</code></td><td><code>bios</code></td><td><code>ins8048-11kdp_n.u5</code>, <code>cop411l-kcn_n.u8</code></td><td>Every emulator (required)</td></tr><tr><td><code>advision.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="115.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>advision</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically for every emulator. The console has a joystick and four buttons in a diamond, numbered 1 to 4.

<table><thead><tr><th width="187.75">RetroBat controller</th><th>Adventure Vision</th></tr></thead><tbody><tr><td>D-pad</td><td>Joystick</td></tr><tr><td>NORTH</td><td>Button 1 (up)</td></tr><tr><td>EAST</td><td>Button 2 (right)</td></tr><tr><td>SOUTH</td><td>Button 3 (down)</td></tr><tr><td>WEST</td><td>Button 4 (left)</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="266.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>mame core: save states</td><td><code>saves\advision\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="241.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>advision.zip</code> is missing in <code>bios</code>, or it does not match the MAME version.</td></tr></tbody></table>
