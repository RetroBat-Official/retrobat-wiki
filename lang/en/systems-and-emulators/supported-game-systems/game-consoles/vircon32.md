---
description: Fantasy console
---

# Vircon32

<div align="left"><figure><img src="../../../.gitbook/assets/image (872).png" alt=""><figcaption></figcaption></figure></div>

## Overview

**Vircon32** is a 32-bit imaginary console ("fantasy console") created by Carra in 2022. It was designed like a real console: a complete, fixed machine (640 × 360 screen, controllers, memory cards), with its own C development tools. The games, made by the community, are `.v32` cartridges.

{% embed url="https://docs.libretro.com/library/vircon32/" %}

## At a glance

<table><thead><tr><th width="244"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\vircon32</code></td></tr><tr><td><strong>Extensions</strong></td><td>.v32 .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: vircon32</td></tr><tr><td><strong>BIOS</strong></td><td>None (built into the core)</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>libretro: vircon32</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="172">Emulator</th><th width="121.5">For whom?</th><th width="277">Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: vircon32</strong> (default)</td><td>Everyone</td><td>The only emulator of the console, up to 4 players.</td><td>—</td></tr></tbody></table>

## BIOS

No BIOS is needed: the Vircon32 standard BIOS is built into the core.

## Which game format?

<table><thead><tr><th width="170.25">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.v32</strong></td><td>Vircon32 cartridge.</td></tr><tr><td><strong>.zip</strong></td><td>Compressed cartridge.</td></tr></tbody></table>

Games can be downloaded from the Vircon32 website ([**Games**](https://www.vircon32.com/games.html) section).

## Controls

RetroBat sets up the controllers automatically (up to 4 players). The Vircon32 controller has a D-pad, four buttons, two shoulder buttons and Start.

<table><thead><tr><th width="255.25">RetroBat controller</th><th>Vircon32</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>NORTH</td><td>X</td></tr><tr><td>WEST</td><td>Y</td></tr><tr><td>L1 / R1</td><td>L / R</td></tr><tr><td>START</td><td>Start</td></tr></tbody></table>

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

| Content                              | Folder                             |
| ------------------------------------ | ---------------------------------- |
| Memory cards (`.memc`, one per game) | `saves\vircon32`                   |
| Save states                          | `saves\vircon32\libretro.vircon32` |
