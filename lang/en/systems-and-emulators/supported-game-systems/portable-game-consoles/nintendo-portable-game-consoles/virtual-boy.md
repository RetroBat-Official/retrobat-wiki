---
description: Nintendo
---

# Virtual Boy

<div align="left"><figure><img src="../../../../.gitbook/assets/image (4).png" alt="" width="425"><figcaption></figcaption></figure></div>

## Overview

The **Virtual Boy** is a Nintendo console released in 1995, designed by Gunpei Yokoi, the creator of the Game Boy. Standing on a stand, it is viewed like binoculars: two red screens, one for each eye, give real 3D depth. Its controller has two D-pads, one on each side.

Expensive, uncomfortable and limited to red and black, it was discontinued in 1996 after 22 games: Mario's Tennis, Virtual Boy Wario Land, Red Alarm, Teleroboxer, Galactic Pinball, Mario Clash, Jack Bros., Vertical Force, 3D Tetris, Virtual Fishing…

{% embed url="https://en.wikipedia.org/wiki/Virtual_Boy" %}

## At a glance

<table><thead><tr><th width="222.75"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\virtualboy</code></td></tr><tr><td><strong>Extensions</strong></td><td>.vb .vboy .bin .zip .7z</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: mednafen_vb</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic, all emulators</td></tr><tr><td><strong>Save states</strong></td><td>libretro cores; BizHawk with hotkeys</td></tr><tr><td><strong>RetroAchievements</strong></td><td>libretro cores, BizHawk</td></tr><tr><td><strong>Netplay</strong></td><td>libretro cores</td></tr></tbody></table>

## Which emulator should I choose?

<table><thead><tr><th width="203.25">Emulator</th><th width="350.75">Strengths</th><th>Limits</th></tr></thead><tbody><tr><td><strong>libretro: mednafen_vb</strong> (default)</td><td>Mednafen emulation, very accurate. 3D depth (anaglyph glasses, side by side), palettes, rewind, RetroAchievements, netplay.</td><td>—</td></tr><tr><td><strong>bizhawk</strong> (VirtualBoyee)</td><td>Same emulation (Mednafen), in BizHawk.</td><td>No 3D or palette option in RetroBat.</td></tr></tbody></table>

**If in doubt, keep libretro: mednafen\_vb.**

## BIOS

No BIOS is needed.

## Which game format?

Games are `.vb` files (or `.vboy`, `.bin`), which can be compressed as `.zip` or `.7z`.

## Controls

RetroBat sets up the controller automatically for both emulators.

<table><thead><tr><th width="262.75">RetroBat controller</th><th>Virtual Boy</th></tr></thead><tbody><tr><td>D-pad, left stick</td><td>Left D-pad</td></tr><tr><td>Right stick</td><td>Right D-pad</td></tr><tr><td>SOUTH</td><td>B</td></tr><tr><td>EAST</td><td>A</td></tr><tr><td>L1</td><td>L</td></tr><tr><td>R1</td><td>R</td></tr><tr><td>SELECT</td><td>SELECT</td></tr><tr><td>START</td><td>START</td></tr></tbody></table>

* **mednafen\_vb core**: the right D-pad is also on **L2** (up), **R2** (left), **L3** (down) and **R3** (right). **CONTROLS > RIGHT STICK AS RIGHT D-PAD** (enabled by default) puts it on the right stick. **NORTH** turns on the low battery light, with no effect on the game.
* **BizHawk**: same layout.

The right D-pad is used in few games (Red Alarm, Teleroboxer, 3D Tetris…), mostly to turn the view or for the second arm.

### Hotkeys

libretro cores use the standard RetroArch hotkeys. BizHawk uses the common RetroBat hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Folders

<table><thead><tr><th width="281.5">Content</th><th>Folder</th></tr></thead><tbody><tr><td>Games</td><td><code>roms\virtualboy</code></td></tr><tr><td>mednafen_vb core: game saves</td><td><code>saves\virtualboy</code></td></tr><tr><td>mednafen_vb core: save states</td><td><code>saves\virtualboy\libretro.mednafen_vb</code></td></tr><tr><td>BizHawk: game saves</td><td><code>saves\virtualboy\bizhawk</code></td></tr><tr><td>BizHawk: save states</td><td><code>saves\virtualboy\bizhawk\sstates\VirtualBoyee</code></td></tr><tr><td>Screenshots</td><td><code>screenshots</code>, <code>screenshots\bizhawk\virtualboy</code> (BizHawk)</td></tr></tbody></table>

## Guides

### Playing in 3D

By default, the game is shown in 2D: only the left eye image is shown, in red and black. With the mednafen\_vb core, **VISUAL RENDERING > ENABLE 3D** shows the depth:

<table><thead><tr><th width="239">Choice</th><th>What for?</th></tr></thead><tbody><tr><td><strong>NO</strong> (default)</td><td>Normal screen, in 2D.</td></tr><tr><td><strong>ANAGLYPH RED BLUE</strong>, <strong>ANAGLYPH RED CYAN</strong></td><td>Cardboard or plastic 3D glasses, with lenses of these colors. Pick the colors of your glasses.</td></tr><tr><td><strong>SIDE BY SIDE</strong></td><td>Virtual reality headset, 3D TV or display in side by side mode. The image of each eye is shown next to the other.</td></tr></tbody></table>

### Changing the colors

Red and black can tire the eyes. With the mednafen\_vb core, **VISUAL RENDERING > PALETTE** replaces red with another color (white, blue, cyan, green, magenta, yellow). In anaglyph mode, the colors are those of the glasses.

## Known issues

<table><thead><tr><th width="291.5">Problem</th><th>Solution</th></tr></thead><tbody><tr><td>The picture is red and black</td><td>That is normal: the console only showed red. See <a href="virtual-boy.md#changing-the-colors"><strong>Changing the colors</strong></a>.</td></tr><tr><td>The picture is doubled or blurry</td><td><strong>ENABLE 3D</strong> is set to a 3D mode: pick <strong>NO</strong>, or the colors of your glasses.</td></tr><tr><td>The right D-pad does not respond</td><td>With the mednafen_vb core, enable <strong>RIGHT STICK AS RIGHT D-PAD</strong>, or use L2, R2, L3 and R3.</td></tr></tbody></table>
