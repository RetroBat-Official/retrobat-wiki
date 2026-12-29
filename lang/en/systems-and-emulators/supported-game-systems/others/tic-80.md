---
description: Nesbox
---

# TIC-80

<div align="left"><figure><img src="../../../.gitbook/assets/image (917).png" alt="" width="315"><figcaption></figcaption></figure></div>

## Overview

**TIC-80** is a free and open source fantasy computer, created by Vadim Grigoruk (Nesbox) in 2017. A 240 × 136 pixel screen, 16 colors, four eight-button gamepads, keyboard and mouse: everything is deliberately limited, like on the machines of the 1980s. The games, written in Lua or other languages, are shared by the community as `.tic` cartridges.

{% embed url="https://en.wikipedia.org/wiki/TIC-80" %}

{% embed url="https://tic80.com/" %}

## At a glance

<table><thead><tr><th width="255.25"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\tic80</code></td></tr><tr><td><strong>Extensions</strong></td><td>.tic</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: tic80</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, every emulator</td></tr><tr><td><strong>Save states</strong></td><td>libretro: tic80, BizHawk</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

<table><thead><tr><th width="149">Emulator</th><th width="145.5">For whom?</th><th>Strengths</th><th>Limitations</th></tr></thead><tbody><tr><td><strong>libretro: tic80</strong> (default)</td><td>Everyone</td><td>Up to 4 players, mouse, RetroArch menu, save states.</td><td>—</td></tr><tr><td><strong>bizhawk: TIC-80</strong></td><td>BizHawk users</td><td>Up to 4 players, mouse, save states.</td><td>A / B and X / Y buttons swapped compared to TIC-80.</td></tr></tbody></table>

**When in doubt, keep libretro: tic80.**

## BIOS

No BIOS is needed.

## Which game format?

<table><thead><tr><th width="209">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.tic</strong></td><td>TIC-80 cartridge.</td></tr></tbody></table>

Games can be found on the TIC-80 website ([**Play**](https://tic80.com/play/top) section).

## Controls

RetroBat sets up the controllers automatically for every emulator (up to 4 players). The TIC-80 gamepad has a D-pad and four buttons: A, B, X and Y.

| RetroBat controller | libretro: tic80 | bizhawk: TIC-80 |
| ------------------- | --------------- | --------------- |
| D-pad               | D-pad           | D-pad           |
| SOUTH               | A               | B               |
| EAST                | B               | A               |
| WEST                | X               | Y               |
| NORTH               | Y               | X               |

Games that use the mouse are played with the computer mouse. With **libretro: tic80**, R2 and L2 also do the left and right clicks.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. BizHawk uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="275.25">Content</th><th>Folder</th></tr></thead><tbody><tr><td>tic80 core: game saves</td><td><code>saves\tic80</code></td></tr><tr><td>tic80 core: save states</td><td><code>saves\tic80\libretro.tic80</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\tic80\bizhawk</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\tic80\bizhawk\sstates\TIC-80</code></td></tr><tr><td>Screenshots</td><td><p><code>screenshots</code></p><p>(BizHawk: <code>screenshots\bizhawk\tic80</code>)</p></td></tr></tbody></table>

## Known issues

<table><thead><tr><th width="315.25">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The buttons are not the same with BizHawk</td><td>BizHawk swaps A / B and X / Y: use <strong>libretro: tic80</strong>.</td></tr><tr><td>The game asks for a keyboard key</td><td>Some TIC-80 games are played with the keyboard: use the computer keyboard.</td></tr></tbody></table>
