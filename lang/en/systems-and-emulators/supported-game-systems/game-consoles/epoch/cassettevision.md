---
description: Epoch Co.
---

# Cassette Vision

<div align="left"><figure><img src="../../../../.gitbook/assets/image (860).png" alt="" width="563"><figcaption></figcaption></figure></div>

## Overview

The **Cassette Vision** (Epoch, 1981) is a console released only in Japan, where it was the best seller before the Famicom arrived. The controls are built into the console: two pairs of knobs and buttons. The NEC µPD777 processor sits in each cartridge, not in the console. About ten games came out (Galaxian, Battle Vader, New Baseball, Big Sports 12…).

{% embed url="https://en.wikipedia.org/wiki/Cassette_Vision" %}

## At a glance

<table><thead><tr><th width="231.5"></th><th></th></tr></thead><tbody><tr><td><strong>Games folder</strong></td><td><code>roms\cassettevision</code></td></tr><tr><td><strong>Extensions</strong></td><td>.bin777 .zip</td></tr><tr><td><strong>Default emulator</strong></td><td>libretro: pd777</td></tr><tr><td><strong>BIOS</strong></td><td>None</td></tr><tr><td><strong>Controller setup</strong></td><td>Automatic</td></tr><tr><td><strong>Save states</strong></td><td>No</td></tr><tr><td><strong>RetroAchievements</strong></td><td>No</td></tr><tr><td><strong>Netplay</strong></td><td>No</td></tr></tbody></table>

## Which emulator should I use?

| Emulator                      | For whom? | Strengths                         | Limitations     |
| ----------------------------- | --------- | --------------------------------- | --------------- |
| **libretro: pd777** (default) | Everyone  | The only emulator of the console. | No save states. |

## BIOS

No BIOS is needed.

## Which game format?

A Cassette Vision game is made of two files: the program (`.bin777`) and the graphics (`.ptn777`).

<table><thead><tr><th width="129">Format</th><th>Description</th></tr></thead><tbody><tr><td><strong>.zip</strong></td><td>Archive holding the game's <code>.bin777</code> and <code>.ptn777</code>. Preferred format.</td></tr><tr><td><strong>.bin777</strong></td><td>Game program. The <code>.ptn777</code> with the same name must be in the same folder.</td></tr></tbody></table>

If the game cannot be loaded, the core runs a built-in demo (balloons).

## Controls

RetroBat sets up the controllers automatically. The D-pad and buttons of each controller act on the console controls; the left stick replaces the knobs.

<table><thead><tr><th width="320.25">RetroBat controller</th><th>Cassette Vision</th></tr></thead><tbody><tr><td>D-pad Left / Right</td><td>Lever (lever 1 for controller 1, lever 2 for controller 2)</td></tr><tr><td>D-pad Up / Down</td><td>Course switch (+ / −)</td></tr><tr><td>Left stick (vertical / horizontal axis)</td><td>Knobs 1 and 2 (controller 1), 3 and 4 (controller 2)</td></tr><tr><td>NORTH</td><td>Push 1</td></tr><tr><td>SOUTH</td><td>Push 2</td></tr><tr><td>WEST</td><td>Push 3</td></tr><tr><td>EAST</td><td>Push 4</td></tr><tr><td>R1</td><td>AUX</td></tr><tr><td>START</td><td>Start</td></tr><tr><td>SELECT</td><td>Select</td></tr></tbody></table>

Big Sports 12 is played with a light gun: aim with the mouse.

### Hotkeys

The libretro core uses the standard RetroArch hotkeys. See the [**Hotkeys**](../../../../navigation/hotkeys.md) page.

## Known issues

<table><thead><tr><th width="271.5">Issue</th><th>Solution</th></tr></thead><tbody><tr><td>Balloons show up instead of the game</td><td>The <code>.ptn777</code> is missing: put the <code>.bin777</code> and the <code>.ptn777</code> in the same zip, or side by side with the same name.</td></tr></tbody></table>
