---
description: Smith Engineering
---

# Vectrex

<div align="left"><figure><img src="../../../.gitbook/assets/image (854).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Overview

The **Vectrex** (General Consumer Electric, then Milton Bradley, 1982) is the only home console with a **built-in vector screen**: it draws glowing lines instead of pixels, like the Asteroids or Tempest arcade machines. As the screen is monochrome, each game came with a **color overlay** to put in front of the screen. Its controller is an **analog joystick** with four buttons.

The Mine Storm game is built into the console. Other games include Scramble, Berzerk, Star Trek, Spike, Fortress of Narzod and Web Wars.

{% embed url="https://en.wikipedia.org/wiki/Vectrex" %}

## At a glance

<table><thead><tr><th width="227.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\vectrex</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin .gam .vec .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: vecx</td></tr><tr><td><strong>BIOS</strong></td><td>None for vecx; <code>Vectrex_Bios.bin</code> for BizHawk</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: vecx, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: vecx, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="156.5">Emulator</th><th width="143.75">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: vecx</strong> (default)</td><td>Everyone</td><td>Built-in BIOS, analog joystick, higher resolution, RetroAchievements.</td><td>—</td></tr><tr><td><strong>bizhawk: VectrexHawk</strong></td><td>BizHawk users</td><td>RetroAchievements, save states in the RetroBat menu.</td><td>BIOS required. No analog joystick.</td></tr></tbody></table>

**When in doubt, keep libretro: vecx.**

## BIOS

The vecx core needs no BIOS. BizHawk needs these files:

<table><thead><tr><th width="175">File</th><th width="82.75">Folder</th><th width="281.25">SHA1</th><th>Used by</th></tr></thead><tbody><tr><td><code>Vectrex_Bios.bin</code></td><td><code>bios</code></td><td>B9BBF5BB0EAC52D039A4A993A2D8064B862C9E28</td><td>BizHawk (required)</td></tr><tr><td><code>VEC_Minestorm.vec</code></td><td><code>bios</code></td><td>65D07426B520DDD3115D40F255511E0FD2E20AE7</td><td>BizHawk: built-in Mine Storm game</td></tr></tbody></table>

## Which game format?

<table><thead><tr><th width="227.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.vec</strong>, <strong>.bin</strong>, <strong>.gam</strong></td><td>Cartridge image.</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed cartridge.</td></tr></tbody></table>

## Controls

RetroBat sets up the controllers automatically for every emulator, for two players.

<table><thead><tr><th width="265.25">RetroBat controller</th><th>Vectrex</th></tr></thead><tbody><tr><td>Left stick</td><td>Analog joystick (vecx)</td></tr><tr><td>D-pad</td><td>Joystick</td></tr><tr><td>EAST</td><td>Button 1</td></tr><tr><td>SOUTH</td><td>Button 2</td></tr><tr><td>NORTH</td><td>Button 3</td></tr><tr><td>WEST</td><td>Button 4</td></tr></tbody></table>

With vecx, the left stick is read as analog: it does not work as a D-pad, except with the **ANALOG TO DPAD MODE** option.

| libretro-vecx                             | Bizhawk                                           |
| ----------------------------------------- | ------------------------------------------------- |
| ![](../../../.gitbook/assets/vectrex.png) | ![](../../../.gitbook/assets/vectrex_bizhawk.png) |

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. BizHawk uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="274">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\vectrex</code></td></tr><tr><td>BIOS</td><td><code>bios</code></td></tr><tr><td>vecx core: save states</td><td><code>saves\vectrex\libretro.vecx</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\vectrex\bizhawk\sstates\VectrexHawk</code></td></tr><tr><td>Bezel Project bezels</td><td><code>decorations\thebezelproject\games\vectrex</code></td></tr></tbody></table>

## Guides

### Showing the game overlays

Vectrex games were designed for their color overlay. The Bezel Project provides one bezel per game with its overlay: install it from **MAIN MENU > UPDATES & DOWNLOADS > THE BEZEL PROJECT** (Vectrex system). For more details, see the [**Decorations and bezels**](../../../advanced-features/decorations-and-bezels.md) page.

### Other useful options

<table><thead><tr><th width="117">Emulator</th><th>Option</th><th>Effect</th></tr></thead><tbody><tr><td>vecx</td><td><strong>INTERNAL RESOLUTION</strong></td><td>Draws the lines at 2X to 4X, thinner.</td></tr><tr><td>vecx</td><td><strong>VIDEO > USE HARDWARE RENDERER</strong></td><td>Rendering on the graphics card.</td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="325.25">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>The game does not start with BizHawk</td><td><code>Vectrex_Bios.bin</code> is missing in <code>bios</code>.</td></tr><tr><td>The picture is black and white</td><td>This is normal: the Vectrex is monochrome. Install the Bezel Project bezels to get the color overlays.</td></tr><tr><td>The left stick does not work like a D-pad</td><td>vecx reads it as analog: enable <strong>ANALOG TO DPAD MODE</strong>, or use the D-pad.</td></tr></tbody></table>
