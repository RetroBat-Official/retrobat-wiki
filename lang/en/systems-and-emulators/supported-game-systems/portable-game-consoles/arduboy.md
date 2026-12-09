---
description: Kevin Bates
---

# Arduboy

<div align="left"><figure><img src="../../../.gitbook/assets/arduboy.png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Arduboy** is a credit-card-sized open-source handheld created by Kevin Bates and funded on Kickstarter in 2015. It is based on the Arduino platform: an ATmega32U4 microcontroller, a 128 × 64 monochrome OLED screen, a D-pad and two buttons, A and B. The hundreds of games, made by the community, are free.

{% embed url="https://en.wikipedia.org/wiki/Arduboy" %}

## At a glance

<table><thead><tr><th width="244"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\arduboy</code></td></tr><tr><td><strong>Extensions</strong></td><td>.hex .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: arduous</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>libretro: ardens</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro: arduous</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                        | For whom?                            | Strengths                        | Limitations     |
| ------------------------------- | ------------------------------------ | -------------------------------- | --------------- |
| **libretro: arduous** (default) | Everyone                             | RetroAchievements.               | No save states. |
| **libretro: ardens**            | Players who want to save at any time | Accurate emulation, save states. | —               |

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="172.75">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.hex</strong></td><td>Arduboy game (compiled program).</td></tr><tr><td><strong>.zip</strong>, <strong>.7z</strong></td><td>Compressed game.</td></tr></tbody></table>

Games can be downloaded for free, for example from the Arduboy community website.

## Controls

RetroBat sets up the controllers automatically. The console has a D-pad and two buttons, A and B.

<table><thead><tr><th width="265.25">RetroBat controller</th><th>Arduboy</th></tr></thead><tbody><tr><td>D-pad</td><td>D-pad</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>SOUTH</td><td>B</td></tr></tbody></table>

### Hotkeys

The libretro cores use the standard RetroArch hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="267.75">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Game saves (EEPROM, <code>.srm</code>)</td><td><code>saves\arduboy</code></td></tr><tr><td>ardens core: save states</td><td><code>saves\arduboy\libretro.ardens</code></td></tr></tbody></table>
