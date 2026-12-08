---
description: APF Electronics Inc.
---

# APF MP-1000

<div align="left"><figure><img src="../../../.gitbook/assets/image (856).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **APF M-1000** (APF Electronics, 1978), also called MP-1000, is a cartridge console. Its two controllers combine a joystick, a fire button and a 12-key keypad. The Rocket Patrol game is built into the console. With the Imagination Machine add-on, it becomes a computer with a keyboard and a tape drive.

{% embed url="https://en.wikipedia.org/wiki/APF-MP1000" %}

## At a glance

<table><thead><tr><th width="237.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\apfm1000</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mame</td></tr><tr><td><strong>BIOS</strong></td><td><code>apfm1000.zip</code></td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic (joystick); keypad on the keyboard</td></tr><tr><td><strong>Save states</strong></td><td>libretro: mame; MAME with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>libretro: mame</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="145.25">Emulator</th><th width="136.5">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: mame</strong> (default)</td><td>Everyone</td><td>RetroArch menu, save states, netplay.</td><td>—</td></tr><tr><td><strong>mame64</strong> (MAME)</td><td>MAME users</td><td>Standalone MAME, always up to date.</td><td>Save states with hotkeys.</td></tr></tbody></table>

**When in doubt, keep libretro: mame.**

## BIOS

<table><thead><tr><th width="142.75">File</th><th width="156.25">Folder</th><th>Content</th><th>Used by</th></tr></thead><tbody><tr><td><code>apfm1000.zip</code></td><td><code>bios</code></td><td><code>apf_4000.rom</code> (standard BIOS), <code>trash-ii.bin</code> and <code>mod_bios.bin</code> (variants)</td><td>Every emulator (required)</td></tr><tr><td><code>apfm1000.xml</code></td><td><code>bios\mame\hash</code></td><td>MAME cartridge list</td><td>Every emulator</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="120.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.bin</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge, or romset from the MAME <code>apfm1000</code> software list.</td></tr></tbody></table>

## Controls

RetroBat sets up the controller joystick. In MAME, the fire button and the console keypad are keyboard keys:

<table><thead><tr><th width="187">Console controller</th><th width="217.5">Player 1</th><th>Player 2</th></tr></thead><tbody><tr><td>Joystick</td><td>D-pad</td><td>D-pad (controller 2)</td></tr><tr><td>Fire (Enter)</td><td>Keypad Enter</td><td>Enter</td></tr><tr><td>Clear</td><td>Keypad Del</td><td>Del</td></tr><tr><td>Keys 0 to 9</td><td>Keypad 0 to 9</td><td>Keyboard 0 to 9</td></tr></tbody></table>

To play without a keyboard, create a [**PadToKey**](../../../controllers/pad2key.md) profile that puts these keys on the controller.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. MAME uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="254">Content</th><th>Folder</th></tr></thead><tbody><tr><td>mame core: save states</td><td><code>saves\apfm1000\libretro.mame</code></td></tr><tr><td>MAME: save states</td><td><code>saves\mame\states</code></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="300.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start</td><td><code>apfm1000.zip</code> is missing in <code>bios</code>, or it does not match the MAME version.</td></tr><tr><td>No way to fire or start the game</td><td>Fire and the keypad are on the keyboard: keypad Enter, keypad digits.</td></tr></tbody></table>
